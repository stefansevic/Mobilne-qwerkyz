# Priprema 1 (priprema za K2):

Spaja vise tema: lokaciju, kameru, senzore (ziroskop i akcelerometar), Retrofit (GET), SQLite bazu, SharedPreferences, kontakte i notifikacije.


## Preporuceni redosled rada

1. Projekat, pa sve biblioteke i sve dozvole (infrastruktura).
2. XML sa svim elementima.
3. Model Post, pa Retrofit (ApiService, ClientUtils).
4. SQLiteHelper (baza za postove).
5. MainActivity deo po deo: lokacija, senzori, kamera, Switch (Retrofit i baza), Button (brisanje), SharedPreferences i kontakti.


## KORAK 1: build.gradle (Module: app)

Otvori build.gradle koji ima dependencies blok. Unutar dependencies dodaj ove linije:

    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'
    implementation 'com.google.android.gms:play-services-location:21.0.1'

Klikni Sync Now.


## KORAK 2: AndroidManifest.xml (sve dozvole, iznad application taga)

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />


## KORAK 3: activity_main.xml (zameni ceo sadrzaj)

Svi elementi iz zadatka, jedno ispod drugog:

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

        <ImageButton
            android:id="@+id/imageButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:src="@android:drawable/ic_menu_camera" />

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
            android:text="Postovi" />

        <Button
            android:id="@+id/button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:text="Obrisi prvi" />

    </LinearLayout>


## KORAK 4: model klasa Post

Desni klik na paket, New, Java Class, ime Post. Sadrzaj:

    package com.example.kolokvijum2;

    public class Post {
        public int userId;
        public int id;
        public String title;
        public String body;
    }


## KORAK 5: interfejs ApiService

New, Java Class, izaberi tip Interface, ime ApiService. Sadrzaj:

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.GET;

    public interface ApiService {
        @GET("posts")
        Call<ArrayList<Post>> getPosts();
    }


## KORAK 6: ClientUtils

New, Java Class, ime ClientUtils. Koristimo beeceptor mock (kao na vezbama 7):

    package com.example.kolokvijum2;

    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {
        public static final String SERVICE_API_PATH = "https://dummy-json.mock.beeceptor.com/";

        public static Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(SERVICE_API_PATH)
                .addConverterFactory(GsonConverterFactory.create())
                .build();

        public static ApiService apiService = retrofit.create(ApiService.class);
    }


## KORAK 7: SQLiteHelper (baza za postove)

New, Java Class, ime SQLiteHelper. Sadrzaj:

    package com.example.kolokvijum2;

    import android.content.Context;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;

    public class SQLiteHelper extends SQLiteOpenHelper {

        public static final String TABLE_POSTS = "POSTS";
        public static final String COLUMN_ID = "_id";
        public static final String COLUMN_TITLE = "title";
        public static final String COLUMN_BODY = "body";

        private static final String DATABASE_NAME = "postovi.db";
        private static final int DATABASE_VERSION = 1;

        private static final String DB_CREATE = "create table "
                + TABLE_POSTS + "("
                + COLUMN_ID + " integer primary key autoincrement, "
                + COLUMN_TITLE + " text, "
                + COLUMN_BODY + " text"
                + ")";

        public SQLiteHelper(Context context) {
            super(context, DATABASE_NAME, null, DATABASE_VERSION);
        }

        @Override
        public void onCreate(SQLiteDatabase db) {
            db.execSQL(DB_CREATE);
        }

        @Override
        public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
            db.execSQL("DROP TABLE IF EXISTS " + TABLE_POSTS);
            onCreate(db);
        }
    }


## KORAK 8: MainActivity.java (cela klasa)

Ovo je glavni fajl koji spaja sve zadatke. Citaj komentare, svaki blok je obelezen kojem zadatku pripada.

    package com.example.kolokvijum2;

    import android.Manifest;
    import android.app.NotificationChannel;
    import android.app.NotificationManager;
    import android.content.ContentValues;
    import android.content.Intent;
    import android.content.SharedPreferences;
    import android.content.pm.PackageManager;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.graphics.Bitmap;
    import android.hardware.Sensor;
    import android.hardware.SensorEvent;
    import android.hardware.SensorEventListener;
    import android.hardware.SensorManager;
    import android.os.Bundle;
    import android.provider.ContactsContract;
    import android.provider.MediaStore;
    import android.widget.Button;
    import android.widget.ImageButton;
    import android.widget.ImageView;
    import android.widget.Switch;
    import android.widget.TextView;
    import android.widget.Toast;
    import androidx.activity.result.ActivityResultLauncher;
    import androidx.activity.result.contract.ActivityResultContracts;
    import androidx.appcompat.app.AppCompatActivity;
    import androidx.core.app.ActivityCompat;
    import androidx.core.app.NotificationCompat;
    import androidx.core.content.ContextCompat;
    import com.google.android.gms.location.FusedLocationProviderClient;
    import com.google.android.gms.location.LocationServices;
    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.Callback;
    import retrofit2.Response;

    public class MainActivity extends AppCompatActivity implements SensorEventListener {

        // UI elementi
        private TextView tvLokacija;
        private ImageView imageView;
        private Switch switch1;
        private Button button;

        // lokacija
        private FusedLocationProviderClient fusedLocationClient;

        // senzori
        private SensorManager sensorManager;
        private Sensor akcelerometar, ziroskop;
        private float zX, zY, zZ;

        // kamera
        private ActivityResultLauncher<Intent> kameraLauncher;

        // baza
        private SQLiteHelper helper;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            // povezivanje UI
            tvLokacija = findViewById(R.id.tvLokacija);
            imageView = findViewById(R.id.imageView);
            switch1 = findViewById(R.id.switch1);
            button = findViewById(R.id.button);
            ImageButton imageButton = findViewById(R.id.imageButton);

            // inicijalizacije
            fusedLocationClient = LocationServices.getFusedLocationProviderClient(this);
            sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
            akcelerometar = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
            ziroskop = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
            helper = new SQLiteHelper(this);
            kreirajKanal();

            // trazenje svih dozvola
            ActivityCompat.requestPermissions(this, new String[]{
                    Manifest.permission.ACCESS_FINE_LOCATION,
                    Manifest.permission.POST_NOTIFICATIONS,
                    Manifest.permission.READ_CONTACTS
            }, 1);

            // ZADATAK 3: lokacija u TextView (pri pokretanju)
            dobaviLokaciju();

            // ZADATAK 4: registracija launcher-a za kameru
            kameraLauncher = registerForActivityResult(
                    new ActivityResultContracts.StartActivityForResult(),
                    result -> {
                        if (result.getResultCode() == RESULT_OK && result.getData() != null) {
                            Bundle extras = result.getData().getExtras();
                            Bitmap slika = (Bitmap) extras.get("data");
                            imageView.setImageBitmap(slika);
                            // Toast sa ziroskopom posle slikanja
                            Toast.makeText(this, "Ziroskop X:" + zX + " Y:" + zY + " Z:" + zZ,
                                    Toast.LENGTH_LONG).show();
                        }
                    });

            // ZADATAK 4: klik na ImageButton pokrece kameru
            imageButton.setOnClickListener(v ->
                    kameraLauncher.launch(new Intent(MediaStore.ACTION_IMAGE_CAPTURE)));

            // ZADATAK 6 i 9: Switch on/off
            switch1.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    obradiSwitchOn();
                } else {
                    obradiSwitchOff();
                }
            });

            // ZADATAK 7: Button brise prvi post
            button.setOnClickListener(v -> obrisiPrvi());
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

        // ZADATAK 6: Switch ON, prvi put fetch i save, sledeci put Toast
        private void obradiSwitchOn() {
            SharedPreferences prefs = getSharedPreferences("podaci", MODE_PRIVATE);
            if (!prefs.getBoolean("postovi_ucitani", false)) {
                // PRVI put: dobavi i sacuvaj prvih 10 postova
                Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
                call.enqueue(new Callback<ArrayList<Post>>() {
                    @Override
                    public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                        if (response.code() == 200 && response.body() != null) {
                            ArrayList<Post> lista = response.body();
                            SQLiteDatabase db = helper.getWritableDatabase();
                            int koliko = Math.min(10, lista.size());
                            for (int i = 0; i < koliko; i++) {
                                ContentValues values = new ContentValues();
                                values.put(SQLiteHelper.COLUMN_TITLE, lista.get(i).title);
                                values.put(SQLiteHelper.COLUMN_BODY, lista.get(i).body);
                                db.insert(SQLiteHelper.TABLE_POSTS, null, values);
                            }
                            db.close();
                            prefs.edit().putBoolean("postovi_ucitani", true).apply();
                            Toast.makeText(MainActivity.this, "Ucitano " + koliko + " postova",
                                    Toast.LENGTH_SHORT).show();
                        }
                    }
                    @Override
                    public void onFailure(Call<ArrayList<Post>> call, Throwable t) { }
                });
            } else {
                // SVAKI SLEDECI put: Toast sa title prvog posta u bazi
                SQLiteDatabase db = helper.getReadableDatabase();
                Cursor cursor = db.query(SQLiteHelper.TABLE_POSTS, null, null, null, null, null, null);
                if (cursor.moveToFirst()) {
                    int idx = cursor.getColumnIndex(SQLiteHelper.COLUMN_TITLE);
                    Toast.makeText(this, "Prvi post: " + cursor.getString(idx),
                            Toast.LENGTH_LONG).show();
                }
                cursor.close();
                db.close();
            }
        }

        // ZADATAK 9: Switch OFF, sacuvaj tekst i ime prvog kontakta
        private void obradiSwitchOff() {
            // sacuvaj trenutni tekst TextView-a u SharedPreferences
            String trenutni = tvLokacija.getText().toString();
            SharedPreferences prefs = getSharedPreferences("podaci", MODE_PRIVATE);
            prefs.edit().putString("tekst", trenutni).apply();

            // zameni tekst imenom prvog kontakta
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.READ_CONTACTS)
                    == PackageManager.PERMISSION_GRANTED) {
                Cursor cursor = getContentResolver().query(
                        ContactsContract.CommonDataKinds.Phone.CONTENT_URI,
                        null, null, null, null);
                if (cursor != null && cursor.moveToFirst()) {
                    int idx = cursor.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME);
                    tvLokacija.setText(cursor.getString(idx));
                    cursor.close();
                }
            }
        }

        // ZADATAK 7: obrisi prvi post, ako nema vise posalji notifikaciju
        private void obrisiPrvi() {
            SQLiteDatabase db = helper.getWritableDatabase();
            Cursor cursor = db.query(SQLiteHelper.TABLE_POSTS, null, null, null, null, null, null);
            if (cursor.moveToFirst()) {
                int idx = cursor.getColumnIndex(SQLiteHelper.COLUMN_ID);
                int id = cursor.getInt(idx);
                db.delete(SQLiteHelper.TABLE_POSTS, SQLiteHelper.COLUMN_ID + "=" + id, null);
            }
            cursor.close();

            // proveri da li je prazno
            Cursor proveri = db.query(SQLiteHelper.TABLE_POSTS, null, null, null, null, null, null);
            if (proveri.getCount() == 0) {
                posaljiNotifikaciju();
            }
            proveri.close();
            db.close();
        }

        // SENZORI (Zadatak 4 ziroskop, Zadatak 8 akcelerometar)
        @Override
        protected void onResume() {
            super.onResume();
            sensorManager.registerListener(this, akcelerometar, SensorManager.SENSOR_DELAY_NORMAL);
            sensorManager.registerListener(this, ziroskop, SensorManager.SENSOR_DELAY_NORMAL);
        }

        @Override
        protected void onPause() {
            super.onPause();
            sensorManager.unregisterListener(this);
        }

        @Override
        public void onSensorChanged(SensorEvent event) {
            if (event.sensor.getType() == Sensor.TYPE_ACCELEROMETER) {
                // ZADATAK 8: tekst dugmeta su vrednosti akcelerometra u realnom vremenu
                button.setText("X:" + event.values[0] + " Y:" + event.values[1] + " Z:" + event.values[2]);
            } else if (event.sensor.getType() == Sensor.TYPE_GYROSCOPE) {
                // ZADATAK 4: cuvaj poslednje vrednosti ziroskopa za Toast
                zX = event.values[0];
                zY = event.values[1];
                zZ = event.values[2];
            }
        }

        @Override
        public void onAccuracyChanged(Sensor sensor, int accuracy) { }

        // notifikacije
        private void kreirajKanal() {
            NotificationChannel kanal = new NotificationChannel(
                    "kanal", "Kanal", NotificationManager.IMPORTANCE_HIGH);
            getSystemService(NotificationManager.class).createNotificationChannel(kanal);
        }

        private void posaljiNotifikaciju() {
            NotificationCompat.Builder builder = new NotificationCompat.Builder(this, "kanal")
                    .setSmallIcon(R.drawable.ic_launcher_foreground)
                    .setContentTitle("Obavestenje")
                    .setContentText("Nema vise postova!")
                    .setPriority(NotificationCompat.PRIORITY_HIGH);
            getSystemService(NotificationManager.class).notify(1, builder.build());
        }
    }




## Ceste greske u ovom zadatku koje mogu da se dese

Zadatak 8 i tekst dugmeta: posto akcelerometar stalno azurira tekst dugmeta, tekst "Obrisi prvi" nestaje cim senzor proradi. To je ocekivano po zadatku. Dugme i dalje radi na klik.

Konflikt dozvola: trazimo tri dozvole odjednom; lokacija pri pokretanju moze vratiti null ako dozvola jos nije data. Na emulatoru postavi lokaciju u Extended controls i po potrebi restartuj.

getColumnIndex moze vratiti -1 ako ime kolone ne postoji; ovde su imena tacna pa je ok.

Switch OFF na startu: Switch je podrazumevano OFF; posto listener reaguje tek na promenu, logika za OFF se ne okida pri prvom renderu.
