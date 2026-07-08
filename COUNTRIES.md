=============================================
ENTITET: COUNTRIES / DRZAVE (Retrofit + SQLite)
=============================================

Za zadatke sa DRZAVAMA sa mocka dummy-json.mock.beeceptor.com (endpoint /countries).
POSEBNO: countries nema id sa servera, i vraca "los" JSON. Zato dve stvari OBAVEZNO:
   1. lenient Gson u ClientUtils (create(gson)) - inace puca "malformed JSON".
   2. svoj _id autoincrement u bazi - jer countries nema id (za "obrisi poslednji").

Opsta pravila su u 00 PRAVILA (posebno Pravilo 10 lenient, Pravilo 11 entitet bez id).
Nacini poziva su u ENTITET_POSTS, sekcija OKIDACI.

=============================================
PRAVI JSON JEDNE DRZAVE
=============================================

    {name: 'Afghanistan', code: 'AF'}

PAZI: kljucevi bez navodnika, jednostruki navodnici. To je "los" JSON -> treba lenient Gson.
Polja: name (tekst), code (tekst, dvoslovna oznaka). NEMA id.

=============================================
FIKSNI DEO (kopiraj redom, celi fajlovi)
=============================================

---------------------------------------------
1. build.gradle (dependencies) + Sync
---------------------------------------------

    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'

---------------------------------------------
2. AndroidManifest.xml (iznad <application>)
---------------------------------------------

    <uses-permission android:name="android.permission.INTERNET" />

---------------------------------------------
3. Country.java (model) - CEO FAJL
---------------------------------------------
GDE: novi fajl. New > Java Class > ime: Country. Bez id (server ga nema). Oba konstruktora.

    package com.example.kolokvijum2;

    public class Country {
        public String name;
        public String code;

        // prazan konstruktor - OBAVEZAN za Gson
        public Country() {
        }

        // konstruktor sa poljima - za citanje iz baze u objekat
        public Country(String name, String code) {
            this.name = name;
            this.code = code;
        }
    }

Napomena: nema @SerializedName (kljucevi name/code se poklapaju). Nema id polja.

---------------------------------------------
4. ApiService.java (INTERFEJS) - CEO FAJL
---------------------------------------------

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.GET;

    public interface ApiService {

        @GET("countries")
        Call<ArrayList<Country>> getCountries();
    }

Napomena: countries se najcesce samo GET-uje (lista). Ako treba POST, dodaj @POST("countries").

---------------------------------------------
5. ClientUtils.java - CEO FAJL (LENIENT, OBAVEZNO)
---------------------------------------------
GDE: novi fajl. VAZNO: create(gson), ne create(). Bez ovoga countries puca (malformed JSON).

    package com.example.kolokvijum2;

    import com.google.gson.Gson;
    import com.google.gson.GsonBuilder;
    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {

        public static final String SERVICE_API_PATH =
                "https://dummy-json.mock.beeceptor.com/";

        // lenient Gson - prihvata "los" JSON (jednostruki navodnici, kljucevi bez navodnika)
        public static Gson gson = new GsonBuilder()
                .setLenient()
                .create();

        public static Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(SERVICE_API_PATH)
                .addConverterFactory(GsonConverterFactory.create(gson))
                .build();

        public static ApiService apiService =
                retrofit.create(ApiService.class);
    }

Ako Logcat kaze "Use JsonReader.setLenient(true)" -> proveri da je create(gson), ne create().

---------------------------------------------
6. activity_main.xml (osnovni UI) - CEO FAJL
---------------------------------------------

    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:id="@+id/tvPrvi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Prvi"
            android:textSize="18sp" />

        <TextView
            android:id="@+id/tvDrugi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Drugi"
            android:textSize="18sp" />

        <Button
            android:id="@+id/dugme"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Ucitaj" />

        <CheckBox
            android:id="@+id/cb"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Checkbox" />

    </LinearLayout>

---------------------------------------------
7. MainActivity.java - KOSTUR (CEO FAJL)
---------------------------------------------

    package com.example.kolokvijum2;

    import android.os.Bundle;
    import android.util.Log;
    import android.widget.Button;
    import android.widget.CheckBox;
    import android.widget.TextView;
    import android.widget.Toast;
    import androidx.appcompat.app.AppCompatActivity;
    import java.util.ArrayList;
    import java.util.List;
    import retrofit2.Call;
    import retrofit2.Callback;
    import retrofit2.Response;

    public class MainActivity extends AppCompatActivity {

        private TextView tvPrvi, tvDrugi;
        private SQLiteHelper helper;
        private int brojCekiranja = 0;   // za "svaki naredni put"

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            tvPrvi = findViewById(R.id.tvPrvi);
            tvDrugi = findViewById(R.id.tvDrugi);
            helper = new SQLiteHelper(this);

            // OVDE okidaci i pozivi.

        }   // <<< KRAJ onCreate

        // <<< ISPOD ovoga metode (DEO A / B / C)

    }

=============================================
SQLiteHelper - CEO FAJL (sa svojim _id)
=============================================
GDE: novi fajl SQLiteHelper. KLJUCNO: _id autoincrement (countries nema id sa servera).

    package com.example.kolokvijum2;

    import android.content.ContentValues;
    import android.content.Context;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;
    import java.util.ArrayList;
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

        public int prebroj() {
            SQLiteDatabase db = getReadableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, null);
            int broj = c.getCount();
            c.close();
            db.close();
            return broj;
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

        public void obrisiPrvi() {
            SQLiteDatabase db = getWritableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
            if (c.moveToFirst()) {
                int id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
                db.delete(TABLE, COL_ID + "=" + id, null);
            }
            c.close();
            db.close();
        }

        public void obrisiSve() {
            SQLiteDatabase db = getWritableDatabase();
            db.delete(TABLE, null, null);
            db.close();
        }

        public Country vratiPrvi() {
            SQLiteDatabase db = getReadableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
            Country drzava = null;
            if (c.moveToFirst()) {
                drzava = new Country(
                        c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                        c.getString(c.getColumnIndexOrThrow(COL_CODE)));
            }
            c.close();
            db.close();
            return drzava;
        }

        public Country vratiPoRedu(int index) {
            SQLiteDatabase db = getReadableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC");
            Country drzava = null;
            if (c.moveToPosition(index)) {
                drzava = new Country(
                        c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                        c.getString(c.getColumnIndexOrThrow(COL_CODE)));
            }
            c.close();
            db.close();
            return drzava;
        }

        public List<Country> vratiSve() {
            List<Country> lista = new ArrayList<>();
            SQLiteDatabase db = getReadableDatabase();
            Cursor c = db.query(TABLE, null, null, null, null, null, null);
            if (c.moveToFirst()) {
                do {
                    lista.add(new Country(
                            c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                            c.getString(c.getColumnIndexOrThrow(COL_CODE))));
                } while (c.moveToNext());
            }
            c.close();
            db.close();
            return lista;
        }
    }

VAZNO: posto tabela ima _id, a menjas DB_CREATE, deinstaliraj app sa emulatora pre pokretanja.

=============================================
DEO A - RETROFIT (drzave sa neta)
=============================================
Metode idu ISPOD onCreate. POZIV u okidac (vidi ENTITET_POSTS, OKIDACI).

---------------------------------------------
A1 - Dobavi SVE drzave + prebroj
---------------------------------------------
    private void sveDrzave() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Toast.makeText(MainActivity.this, "Drzava: " + response.body().size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  sveDrzave();
    na dugme:        dugme.setOnClickListener(v -> sveDrzave());

---------------------------------------------
A2 - PRVA / TRECA / POSLEDNJA drzava iz liste
---------------------------------------------
    private void prvaDrzava() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Country> lista = response.body();
                    if (!lista.isEmpty()) {
                        tvPrvi.setText(lista.get(0).name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: lista.get(0) -> get(2) treca, get(size()-1) poslednja; .name -> .code.

---------------------------------------------
A3 - Ispisi sve (name) kao tekst
---------------------------------------------
    private void sveKaoTekst() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    for (Country c : response.body()) {
                        sb.append(c.name).append("\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: c.name -> c.code.

=============================================
DEO C - SPOJ (najcesce; countries skoro uvek ide u bazu)
=============================================

---------------------------------------------
C1 - Dobavi sve i sacuvaj u bazu (+ broj)
---------------------------------------------
    private void dobaviPaSacuvajSve() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dobaviPaSacuvajSve());

---------------------------------------------
C2 - CEO 2b ZADATAK (checkbox: prvi put sacuvaj, svaki sledeci obrisi poslednju)
---------------------------------------------
Zadatak: prvi klik na checkbox -> dobavi sve drzave i sacuvaj u bazu.
Svaki sledeci klik -> obrisi POSLEDNJU drzavu iz baze i u Toast prikazi koliko je ostalo.

GDE: polje private int brojCekiranja = 0; IZNAD onCreate. Listener UNUTAR onCreate.
Metoda dobaviPaSacuvajSve (C1) ISPOD onCreate.

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojCekiranja++;
            if (brojCekiranja == 1) {
                dobaviPaSacuvajSve();
            } else {
                helper.obrisiPoslednji();
                int ostalo = helper.prebroj();
                Toast.makeText(MainActivity.this, "Ostalo je " + ostalo + " drzava",
                        Toast.LENGTH_SHORT).show();
            }
        }
    });

Objasnjenje:
    brojCekiranja broji koliko puta je cekiran. Prvi put (==1) dobavi+sacuvaj (spoj, u onResponse).
    Svaki sledeci put (else) obrisi poslednji + prikazi koliko ostalo (cist SQLite, sveza vrednost).
    obrisiPoslednji radi jer tabela ima svoj _id (countries nema id, ali baza pravi svoj).
MENJAS: obrisiPoslednji -> obrisiPrvi ako zadatak trazi prvi; tekst Toast-a.

---------------------------------------------
C3 - Switch off: treca drzava iz baze
---------------------------------------------
    // u onCreate (else grana switcha):
    } else {
        Country treca = helper.vratiPoRedu(2);
        if (treca != null) {
            tvDrugi.setText(treca.name);
        }
    }

MENJAS: 2 -> koji po redu; treca.name -> treca.code.

---------------------------------------------
C4 - Dobavi+sacuvaj, pa prikazi PRVU drzavu iz baze
---------------------------------------------
    private void dobaviPaPrvaIzBaze() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    Country prva = helper.vratiPrvi();
                    if (prva != null) {
                        tvPrvi.setText(prva.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaPrvaIzBaze());
MENJAS: prva.name -> prva.code; vratiPrvi -> vratiPoRedu za N-tu.

---------------------------------------------
C5 - Dobavi+sacuvaj, pa ISPISI SVE iz baze u TextView
---------------------------------------------
    private void dobaviPaIspisiIzBaze() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    StringBuilder sb = new StringBuilder();
                    for (Country c : helper.vratiSve()) {
                        sb.append(c.name).append(" (").append(c.code).append(")\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaIspisiIzBaze());
MENJAS: c.name/c.code -> polja. Citas iz BAZE (vratiSve).

---------------------------------------------
C6 - Dobavi+sacuvaj, pa TRECA drzava iz baze (name + code)
---------------------------------------------
    private void dobaviPaTrecaIzBaze() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    Country treca = helper.vratiPoRedu(2);
                    if (treca != null) {
                        tvPrvi.setText(treca.name + " - " + treca.code);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaTrecaIzBaze());
MENJAS pri pozivu: vratiPoRedu(2) -> koji po redu.

---------------------------------------------
C7 - Dugme dobavi+sacuvaj; checkbox obrisi PRVU + koliko ostalo
---------------------------------------------
    // u onCreate:
    dugme.setOnClickListener(v -> dobaviPaSacuvajSve());   // C1

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            helper.obrisiPrvi();
            int ostalo = helper.prebroj();
            Toast.makeText(MainActivity.this, "Ostalo: " + ostalo + " drzava",
                    Toast.LENGTH_SHORT).show();
        }
    });

MENJAS: obrisiPrvi -> obrisiPoslednji po zadatku.

---------------------------------------------
C8 - Switch on dobavi+sacuvaj; switch off obrisi POSLEDNJU
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            dobaviPaSacuvajSve();
        } else {
            helper.obrisiPoslednji();
            int ostalo = helper.prebroj();
            Toast.makeText(MainActivity.this, "Ostalo: " + ostalo, Toast.LENGTH_SHORT).show();
        }
    });

MENJAS: grane on/off po zadatku.

---------------------------------------------
C9 - Prvi put dobavi+sacuvaj; svaki sledeci prikazi N-tu iz baze
---------------------------------------------
    private int brojCekiranja = 0;   // polje IZNAD onCreate

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojCekiranja++;
            if (brojCekiranja == 1) {
                dobaviPaSacuvajSve();
            } else {
                // svaki sledeci: prikazi drzavu na poziciji (brojCekiranja - 2)
                Country d = helper.vratiPoRedu(brojCekiranja - 2);
                if (d != null) {
                    tvPrvi.setText(d.name);
                }
            }
        }
    });

Objasnjenje: prvi put puni bazu; svaki naredni prikazuje sledecu drzavu po redu.
MENJAS: logika indeksa po zadatku.

---------------------------------------------
C10 - Dobavi+sacuvaj, pa prikazi koliko ima + prvu i poslednju
---------------------------------------------
    private void dobaviPaPregled() {
        Call<ArrayList<Country>> call = ClientUtils.apiService.getCountries();
        call.enqueue(new Callback<ArrayList<Country>>() {
            @Override
            public void onResponse(Call<ArrayList<Country>> call, Response<ArrayList<Country>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    int n = helper.prebroj();
                    Country prva = helper.vratiPrvi();
                    tvPrvi.setText("Ukupno: " + n);
                    if (prva != null) {
                        tvDrugi.setText("Prva: " + prva.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Country>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaPregled());
MENJAS: sta prikazujes u tvPrvi/tvDrugi.

=============================================
CESTE GRESKE (countries)
=============================================

1. onFailure: malformed JSON / setLenient -> ClientUtils mora create(gson), ne create() (Pravilo 10).
2. COL_ID cannot resolve / obrisiPoslednji puca -> nemas _id u DB_CREATE. Dodaj ga (Pravilo 11).
3. app puca posle dodavanja _id -> deinstaliraj app sa emulatora pa pokreni.
4. uvek "ostalo 0" -> baza prazna jer GET pao (skoro uvek lenient, tacka 1).
5. dva listenera na isti checkbox -> drugi ponistava prvi; ostavi samo jedan.
6. metoda vraca Country a nista se ne desi -> uhvati: Country x = helper.vratiPrvi();
