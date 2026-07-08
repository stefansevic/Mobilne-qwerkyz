=============================================
ENTITET: CONTINENTS / KONTINENTI (Retrofit + SQLite)
=============================================

Za zadatke sa KONTINENTIMA (endpoint /continents). Ovo je bas originalni pali kolokvijum
(kontinenti + populacija + broj drzava). Delovi: A) Retrofit  B) SQLite  C) spoj.
Opsta pravila: 00 PRAVILA. Nacini poziva: ENTITET_POSTS, OKIDACI. ClientUtils je lenient.

Posebnosti ovog entiteta:
   - populacija i povrsina su VELIKI brojevi -> long (ne int).
   - countries je BROJ (npr. 54), ne lista. "broj drzava" citas direktno.
   - lines, oceans, developedCountries su LISTE (List<String>).

=============================================
PRAVI JSON JEDNOG KONTINENTA
=============================================

    {
      "code": "AF",
      "name": "Africa",
      "areaSqKm": 30370000,
      "population": 1340598000,
      "lines": ["Equator", "Prime Meridian"],
      "countries": 54,
      "oceans": ["Atlantic Ocean", "Indian Ocean"],
      "developedCountries": ["South Africa", "Egypt", "Nigeria"]
    }

Polja: code, name (tekst); areaSqKm, population (long, veliki); countries (int, broj drzava);
lines, oceans, developedCountries (List<String>). Nema donje crte -> @SerializedName nije potreban.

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
3. Continent.java (model) - CEO FAJL (oba konstruktora)
---------------------------------------------
GDE: novi fajl. New > Java Class > ime: Continent.

    package com.example.kolokvijum2;

    import java.util.List;

    public class Continent {
        public String code;
        public String name;
        public long areaSqKm;
        public long population;
        public int countries;        // BROJ drzava (npr. 54)
        public List<String> lines;
        public List<String> oceans;
        public List<String> developedCountries;

        // prazan konstruktor - OBAVEZAN za Gson
        public Continent() {
        }

        // konstruktor sa poljima - za citanje iz baze u objekat
        public Continent(String name, long population, int countries) {
            this.name = name;
            this.population = population;
            this.countries = countries;
        }
    }

Napomena o listama: Gson niz iz JSON-a mapira u List<String>. Iz liste uzimas .size() (koliko)
    ili .get(0) (prvi). U bazu obicno ne cuvas celu listu, nego njen size ili prvi element.

---------------------------------------------
4. ApiService.java (INTERFEJS) - CEO FAJL
---------------------------------------------

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.GET;

    public interface ApiService {

        @GET("continents")
        Call<ArrayList<Continent>> getContinents();
    }

---------------------------------------------
5. ClientUtils.java - CEO FAJL (LENIENT)
---------------------------------------------

    package com.example.kolokvijum2;

    import com.google.gson.Gson;
    import com.google.gson.GsonBuilder;
    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {

        public static final String SERVICE_API_PATH =
                "https://dummy-json.mock.beeceptor.com/";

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

        <CheckBox
            android:id="@+id/cb1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Prvi" />

        <CheckBox
            android:id="@+id/cb2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Drugi" />

    </LinearLayout>

---------------------------------------------
7. MainActivity.java - KOSTUR (CEO FAJL)
---------------------------------------------

    package com.example.kolokvijum2;

    import android.os.Bundle;
    import android.util.Log;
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
DEO A - RETROFIT (kontinenti sa neta)
=============================================

---------------------------------------------
A1 - Dobavi SVE + prebroj
---------------------------------------------
    private void sviKontinenti() {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Toast.makeText(MainActivity.this, "Kontinenata: " + response.body().size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  sviKontinenti();
    na dugme:        dugme.setOnClickListener(v -> sviKontinenti());

---------------------------------------------
A2 - BROJ DRZAVA TRECEG kontinenta (countries je broj)  [pali kolokvijum]
---------------------------------------------
    private void brojDrzavaTreceg() {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Continent> lista = response.body();
                    if (lista.size() >= 3) {
                        tvPrvi.setText(String.valueOf(lista.get(2).countries));
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Objasnjenje: lista.get(2) je treci kontinent. countries je BROJ (int), pa ga direktno prikazes.
    String.valueOf(broj) pretvara broj u tekst za setText.
MENJAS: get(2) -> koji po redu; .countries -> polje.
Napomena: countries je broj (54), pa .countries direktno. Da je lista, koristio bi .size().

---------------------------------------------
A3 - Prvi / N-ti / poslednji kontinent (name)
---------------------------------------------
    private void prviKontinent() {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Continent> lista = response.body();
                    if (!lista.isEmpty()) {
                        tvPrvi.setText(lista.get(0).name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: get(0) -> get(2) treci, get(size()-1) poslednji; .name -> polje.

---------------------------------------------
A4 - Kontinent sa NAJVECOM populacijom (max)
---------------------------------------------
    private void najveci() {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Continent> lista = response.body();
                    if (!lista.isEmpty()) {
                        Continent max = lista.get(0);
                        for (Continent k : lista) {
                            if (k.population > max.population) {
                                max = k;
                            }
                        }
                        tvPrvi.setText(max.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: k.population -> polje (> najveci, < najmanji); max.name -> sta prikazujes.

---------------------------------------------
A5 - Kontinenti preko praga populacije (broj + ispis)
---------------------------------------------
    private void prekoPraga(long prag) {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    int brojac = 0;
                    for (Continent k : response.body()) {
                        if (k.population > prag) {
                            sb.append(k.name).append("\n");
                            brojac++;
                        }
                    }
                    tvPrvi.setText("Ima " + brojac + ":\n" + sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  prekoPraga(1000000000L);
MENJAS pri pozivu: prag (L na kraju za long).
MENJAS u kodu: k.population > prag -> polje i znak.

---------------------------------------------
A6 - Rad sa LISTOM u kontinentu (lines / oceans / developedCountries)
---------------------------------------------
    private void linijePrvog() {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Continent> lista = response.body();
                    if (!lista.isEmpty()) {
                        Continent prvi = lista.get(0);
                        // koliko linija:
                        int brojLinija = prvi.lines.size();
                        // prva linija:
                        String prvaLinija = prvi.lines.get(0);
                        tvPrvi.setText("Linija: " + brojLinija + ", prva: " + prvaLinija);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Objasnjenje: lines/oceans/developedCountries su liste. .size() daje koliko, .get(0) prvi element.
MENJAS: prvi.lines -> prvi.oceans / prvi.developedCountries; .size() ili .get(0) po zadatku.
Napomena: proveri da lista nije prazna pre .get(0) (ako moze biti prazna).

=============================================
DEO B - SQLITE (kontinenti u bazi)
=============================================

---------------------------------------------
B0 - SQLiteHelper - CEO FAJL
---------------------------------------------
GDE: novi fajl. Cuvamo code, name, population (long), broj_drzava (countries). Liste ne cuvamo.

    package com.example.kolokvijum2;

    import android.content.ContentValues;
    import android.content.Context;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;
    import java.util.ArrayList;
    import java.util.List;

    public class SQLiteHelper extends SQLiteOpenHelper {

        public static final String TABLE = "KONTINENTI";
        public static final String COL_ID = "_id";
        public static final String COL_NAME = "name";
        public static final String COL_POPULATION = "population";
        public static final String COL_COUNTRIES = "broj_drzava";

        private static final String DB_NAME = "kolokvijum.db";
        private static final int DB_VERSION = 1;

        private static final String DB_CREATE = "create table " + TABLE + "("
                + COL_ID + " integer primary key autoincrement, "
                + COL_NAME + " text, "
                + COL_POPULATION + " integer, "
                + COL_COUNTRIES + " integer"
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

        // ---- metode ----
    }

Napomena: population je integer u SQLite (drzi i velike brojeve), citaj sa getLong.
    broj_drzava cuva countries (int).

---------------------------------------------
B1 - Ubaci kontinent (iz objekta)
---------------------------------------------
    public void dodaj(Continent k) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_NAME, k.name);
        v.put(COL_POPULATION, k.population);
        v.put(COL_COUNTRIES, k.countries);
        db.insert(TABLE, null, v);
        db.close();
    }

---------------------------------------------
B2 - Prebroj
---------------------------------------------
    public int prebroj() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        int broj = c.getCount();
        c.close();
        db.close();
        return broj;
    }

---------------------------------------------
B3 - N-ti kontinent iz baze (TRECI) i njegov broj drzava  [pali kolokvijum, verzija iz baze]
---------------------------------------------
    public Continent vratiPoRedu(int index) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC");
        Continent k = null;
        if (c.moveToPosition(index)) {
            k = new Continent(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getLong(c.getColumnIndexOrThrow(COL_POPULATION)),
                    c.getInt(c.getColumnIndexOrThrow(COL_COUNTRIES)));
        }
        c.close();
        db.close();
        return k;
    }

POZIV (broj drzava treceg kontinenta IZ BAZE):
    Continent treci = helper.vratiPoRedu(2);
    if (treci != null) {
        tvPrvi.setText(String.valueOf(treci.countries));
    }
MENJAS: 2 -> koji po redu; treci.countries -> polje (population, name).

---------------------------------------------
B4 - Prvi / poslednji / obrisi / sacuvaj lista
---------------------------------------------
    public Continent vratiPrvi() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        Continent k = null;
        if (c.moveToFirst()) {
            k = new Continent(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getLong(c.getColumnIndexOrThrow(COL_POPULATION)),
                    c.getInt(c.getColumnIndexOrThrow(COL_COUNTRIES)));
        }
        c.close();
        db.close();
        return k;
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

    public void sacuvajListu(List<Continent> lista) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Continent k : lista) {
            ContentValues v = new ContentValues();
            v.put(COL_NAME, k.name);
            v.put(COL_POPULATION, k.population);
            v.put(COL_COUNTRIES, k.countries);
            db.insert(TABLE, null, v);
        }
        db.close();
    }

    public void sacuvajAko(List<Continent> lista, long prag) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Continent k : lista) {
            if (k.population > prag) {
                ContentValues v = new ContentValues();
                v.put(COL_NAME, k.name);
                v.put(COL_POPULATION, k.population);
                v.put(COL_COUNTRIES, k.countries);
                db.insert(TABLE, null, v);
            }
        }
        db.close();
    }

MENJAS: sacuvajAko filter k.population > prag -> polje i znak. Za obrisiPrvi/vratiSve isto kao ENTITET_POSTS.

=============================================
DEO C - SPOJ (najcesce; bas pali kolokvijum)
=============================================

---------------------------------------------
C1 - Dobavi kontinente i sacuvaj SAMO preko praga (+ broj)  [pali kolokvijum, tacka 1]
---------------------------------------------
    private void dobaviPaSacuvaj() {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajAko(response.body(), 10000);
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    prvi checkbox:  if (isChecked) dobaviPaSacuvaj();
MENJAS pri pozivu: 10000 -> prag iz zadatka.

---------------------------------------------
C2 - CEO PALI KOLOKVIJUM (dva checkboxa)
---------------------------------------------
Zadatak: prvi checkbox -> dobavi kontinente, sacuvaj one sa populacijom > prag.
Drugi checkbox -> u TextView broj drzava TRECEG kontinenta iz baze.

    // U onCreate:
    CheckBox cb1 = findViewById(R.id.cb1);
    cb1.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            dobaviPaSacuvaj();          // dobavi + sacuvaj sa filterom (C1)
        }
    });

    CheckBox cb2 = findViewById(R.id.cb2);
    cb2.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            Continent treci = helper.vratiPoRedu(2);    // treci iz baze (B3)
            if (treci != null) {
                tvPrvi.setText(String.valueOf(treci.countries));
            }
        }
    });

    // dobaviPaSacuvaj (C1) je ISPOD onCreate.

Objasnjenje:
    - cb1: SPOJ (dobavi -> sacuvaj sa filterom), sve u onResponse.
    - cb2: CIST SQLite (baza vec puna) -> vratiPoRedu(2), procitaj countries.
    Redosled: prvo cekiraj cb1 (napuni bazu), pa cb2 (citaj treci). Ako cb2 pre cb1, baza prazna.
MENJAS: prag u dobaviPaSacuvaj; treci.countries -> polje; id-jeve checkboxova.

=============================================
CESTE GRESKE (kontinenti)
=============================================

1. populacija/povrsina pogresna -> koristi long i getLong (int puca preko ~2.1 milijarde).
2. countries tretiras kao listu -> to je BROJ (int), citaj direktno (.countries), ne .size().
3. lines/oceans -> to su LISTE, koristi .size() ili .get(0).
4. onFailure malformed JSON -> ClientUtils mora lenient (create(gson)).
5. cb2 pre cb1 -> baza prazna, treci null. Prvo napuni (cb1) pa citaj (cb2).
6. metoda vraca kontinent a nista se ne desi -> uhvati: Continent x = helper.vratiPoRedu(2);
