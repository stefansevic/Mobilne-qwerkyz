# Priprema 3 (priprema za K2):


Spaja: kameru (okidac EditText "kamera"), zvuk (repeat ili jednom preko Switch), Retrofit GET (komentar po broju), lokaciju i akcelerometar (na N-ti klik checkboxa), CheckBox brojac.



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

Napravi res/raw folder i ubaci pesma.mp3 (referenca R.raw.pesma).


## KORAK 4: activity_main.xml (zameni ceo sadrzaj)

    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:padding="16dp">

        <EditText
            android:id="@+id/etPrvi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Ukucaj kamera ili broj" />

        <EditText
            android:id="@+id/etDrugi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Drugo polje"
            android:enabled="false" />

        <ImageView
            android:id="@+id/imageView"
            android:layout_width="200dp"
            android:layout_height="200dp"
            android:layout_marginTop="12dp"
            android:background="#DDDDDD" />

        <CheckBox
            android:id="@+id/checkBox"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:text="Zvuk / brojac" />

        <Switch
            android:id="@+id/switch1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:text="Repeat" />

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

    import retrofit2.Call;
    import retrofit2.http.GET;
    import retrofit2.http.Path;

    public interface ApiService {
        @GET("comments/{id}")
        Call<Comment> getComment(@Path("id") int id);
    }


## KORAK 7: ClientUtils

New, Java Class, ime ClientUtils:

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
    import android.text.Editable;
    import android.text.TextWatcher;
    import android.widget.CheckBox;
    import android.widget.EditText;
    import android.widget.ImageView;
    import android.widget.Switch;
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

        private EditText etPrvi, etDrugi;
        private ImageView imageView;
        private CheckBox checkBox;
        private Switch switch1;

        private FusedLocationProviderClient fusedLocationClient;
        private SensorManager sensorManager;
        private Sensor akcelerometar;
        private float aX, aY, aZ;

        private ActivityResultLauncher<Intent> kameraLauncher;
        private MediaPlayer player;
        private int brojCekiranja = 0;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            etPrvi = findViewById(R.id.etPrvi);
            etDrugi = findViewById(R.id.etDrugi);
            imageView = findViewById(R.id.imageView);
            checkBox = findViewById(R.id.checkBox);
            switch1 = findViewById(R.id.switch1);

            fusedLocationClient = LocationServices.getFusedLocationProviderClient(this);
            sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
            akcelerometar = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

            ActivityCompat.requestPermissions(this,
                    new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 1);

            // ZADATAK 3 i 7: launcher za kameru
            kameraLauncher = registerForActivityResult(
                    new ActivityResultContracts.StartActivityForResult(),
                    result -> {
                        if (result.getResultCode() == RESULT_OK && result.getData() != null) {
                            Bundle extras = result.getData().getExtras();
                            Bitmap slika = (Bitmap) extras.get("data");
                            imageView.setImageBitmap(slika);
                        }
                    });

            // ZADATAK 3 i 7: jedan TextWatcher na prvom polju
            etPrvi.addTextChangedListener(new TextWatcher() {
                @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
                @Override
                public void onTextChanged(CharSequence s, int start, int before, int count) {
                    String tekst = s.toString();
                    if (tekst.equals("kamera")) {
                        // ZADATAK 3: pokreni kameru
                        kameraLauncher.launch(new Intent(MediaStore.ACTION_IMAGE_CAPTURE));
                    } else if (!tekst.isEmpty()) {
                        // ZADATAK 7: ako je broj, dobavi komentar
                        try {
                            int broj = Integer.parseInt(tekst);
                            ucitajKomentar(broj);
                        } catch (NumberFormatException e) {
                            // nije broj, ignorisi
                        }
                    }
                }
                @Override public void afterTextChanged(Editable s) { }
            });

            // ZADATAK 4, 5, 8, 9: Checkbox
            checkBox.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    brojCekiranja++;

                    // ZADATAK 4: zvuk (repeat ili jednom)
                    pustiZvuk();

                    // ZADATAK 8: drugi put, lokacija
                    if (brojCekiranja == 2) {
                        dobaviLokaciju();
                    }
                    // ZADATAK 9: treci put, akcelerometar
                    else if (brojCekiranja == 3) {
                        etDrugi.setText("Akc X:" + aX + " Y:" + aY + " Z:" + aZ);
                    }
                } else {
                    // ZADATAK 5: odcekiran, stopiraj zvuk
                    stopirajZvuk();
                }
            });
        }

        // ZADATAK 7: dobavi komentar po broju
        private void ucitajKomentar(int broj) {
            ClientUtils.apiService.getComment(broj).enqueue(new Callback<Comment>() {
                @Override
                public void onResponse(Call<Comment> call, Response<Comment> response) {
                    if (response.code() == 200 && response.body() != null) {
                        etDrugi.setText(response.body().body);
                    }
                }
                @Override
                public void onFailure(Call<Comment> call, Throwable t) { }
            });
        }

        // ZADATAK 4 i 5: zvuk
        private void pustiZvuk() {
            stopirajZvuk(); // prvo zaustavi prethodni ako svira
            player = MediaPlayer.create(this, R.raw.pesma);
            player.setLooping(switch1.isChecked()); // on je repeat, off je jednom
            player.start();
        }

        private void stopirajZvuk() {
            if (player != null) {
                player.stop();
                player.release();
                player = null;
            }
        }

        // ZADATAK 8: lokacija
        private void dobaviLokaciju() {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
                    != PackageManager.PERMISSION_GRANTED) {
                return;
            }
            fusedLocationClient.getLastLocation()
                    .addOnSuccessListener(this, location -> {
                        if (location != null) {
                            etDrugi.setText("Lat: " + location.getLatitude()
                                    + " Long: " + location.getLongitude());
                        }
                    });
        }

        // SENZORI (Zadatak 9 akcelerometar)
        @Override
        protected void onResume() {
            super.onResume();
            sensorManager.registerListener(this, akcelerometar, SensorManager.SENSOR_DELAY_NORMAL);
        }

        @Override
        protected void onPause() {
            super.onPause();
            sensorManager.unregisterListener(this);
        }

        @Override
        public void onSensorChanged(SensorEvent event) {
            if (event.sensor.getType() == Sensor.TYPE_ACCELEROMETER) {
                aX = event.values[0];
                aY = event.values[1];
                aZ = event.values[2];
            }
        }

        @Override
        public void onAccuracyChanged(Sensor sensor, int accuracy) { }
    }


