# Priprema 6 (priprema za K2)

Spaja: lokaciju (lat/long u prvom TextView), snimanje zvuka (Button pocni + onemoguci,
prvi Checkbox zaustavi i sacuvaj u files + omoguci), Retrofit (GET drzave) + SQLite
(cuvanje svih, brisanje poslednje sa brojacem), i proximity senzor u drugom TextView.


## Mapiranje zadatak na temu (gde da pogledas)

Zadatak 2 (UI: 2 Checkbox, Button, 2 TextView): nasi fajlovi napravljeni (WIDGETI)
Zadatak 3 (lokacija u prvom TextView): nasi fajlovi napravljeni (LOKACIJA)
Zadatak 4 (snimanje zvuka, onemoguci/omoguci dugme, cuvanje u files): nasi fajlovi napravljeni (MULTIMEDIJA, REC)
Zadatak 5 (model drzave + Retrofit GET): nasi fajlovi napravljeni (ENTITET_COUNTRIES)
Zadatak 6 (drugi Checkbox dobavi sve + sacuvaj): nasi fajlovi napravljeni (ENTITET_COUNTRIES DEO C)
Zadatak 7 (svaki naredni put obrisi poslednju + Toast): nasi fajlovi napravljeni (ENTITET_COUNTRIES C2)
Zadatak 8 (proximity u drugom TextView): nasi fajlovi napravljeni (SENZORI, PROX)


## Preporuceni redosled rada

1. Projekat, biblioteke (build.gradle) i dozvole (manifest) - infrastruktura.
2. XML sa svim elementima.
3. Model Country, pa Retrofit (ApiService, ClientUtils).
4. SQLiteHelper (baza za drzave, sa svojim _id).
5. MainActivity deo po deo: lokacija, snimanje (Button + prvi Checkbox), drugi Checkbox
   (Retrofit + baza + brisanje), proximity senzor.


## KORAK 1: build.gradle (Module: app)

Unutar dependencies dodaj:

    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'
    implementation 'com.google.android.gms:play-services-location:21.0.1'

Klikni Sync Now.


## KORAK 2: AndroidManifest.xml (iznad application taga)

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />


## KORAK 3: activity_main.xml (zameni ceo sadrzaj)

    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:padding="16dp">

        <CheckBox
            android:id="@+id/cb1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="32dp"
            android:text="Zaustavi snimanje" />

        <CheckBox
            android:id="@+id/cb2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Drzave" />

        <Button
            android:id="@+id/dugme"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Snimi" />

        <TextView
            android:id="@+id/tvPrvi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:text="Lokacija:"
            android:textSize="16sp" />

        <TextView
            android:id="@+id/tvDrugi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Proximity:"
            android:textSize="16sp" />

    </LinearLayout>


## KORAK 4: model Country

New, Java Class, ime Country:

    package com.example.kolokvijum2;

    public class Country {
        public String name;
        public String code;

        public Country() {
        }

        public Country(String name, String code) {
            this.name = name;
            this.code = code;
        }
    }


## KORAK 5: interfejs ApiService

New, Java Class, tip Interface, ime ApiService:

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.GET;

    public interface ApiService {
        @GET("countries")
        Call<ArrayList<Country>> getCountries();
    }


## KORAK 6: ClientUtils

New, Java Class, ime ClientUtils:

    package com.example.kolokvijum2;

    import com.google.gson.Gson;
    import com.google.gson.GsonBuilder;
    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {
        public static final String SERVICE_API_PATH = "https://dummy-json.mock.beeceptor.com/";

        public static Gson gson = new GsonBuilder()
                .setLenient()
                .create();

        public static Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(SERVICE_API_PATH)
                .addConverterFactory(GsonConverterFactory.create(gson))
                .build();

        public static ApiService apiService = retrofit.create(ApiService.class);
    }


## KORAK 7: SQLiteHelper

Drzave nemaju id sa servera, pa pravimo svoj _id (autoincrement) da bismo mogli da brisemo poslednju.
New, Java Class, ime SQLiteHelper:

    package com.example.kolokvijum2;

    import android.content.ContentValues;
    import android.content.Context;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;
    import java.util.List;

    public class SQLiteHelper extends SQLiteOpenHelper {

        public static final String TABLE = "DRZAVE";
        public static final String COL_ID = "_id";
        public static final String COL_NAME = "name";
        public static final String COL_CODE = "code";

        private static final String DB_NAME = "kolokvijum.db";
        private static final int DB_VERSION = 1;

        private static final String DB_CREATE = "create table " + TABLE + "("
                + COL_ID + " integer primary key autoincrement, "
                + COL_NAME + " text, "
                + COL_CODE + " text"
                + ")";

        public SQLiteHelper(Context context) {
            super(context, DB_NAME, null, DB_VERSION);
        }

        @Override
        public void onCreate(SQLiteDatabase db) {
            db.execSQL(DB_CREATE);
        }

        @Override
        public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
            db.execSQL("DROP TABLE IF EXISTS " + TABLE);
            onCreate(db);
        }

        public void sacuvajListu(List<Country> lista) {
            SQLiteDatabase db = getWritableDatabase();
            db.delete(TABLE, null, null);
            for (Country c : lista) {
                ContentValues v = new ContentValues();
                v.put(COL_NAME, c.name);
                v.put(COL_CODE, c.code);
                db.insert(TABLE, null, v);
            }
            db.close();
        }

        public void obrisiPoslednji() {
            SQLiteDatabase db = getWritableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " DESC", "1");
            if (c.moveToFirst()) {
                int id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
                db.delete(TABLE, COL_ID + "=" + id, null);
            }
            c.close();
            db.close();
        }

        public int prebroj() {
            SQLiteDatabase db = getReadableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, null);
            int broj = c.getCount();
            c.close();
            db.close();
            return broj;
        }
    }


## KORAK 8: MainActivity.java (cela klasa)

    package com.example.kolokvijum2;

    import android.Manifest;
    import android.content.pm.PackageManager;
    import android.hardware.Sensor;
    import android.hardware.SensorEvent;
    import android.hardware.SensorEventListener;
    import android.hardware.SensorManager;
    import android.media.MediaRecorder;
    import android.os.Bundle;
    import android.util.Log;
    import android.widget.Button;
    import android.widget.CheckBox;
    import android.widget.TextView;
    import android.widget.Toast;
    import androidx.appcompat.app.AppCompatActivity;
    import androidx.core.app.ActivityCompat;
    import androidx.core.content.ContextCompat;
    import com.google.android.gms.location.FusedLocationProviderClient;
    import com.google.android.gms.location.LocationServices;
    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.Callback;
    import retrofit2.Response;

    public class MainActivity extends AppCompatActivity implements SensorEventListener {

        private CheckBox cb1, cb2;
        private Button dugme;
        private TextView tvPrvi, tvDrugi;

        private SensorManager sensorManager;
        private Sensor proximity;

        private FusedLocationProviderClient fusedLocationClient;
        private SQLiteHelper helper;

        private MediaRecorder recorder;
        private String putanja;
        private int brojCekiranja = 0;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            cb1 = findViewById(R.id.cb1);
            cb2 = findViewById(R.id.cb2);
            dugme = findViewById(R.id.dugme);
            tvPrvi = findViewById(R.id.tvPrvi);
            tvDrugi = findViewById(R.id.tvDrugi);

            sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
            proximity = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);

            fusedLocationClient = LocationServices.getFusedLocationProviderClient(this);
            helper = new SQLiteHelper(this);

            ActivityCompat.requestPermissions(this,
                    new String[]{Manifest.permission.RECORD_AUDIO,
                            Manifest.permission.ACCESS_FINE_LOCATION}, 1);

            prikaziLokaciju();

            dugme.setOnClickListener(v -> {
                pocniSnimanje();
                dugme.setEnabled(false);
            });

            cb1.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    zaustaviSnimanje();
                    dugme.setEnabled(true);
                }
            });

            cb2.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    brojCekiranja++;
                    if (brojCekiranja == 1) {
                        dobaviPaSacuvaj();
                    } else {
                        helper.obrisiPoslednji();
                        Toast.makeText(MainActivity.this, "Ostalo je " + helper.prebroj() + " drzava",
                                Toast.LENGTH_SHORT).show();
                    }
                }
            });
        }

        private void pocniSnimanje() {
            putanja = getFilesDir().getAbsolutePath() + "/snimak.3gp";
            recorder = new MediaRecorder();
            recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
            recorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
            recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
            recorder.setOutputFile(putanja);
            try {
                recorder.prepare();
                recorder.start();
                Toast.makeText(this, "Snimanje poceto", Toast.LENGTH_SHORT).show();
            } catch (Exception e) {
                Log.e("SNIMANJE", "Greska: " + e.getMessage());
            }
        }

        private void zaustaviSnimanje() {
            if (recorder != null) {
                recorder.stop();
                recorder.release();
                recorder = null;
                Toast.makeText(this, "Sacuvano: " + putanja, Toast.LENGTH_LONG).show();
            }
        }

        private void dobaviPaSacuvaj() {
            ClientUtils.apiService.getCountries().enqueue(new Callback<ArrayList<Country>>() {
                @Override
                public void onResponse(Call<ArrayList<Country>> call,
                                       Response<ArrayList<Country>> response) {
                    if (response.isSuccessful() && response.body() != null) {
                        helper.sacuvajListu(response.body());
                        Toast.makeText(MainActivity.this, "U bazi: " + helper.prebroj(),
                                Toast.LENGTH_SHORT).show();
                    }
                }
                @Override
                public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                    Log.e("RETROFIT", "Greska: " + t.getMessage());
                }
            });
        }

        private void prikaziLokaciju() {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
                    != PackageManager.PERMISSION_GRANTED) {
                return;
            }
            fusedLocationClient.getLastLocation().addOnSuccessListener(this, location -> {
                if (location != null) {
                    tvPrvi.setText("Lat: " + location.getLatitude()
                            + " Long: " + location.getLongitude());
                } else {
                    tvPrvi.setText("Lokacija nije dostupna");
                }
            });
        }

        @Override
        protected void onResume() {
            super.onResume();
            if (proximity != null) {
                sensorManager.registerListener(this, proximity, SensorManager.SENSOR_DELAY_NORMAL);
            }
        }

        @Override
        protected void onPause() {
            super.onPause();
            sensorManager.unregisterListener(this);
        }

        @Override
        public void onSensorChanged(SensorEvent event) {
            if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {
                tvDrugi.setText("Proximity: " + event.values[0]);
            }
        }

        @Override
        public void onAccuracyChanged(Sensor sensor, int accuracy) {
        }
    }


## Ceste greske u ovom zadatku koje mogu da se dese

1. Snimanje pukne odmah -> fali RECORD_AUDIO dozvola (manifest + runtime zahtev je u onCreate).
2. Drzave ne stignu (onFailure, malformed JSON) -> ClientUtils mora lenient (create(gson), ne create()).
3. obrisiPoslednji ne radi -> DRZAVE tabela mora imati svoj _id (countries nema id sa servera).
4. Dugme se ne onemoguci/omoguci -> setEnabled(false) na klik dugmeta, setEnabled(true) u prvom Checkbox-u.
5. Uvek "ostalo 0" ili se ne brise -> prvo cekiraj drugi Checkbox jednom (napuni bazu), pa opet (brise).
6. recorder.stop() pukne -> zvao stop pre start; proveri recorder != null (vec je u kodu).
7. Lokacija null -> na emulatoru postavi lokaciju (Extended controls > Location > Send).
8. Proximity blokira dodir na vrhu -> prvi element ima marginTop 32dp; u emulatoru proximity postavi na vece od 0.
9. Promenio DB_CREATE pa puca -> deinstaliraj app sa emulatora pa pokreni ponovo.
10. Toast u callback-u sa this -> koristi MainActivity.this.
