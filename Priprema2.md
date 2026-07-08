# Priprema 2 (priprema za K2):


Spaja: lokaciju, kameru, senzore (ziroskop i akcelerometar), zvuk (3 puta), Retrofit (GET i PUT), SharedPreferences logiku stanja.


## KORAK 1: build.gradle (Module: app)

Unutar dependencies dodaj:

    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'
    implementation 'com.google.android.gms:play-services-location:21.0.1'

Klikni Sync Now.


## KORAK 2: AndroidManifest.xml (iznad application taga)

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />


## KORAK 3: ubaci zvuk

Napravi res/raw folder (desni klik na res, New, Android Resource Directory, tip raw) i ubaci pesma.mp3 (referenca R.raw.pesma).


## KORAK 4: activity_main.xml (zameni ceo sadrzaj)

    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:id="@+id/tvLokacija"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Lokacija:"
            android:textSize="16sp" />

        <TextView
            android:id="@+id/tvDrugi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Drugi TextView"
            android:textSize="16sp"
            android:paddingTop="8dp" />

        <ImageView
            android:id="@+id/imageView"
            android:layout_width="200dp"
            android:layout_height="200dp"
            android:layout_marginTop="12dp"
            android:background="#DDDDDD" />

        <Switch
            android:id="@+id/switch1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:text="Zvuk 3x" />

        <CheckBox
            android:id="@+id/checkBox"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:text="Slikaj" />

    </LinearLayout>


## KORAK 5: model Comment

New, Java Class, ime Comment:

    package com.example.kolokvijum2;

    public class Comment {
        public int postId;
        public int id;
        public String name;
        public String email;
        public String body;
    }


## KORAK 6: interfejs ApiService

New, Java Class, tip Interface, ime ApiService:

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.Body;
    import retrofit2.http.GET;
    import retrofit2.http.PUT;
    import retrofit2.http.Path;

    public interface ApiService {
        @GET("comments")
        Call<ArrayList<Comment>> getComments();

        @GET("comments/{id}")
        Call<Comment> getComment(@Path("id") int id);

        @PUT("comments/{id}")
        Call<Comment> updateComment(@Path("id") int id, @Body Comment comment);
    }


## KORAK 7: ClientUtils

New, Java Class, ime ClientUtils (jsonplaceholder, kao u zadatku):

    package com.example.kolokvijum2;

    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {
        public static final String SERVICE_API_PATH = "https://jsonplaceholder.typicode.com/";

        public static Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(SERVICE_API_PATH)
                .addConverterFactory(GsonConverterFactory.create())
                .build();

        public static ApiService apiService = retrofit.create(ApiService.class);
    }


## KORAK 8: MainActivity.java (cela klasa)

    package com.example.kolokvijum2;

    import android.Manifest;
    import android.content.Intent;
    import android.content.pm.PackageManager;
    import android.graphics.Bitmap;
    import android.hardware.Sensor;
    import android.hardware.SensorEvent;
    import android.hardware.SensorEventListener;
    import android.hardware.SensorManager;
    import android.media.MediaPlayer;
    import android.os.Bundle;
    import android.provider.MediaStore;
    import android.widget.CheckBox;
    import android.widget.ImageView;
    import android.widget.Switch;
    import android.widget.TextView;
    import android.widget.Toast;
    import androidx.activity.result.ActivityResultLauncher;
    import androidx.activity.result.contract.ActivityResultContracts;
    import androidx.appcompat.app.AppCompatActivity;
    import androidx.core.app.ActivityCompat;
    import androidx.core.content.ContextCompat;
    import com.google.android.gms.location.FusedLocationProviderClient;
    import com.google.android.gms.location.LocationServices;
    import retrofit2.Call;
    import retrofit2.Callback;
    import retrofit2.Response;

    public class MainActivity extends AppCompatActivity implements SensorEventListener {

        private TextView tvLokacija, tvDrugi;
        private ImageView imageView;
        private Switch switch1;
        private CheckBox checkBox;

        private FusedLocationProviderClient fusedLocationClient;
        private SensorManager sensorManager;
        private Sensor ziroskop;
        private float zX, zY, zZ;

        private ActivityResultLauncher<Intent> kameraLauncher;

        private MediaPlayer player;
        private int brojPustanja = 0;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            tvLokacija = findViewById(R.id.tvLokacija);
            tvDrugi = findViewById(R.id.tvDrugi);
            imageView = findViewById(R.id.imageView);
            switch1 = findViewById(R.id.switch1);
            checkBox = findViewById(R.id.checkBox);

            fusedLocationClient = LocationServices.getFusedLocationProviderClient(this);
            sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
            ziroskop = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);

            ActivityCompat.requestPermissions(this,
                    new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 1);

            // ZADATAK 3: lokacija u prvi TextView (pri pokretanju)
            dobaviLokaciju();

            // ZADATAK 9: "name" prvog komentara u drugi TextView (pri pokretanju)
            ucitajPrviKomentar();

            // ZADATAK 10: azuriraj sedmi komentar, email u Toast (pri pokretanju)
            azurirajSedmi();

            // ZADATAK 4 i 5: launcher za kameru
            kameraLauncher = registerForActivityResult(
                    new ActivityResultContracts.StartActivityForResult(),
                    result -> {
                        if (result.getResultCode() == RESULT_OK && result.getData() != null) {
                            Bundle extras = result.getData().getExtras();
                            Bitmap slika = (Bitmap) extras.get("data");
                            imageView.setImageBitmap(slika);   // prikazi sliku
                            checkBox.setChecked(false);        // odcekiraj
                            // ZADATAK 5: ziroskop u drugi TextView posle slikanja
                            tvDrugi.setText("Ziroskop X:" + zX + " Y:" + zY + " Z:" + zZ);
                        }
                    });

            // ZADATAK 4: Checkbox cekiran pokrece kameru
            checkBox.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    kameraLauncher.launch(new Intent(MediaStore.ACTION_IMAGE_CAPTURE));
                }
            });

            // ZADATAK 6: Switch on pusti zvuk 3 puta
            switch1.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    switch1.setEnabled(false);
                    brojPustanja = 0;
                    pustiZvuk();
                }
            });
        }

        // ZADATAK 3: LOKACIJA
        private void dobaviLokaciju() {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
                    != PackageManager.PERMISSION_GRANTED) {
                return;
            }
            fusedLocationClient.getLastLocation()
                    .addOnSuccessListener(this, location -> {
                        if (location != null) {
                            tvLokacija.setText("Lat: " + location.getLatitude()
                                    + " Long: " + location.getLongitude());
                        }
                    });
        }

        // ZADATAK 9: name prvog komentara
        private void ucitajPrviKomentar() {
            ClientUtils.apiService.getComments().enqueue(new Callback<java.util.ArrayList<Comment>>() {
                @Override
                public void onResponse(Call<java.util.ArrayList<Comment>> call,
                                       Response<java.util.ArrayList<Comment>> response) {
                    if (response.code() == 200 && response.body() != null && !response.body().isEmpty()) {
                        tvDrugi.setText("Name: " + response.body().get(0).name);
                    }
                }
                @Override
                public void onFailure(Call<java.util.ArrayList<Comment>> call, Throwable t) { }
            });
        }

        // ZADATAK 10: azuriraj sedmi komentar (PUT), email u Toast
        private void azurirajSedmi() {
            ClientUtils.apiService.getComment(7).enqueue(new Callback<Comment>() {
                @Override
                public void onResponse(Call<Comment> call, Response<Comment> response) {
                    if (response.code() == 200 && response.body() != null) {
                        Comment komentar = response.body();
                        komentar.email = "a@a.a";
                        ClientUtils.apiService.updateComment(7, komentar).enqueue(new Callback<Comment>() {
                            @Override
                            public void onResponse(Call<Comment> call, Response<Comment> response) {
                                if (response.code() == 200 && response.body() != null) {
                                    Toast.makeText(MainActivity.this,
                                            "Novi email: " + response.body().email,
                                            Toast.LENGTH_LONG).show();
                                }
                            }
                            @Override
                            public void onFailure(Call<Comment> call, Throwable t) { }
                        });
                    }
                }
                @Override
                public void onFailure(Call<Comment> call, Throwable t) { }
            });
        }

        // ZADATAK 6: pusti zvuk 3 puta
        private void pustiZvuk() {
            player = MediaPlayer.create(this, R.raw.pesma);
            player.setOnCompletionListener(mp -> {
                mp.release();
                brojPustanja++;
                if (brojPustanja < 3) {
                    pustiZvuk();
                } else {
                    switch1.setChecked(false);
                    switch1.setEnabled(true);
                }
            });
            player.start();
        }

        // SENZORI (Zadatak 5 ziroskop)
        @Override
        protected void onResume() {
            super.onResume();
            sensorManager.registerListener(this, ziroskop, SensorManager.SENSOR_DELAY_NORMAL);
        }

        @Override
        protected void onPause() {
            super.onPause();
            sensorManager.unregisterListener(this);
        }

        @Override
        public void onSensorChanged(SensorEvent event) {
            if (event.sensor.getType() == Sensor.TYPE_GYROSCOPE) {
                zX = event.values[0];
                zY = event.values[1];
                zZ = event.values[2];
            }
        }

        @Override
        public void onAccuracyChanged(Sensor sensor, int accuracy) { }
    }



