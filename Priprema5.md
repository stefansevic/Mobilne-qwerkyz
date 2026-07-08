# Priprema 5 (priprema za K2)

Spaja: proximity senzor (+ Toast prag), kameru (cuvanje u cache + putanja u Toast),
Retrofit (GET kontinenti) + SQLite (cuvanje sa filterom populacije),
broj drzava treceg kontinenta iz baze, i lokaciju (lat/long).



## Mapiranje zadatak na temu (gde da pogledas)

Zadatak 1 (UI: 2 CheckBox, ImageButton, 2 TextView): nasi fajlovi napravljeni (WIDGETI)
Zadatak 3 (proximity u TextView + Toast "blizu" ispod 5): nasi fajlovi napravljeni (SENZORI, PROX)
Zadatak 4 (ImageButton kamera, cuvanje u cache, putanja u Toast): nasi fajlovi napravljeni (MULTIMEDIJA, FOTO)
Zadatak 5 (model kontinenti + baza): nasi fajlovi napravljeni (ENTITET\_CONTINENTS, SQLITE)
Zadatak 6 (dobavi sve, sacuvaj populacija > 10000): nasi fajlovi napravljeni (ENTITET\_CONTINENTS DEO C)
Zadatak 7 (broj drzava 3. kontinenta iz baze / lokacija): nasi fajlovi napravljeni (ENTITET\_CONTINENTS + LOKACIJA)



## Preporuceni redosled rada

1. Projekat, biblioteke (build.gradle) i dozvole (manifest) - infrastruktura.
2. XML sa svim elementima.
3. Model Continent, pa Retrofit (ApiService, ClientUtils).
4. SQLiteHelper (baza za kontinente).
5. MainActivity deo po deo: proximity senzor, kamera (ImageButton), prvi CheckBox (Retrofit + baza),
drugi CheckBox (broj drzava iz baze / lokacija).



## KORAK 1: build.gradle (Module: app)

Unutar dependencies dodaj:

&#x20;   implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'
    implementation 'com.google.android.gms:play-services-location:21.0.1'


Klikni Sync Now.



## KORAK 2: AndroidManifest.xml (iznad application taga)

&#x20;   <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS\_FINE\_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS\_COARSE\_LOCATION" />





## KORAK 3: activity\_main.xml (zameni ceo sadrzaj)

&#x20;   <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout\_width="match\_parent"
        android:layout\_height="match\_parent"
        android:orientation="vertical"
        android:padding="16dp">

        <CheckBox
            android:id="@+id/cb1"
            android:layout\_width="wrap\_content"
            android:layout\_height="wrap\_content"

&#x09;    android:layout\_marginTop="32dp"
            android:text="Dobavi kontinente" />

        <CheckBox
            android:id="@+id/cb2"
            android:layout\_width="wrap\_content"
            android:layout\_height="wrap\_content"
            android:layout\_marginTop="8dp"
            android:text="Prikazi" />

        <ImageButton
            android:id="@+id/ib"
            android:layout\_width="120dp"
            android:layout\_height="120dp"
            android:layout\_marginTop="12dp"
            android:background="#DDDDDD"
            android:src="@android:drawable/ic\_menu\_camera" />

        <TextView
            android:id="@+id/tvPrvi"
            android:layout\_width="match\_parent"
            android:layout\_height="wrap\_content"
            android:layout\_marginTop="12dp"
            android:text="Proximity:"
            android:textSize="16sp" />

        <TextView
            android:id="@+id/tvDrugi"
            android:layout\_width="match\_parent"
            android:layout\_height="wrap\_content"
            android:layout\_marginTop="8dp"
            android:text="Drugi TextView"
            android:textSize="16sp" />

    </LinearLayout>





## KORAK 4: model Continent

New, Java Class, ime Continent:

&#x20;   package com.example.kolokvijum2;

    public class Continent {
        public String code;
        public String name;
        public long areaSqKm;
        public long population;
        public int countries;

        public Continent() {
        }

        public Continent(String name, long population, int countries) {
            this.name = name;
            this.population = population;
            this.countries = countries;
        }
    }





## KORAK 5: interfejs ApiService

New, Java Class, tip Interface, ime ApiService:

&#x20;   package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.GET;

    public interface ApiService {
        @GET("continents")
        Call<ArrayList<Continent>> getContinents();
    }





## KORAK 6: ClientUtils

New, Java Class, ime ClientUtils:

&#x20;   package com.example.kolokvijum2;

    import com.google.gson.Gson;
    import com.google.gson.GsonBuilder;
    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {
        public static final String SERVICE\_API\_PATH = "https://dummy-json.mock.beeceptor.com/";

        public static Gson gson = new GsonBuilder()
                .setLenient()
                .create();

        public static Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(SERVICE\_API\_PATH)
                .addConverterFactory(GsonConverterFactory.create(gson))
                .build();

        public static ApiService apiService = retrofit.create(ApiService.class);
    }





## KORAK 7: SQLiteHelper

New, Java Class, ime SQLiteHelper:

&#x20;   package com.example.kolokvijum2;

    import android.content.ContentValues;
    import android.content.Context;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;
    import java.util.List;

    public class SQLiteHelper extends SQLiteOpenHelper {

        public static final String TABLE = "KONTINENTI";
        public static final String COL\_ID = "\_id";
        public static final String COL\_NAME = "name";
        public static final String COL\_POPULATION = "population";
        public static final String COL\_COUNTRIES = "broj\_drzava";

        private static final String DB\_NAME = "kolokvijum.db";
        private static final int DB\_VERSION = 1;

        private static final String DB\_CREATE = "create table " + TABLE + "("
                + COL\_ID + " integer primary key autoincrement, "
                + COL\_NAME + " text, "
                + COL\_POPULATION + " integer, "
                + COL\_COUNTRIES + " integer"
                + ")";

        public SQLiteHelper(Context context) {
            super(context, DB\_NAME, null, DB\_VERSION);
        }

        @Override
        public void onCreate(SQLiteDatabase db) {
            db.execSQL(DB\_CREATE);
        }

        @Override
        public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
            db.execSQL("DROP TABLE IF EXISTS " + TABLE);
            onCreate(db);
        }

        public void sacuvajAko(List<Continent> lista, long prag) {
            SQLiteDatabase db = getWritableDatabase();
            db.delete(TABLE, null, null);
            for (Continent k : lista) {
                if (k.population > prag) {
                    ContentValues v = new ContentValues();
                    v.put(COL\_NAME, k.name);
                    v.put(COL\_POPULATION, k.population);
                    v.put(COL\_COUNTRIES, k.countries);
                    db.insert(TABLE, null, v);
                }
            }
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

        public Continent vratiPoRedu(int index) {
            SQLiteDatabase db = getReadableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, COL\_ID + " ASC");
            Continent k = null;
            if (c.moveToPosition(index)) {
                k = new Continent(
                        c.getString(c.getColumnIndexOrThrow(COL\_NAME)),
                        c.getLong(c.getColumnIndexOrThrow(COL\_POPULATION)),
                        c.getInt(c.getColumnIndexOrThrow(COL\_COUNTRIES)));
            }
            c.close();
            db.close();
            return k;
        }
    }





## KORAK 8: MainActivity.java (cela klasa)

&#x20;   package com.example.kolokvijum2;

    import android.Manifest;
    import android.content.Intent;
    import android.content.pm.PackageManager;
    import android.graphics.Bitmap;
    import android.hardware.Sensor;
    import android.hardware.SensorEvent;
    import android.hardware.SensorEventListener;
    import android.hardware.SensorManager;
    import android.os.Bundle;
    import android.provider.MediaStore;
    import android.util.Log;
    import android.widget.CheckBox;
    import android.widget.ImageButton;
    import android.widget.TextView;
    import android.widget.Toast;
    import androidx.activity.result.ActivityResultLauncher;
    import androidx.activity.result.contract.ActivityResultContracts;
    import androidx.appcompat.app.AppCompatActivity;
    import androidx.core.app.ActivityCompat;
    import androidx.core.content.ContextCompat;
    import com.google.android.gms.location.FusedLocationProviderClient;
    import com.google.android.gms.location.LocationServices;
    import java.io.FileOutputStream;
    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.Callback;
    import retrofit2.Response;

    public class MainActivity extends AppCompatActivity implements SensorEventListener {

        private CheckBox cb1, cb2;
        private ImageButton ib;
        private TextView tvPrvi, tvDrugi;

        private SensorManager sensorManager;
        private Sensor proximity;
        private boolean biloBlizu = false;

        private FusedLocationProviderClient fusedLocationClient;
        private SQLiteHelper helper;

        private ActivityResultLauncher<Intent> kameraLauncher;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity\_main);

            cb1 = findViewById(R.id.cb1);
            cb2 = findViewById(R.id.cb2);
            ib = findViewById(R.id.ib);
            tvPrvi = findViewById(R.id.tvPrvi);
            tvDrugi = findViewById(R.id.tvDrugi);

            sensorManager = (SensorManager) getSystemService(SENSOR\_SERVICE);
            proximity = sensorManager.getDefaultSensor(Sensor.TYPE\_PROXIMITY);

            fusedLocationClient = LocationServices.getFusedLocationProviderClient(this);
            helper = new SQLiteHelper(this);

            ActivityCompat.requestPermissions(this,
                    new String\[]{Manifest.permission.ACCESS\_FINE\_LOCATION}, 1);

            kameraLauncher = registerForActivityResult(
                    new ActivityResultContracts.StartActivityForResult(),
                    result -> {
                        if (result.getResultCode() == RESULT\_OK \&\& result.getData() != null) {
                            Bitmap slika = (Bitmap) result.getData().getExtras().get("data");
                            try {
                                String putanja = getCacheDir().getAbsolutePath() + "/slika.jpg";
                                FileOutputStream fos = new FileOutputStream(putanja);
                                slika.compress(Bitmap.CompressFormat.JPEG, 100, fos);
                                fos.close();
                                Toast.makeText(MainActivity.this, "Sacuvano: " + putanja,
                                        Toast.LENGTH\_LONG).show();
                            } catch (Exception e) {
                                Log.e("KAMERA", "Greska: " + e.getMessage());
                            }
                        }
                    });

            ib.setOnClickListener(v ->
                    kameraLauncher.launch(new Intent(MediaStore.ACTION\_IMAGE\_CAPTURE)));

            cb1.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    dobaviPaSacuvaj();
                }
            });

            cb2.setOnCheckedChangeListener((buttonView, isChecked) -> {
                if (isChecked) {
                    Continent treci = helper.vratiPoRedu(2);
                    if (treci != null) {
                        tvDrugi.setText("Broj drzava: " + treci.countries);
                    }
                } else {
                    prikaziLokaciju();
                }
            });
        }

        private void dobaviPaSacuvaj() {
            ClientUtils.apiService.getContinents().enqueue(new Callback<ArrayList<Continent>>() {
                @Override
                public void onResponse(Call<ArrayList<Continent>> call,
                                       Response<ArrayList<Continent>> response) {
                    if (response.isSuccessful() \&\& response.body() != null) {
                        helper.sacuvajAko(response.body(), 10000);
                        Toast.makeText(MainActivity.this, "U bazi: " + helper.prebroj(),
                                Toast.LENGTH\_SHORT).show();
                    }
                }
                @Override
                public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                    Log.e("RETROFIT", "Greska: " + t.getMessage());
                }
            });
        }

        private void prikaziLokaciju() {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS\_FINE\_LOCATION)
                    != PackageManager.PERMISSION\_GRANTED) {
                return;
            }
            fusedLocationClient.getLastLocation().addOnSuccessListener(this, location -> {
                if (location != null) {
                    tvDrugi.setText("Lat: " + location.getLatitude()
                            + " Long: " + location.getLongitude());
                } else {
                    tvDrugi.setText("Lokacija nije dostupna");
                }
            });
        }

        @Override
        protected void onResume() {
            super.onResume();
            if (proximity != null) {
                sensorManager.registerListener(this, proximity, SensorManager.SENSOR\_DELAY\_NORMAL);
            }
        }

        @Override
        protected void onPause() {
            super.onPause();
            sensorManager.unregisterListener(this);
        }

        @Override
        public void onSensorChanged(SensorEvent event) {
            if (event.sensor.getType() == Sensor.TYPE\_PROXIMITY) {
                float vrednost = event.values\[0];
                tvPrvi.setText("Proximity: " + vrednost);
                if (vrednost < 5) {
                    if (!biloBlizu) {
                        Toast.makeText(this, "blizu", Toast.LENGTH\_SHORT).show();
                        biloBlizu = true;
                    }
                } else {
                    biloBlizu = false;
                }
            }
        }

        @Override
        public void onAccuracyChanged(Sensor sensor, int accuracy) {
        }
    }





## Ceste greske u ovom zadatku koje mogu da se dese

1. Kontinenti ne stignu (onFailure, malformed JSON) -> ClientUtils mora lenient (create(gson), ne create()).
2. broj\_drzava pogresan -> countries je BROJ (int) u JSON-u, citaj direktno; populacija je long (getLong).
3. vratiPoRedu(2) vrati null -> baza nema 3 kontinenta (prvo cekiraj cb1 da se napuni), zato provera != null.
4. Redosled na cb2: prvo cekiraj cb1 (napuni bazu), pa cb2 (cita treci). Ako cb2 pre cb1, baza prazna.
5. Lokacija null -> na emulatoru postavi lokaciju (Extended controls > Location > Send).
6. Proximity Toast se ponavlja -> zastavica biloBlizu salje "blizu" jednom po priblizavanju.
7. Slika u cache pukne -> proveri da je result RESULT\_OK i data != null pre citanja Bitmap-a.
8. Promenio DB\_CREATE pa puca -> deinstaliraj app sa emulatora pa pokreni ponovo.
9. Toast unutar callback-a/launcher-a -> koristi MainActivity.this (ne this).

