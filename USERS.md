=============================================
ENTITET: USERS / KORISNICI (Retrofit + SQLite)
=============================================

Za zadatke sa KORISNICIMA (endpoint /users). Delovi: A) Retrofit  B) SQLite  C) spoj.
Opsta pravila: 00 PRAVILA. Nacini poziva (dugme/checkbox/switch/EditText): ENTITET_POSTS, OKIDACI.

Konvencija: kod je uvucen blok (lepi se). GDE, POZIV, MENJAS su uputstva (ne lepe se).

=============================================
CHECKLISTA ZA GET (uradi ovim redom)
=============================================

   [ ] 1. build.gradle (dependencies): gson + retrofit + converter-gson, pa Sync
   [ ] 2. AndroidManifest: INTERNET dozvola (iznad <application>)
   [ ] 3. User.java (model) - polja = JSON kljucevi
   [ ] 4. ApiService (interfejs) - @GET("users")
   [ ] 5. ClientUtils - LENIENT (create(gson)) + link
   [ ] 6. MainActivity - metoda sa call.enqueue
   [ ] 7. pozovi metodu iz okidaca

Pada u onFailure -> Sync (1), INTERNET (2), link (5), ili malformed JSON (lenient, Pravilo 10).

=============================================
PRAVI JSON JEDNOG KORISNIKA
=============================================

    {
      "id": 1,
      "name": "Emily Johnson",
      "company": "ABC Corporation",
      "username": "emily_johnson",
      "email": "emily.johnson@abccorporation.com",
      "address": "123 Main St",
      "zip": "12345",
      "state": "California",
      "country": "USA",
      "phone": "+1-555-123-4567",
      "photo": "..."
    }

Polja: id (broj); name, company, username, email, address, zip, state, country, phone, photo (tekst).
Nema donje crte -> @SerializedName nije potreban.

=============================================
FIKSNI DEO (kopiraj redom, celi fajlovi)
=============================================

---------------------------------------------
1. build.gradle (Module: app)
---------------------------------------------
GDE: u blok dependencies { ... }:

    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'

Pa Sync Now.

---------------------------------------------
2. AndroidManifest.xml
---------------------------------------------
GDE: iznad <application>:

    <uses-permission android:name="android.permission.INTERNET" />

---------------------------------------------
3. User.java (model) - CEO FAJL (oba konstruktora)
---------------------------------------------
GDE: novi fajl. New > Java Class > ime: User. Uzeta cesta polja; dodaj jos ako zadatak trazi.

    package com.example.kolokvijum2;

    public class User {
        public int id;
        public String name;
        public String company;
        public String username;
        public String email;
        public String address;
        public String zip;
        public String state;
        public String country;
        public String phone;

        // prazan konstruktor - OBAVEZAN za Gson
        public User() {
        }

        // konstruktor sa poljima - za citanje iz baze u objekat
        public User(String name, String email, String country) {
            this.name = name;
            this.email = email;
            this.country = country;
        }
    }

Napomena: NE moras sva polja (Gson ignorise visak). Ako u konstruktor treba jos polja
(npr. i company), samo prosiri konstruktor i uskladi citanje iz baze.

---------------------------------------------
4. ApiService.java (INTERFEJS) - CEO FAJL
---------------------------------------------
GDE: novi fajl. New > Java Class > tip Interface (NE Class) > ime: ApiService.

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.Body;
    import retrofit2.http.GET;
    import retrofit2.http.POST;
    import retrofit2.http.PUT;
    import retrofit2.http.Path;

    public interface ApiService {

        @GET("users")
        Call<ArrayList<User>> getUsers();

        @GET("users/{id}")
        Call<User> getUser(@Path("id") int id);

        @POST("users")
        Call<User> addUser(@Body User user);

        @PUT("users/{id}")
        Call<User> updateUser(@Path("id") int id, @Body User user);
    }

Napomena: za cist GET dovoljne su getUsers i getUser. POST/PUT dodaj samo ako zadatak trazi.

---------------------------------------------
5. ClientUtils.java - CEO FAJL (LENIENT)
---------------------------------------------
GDE: novi fajl. VAZNO: create(gson), ne create() (Pravilo 10).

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
DEO A - RETROFIT (korisnici sa neta)
=============================================

Metode ISPOD onCreate. POZIV u okidac (ENTITET_POSTS, OKIDACI).

---------------------------------------------
A1 - Dobavi SVE + broj korisnika (vezbe 7)
---------------------------------------------
    private void sviKorisnici() {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Toast.makeText(MainActivity.this, "Korisnika: " + response.body().size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  sviKorisnici();
    na dugme:        dugme.setOnClickListener(v -> sviKorisnici());
    na checkbox:     if (isChecked) sviKorisnici();
MENJAS: nista bitno.

---------------------------------------------
A2 - Jedan korisnik po id
---------------------------------------------
    private void jedanKorisnik(int id) {
        Call<User> call = ClientUtils.apiService.getUser(id);
        call.enqueue(new Callback<User>() {
            @Override
            public void onResponse(Call<User> call, Response<User> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText(response.body().name);
                }
            }
            @Override
            public void onFailure(Call<User> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  jedanKorisnik(1);
    na dugme:        dugme.setOnClickListener(v -> jedanKorisnik(1));
MENJAS pri pozivu: 1 -> id.
MENJAS u kodu: response.body().name -> polje (email, company, country).

---------------------------------------------
A3 - PRVI korisnik (name prvog u listi)
---------------------------------------------
    private void prviKorisnik() {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<User> lista = response.body();
                    if (!lista.isEmpty()) {
                        tvPrvi.setText(lista.get(0).name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  prviKorisnik();
    na dugme:        dugme.setOnClickListener(v -> prviKorisnik());
MENJAS: get(0) -> get(2) treci, get(size()-1) poslednji; .name -> polje.
Napomena: "prvi" NIJE getUser(1). Ako pise "prvi u listi", uzmi get(0).

---------------------------------------------
A4 - DRUGI / TRECI / POSLEDNJI korisnik iz liste
---------------------------------------------
    // treci:
    if (lista.size() >= 3) {
        tvPrvi.setText(lista.get(2).name);
    }

    // poslednji:
    if (!lista.isEmpty()) {
        tvPrvi.setText(lista.get(lista.size() - 1).name);
    }

PODSETNIK: prvi get(0), drugi get(1), treci get(2), poslednji get(size()-1), N-ti get(N-1).
MENJAS: broj u get(...) -> koji po redu; .name -> polje.

---------------------------------------------
A5 - Filter po drzavi (country == "USA")
---------------------------------------------
    private void izDrzave(String drzava) {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    int brojac = 0;
                    for (User u : response.body()) {
                        if (u.country.equals(drzava)) {
                            sb.append(u.name).append("\n");
                            brojac++;
                        }
                    }
                    tvPrvi.setText("Ima " + brojac + ":\n" + sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> izDrzave("USA"));
MENJAS pri pozivu: "USA" -> vrednost.
MENJAS u kodu: u.country -> polje; .equals za tacno, .contains za "sadrzi" (za tekst NE ==).

---------------------------------------------
A6 - Pretraga po imenu (EditText tekst)
---------------------------------------------
    private void trazi(String tekst) {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    for (User u : response.body()) {
                        if (u.name.contains(tekst)) {
                            tvPrvi.setText(u.email);
                            break;
                        }
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV: iz EditText-a (okidac 6 u OKIDACI):  trazi(s.toString());
MENJAS: u.name -> polje pretrage; u.email -> sta prikazujes.

---------------------------------------------
A7 - Ispisi sve (name) kao tekst
---------------------------------------------
    private void sviNazivi() {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    for (User u : response.body()) {
                        sb.append(u.name).append("\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> sviNazivi());
MENJAS: u.name -> polje.

---------------------------------------------
A8 - Dodaj korisnika (POST)
---------------------------------------------
    private void dodajKorisnika() {
        User u = new User();
        u.name = "Pera Peric";
        u.email = "pera@pera.rs";
        u.country = "Serbia";
        Call<User> call = ClientUtils.apiService.addUser(u);
        call.enqueue(new Callback<User>() {
            @Override
            public void onResponse(Call<User> call, Response<User> response) {
                if (response.code() == 200 || response.code() == 201) {
                    Toast.makeText(MainActivity.this, "Dodat id: " + response.body().id,
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<User> call, Throwable t) {
                Log.e("RETROFIT", "POST greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dodajKorisnika());
MENJAS: polja u.name/u.email/u.country -> po zadatku.

---------------------------------------------
A9 - Azuriraj korisnika (PUT): dobavi, izmeni, posalji, Toast
---------------------------------------------
    private void azurirajKorisnika(int id) {
        Call<User> getCall = ClientUtils.apiService.getUser(id);
        getCall.enqueue(new Callback<User>() {
            @Override
            public void onResponse(Call<User> call, Response<User> response) {
                if (response.isSuccessful() && response.body() != null) {
                    User u = response.body();
                    u.email = "novi@email.rs";
                    Call<User> putCall = ClientUtils.apiService.updateUser(id, u);
                    putCall.enqueue(new Callback<User>() {
                        @Override
                        public void onResponse(Call<User> call, Response<User> response) {
                            if (response.isSuccessful() && response.body() != null) {
                                Toast.makeText(MainActivity.this, "Novi email: " + response.body().email,
                                        Toast.LENGTH_LONG).show();
                            }
                        }
                        @Override
                        public void onFailure(Call<User> call, Throwable t) {
                            Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<User> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> azurirajKorisnika(1));
MENJAS pri pozivu: 1 -> id.
MENJAS u kodu: u.email = "novi@email.rs"; -> polje i vrednost.

=============================================
DEO B - SQLITE (korisnici u lokalnoj bazi)
=============================================

Poziv helper metoda: preko helper (npr. helper.dodaj(u)). Cist SQLite -> poziv u okidac. Spoj -> DEO C.

---------------------------------------------
B0 - SQLiteHelper - CEO FAJL
---------------------------------------------
GDE: novi fajl SQLiteHelper.

    package com.example.kolokvijum2;

    import android.content.ContentValues;
    import android.content.Context;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;
    import java.util.ArrayList;
    import java.util.List;

    public class SQLiteHelper extends SQLiteOpenHelper {

        public static final String TABLE = "KORISNICI";
        public static final String COL_ID = "_id";
        public static final String COL_NAME = "name";
        public static final String COL_EMAIL = "email";
        public static final String COL_COUNTRY = "country";

        private static final String DB_NAME = "kolokvijum.db";
        private static final int DB_VERSION = 1;

        private static final String DB_CREATE = "create table " + TABLE + "("
                + COL_ID + " integer primary key autoincrement, "
                + COL_NAME + " text, "
                + COL_EMAIL + " text, "
                + COL_COUNTRY + " text"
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

        // ---- metode B1-B... ----

    }

U MainActivity: private SQLiteHelper helper; i u onCreate helper = new SQLiteHelper(this);

---------------------------------------------
B1 - Ubaci korisnika (iz objekta)
---------------------------------------------
    public void dodaj(User u) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_NAME, u.name);
        v.put(COL_EMAIL, u.email);
        v.put(COL_COUNTRY, u.country);
        db.insert(TABLE, null, v);
        db.close();
    }

POZIV: najcesce u petlji posle Retrofit-a (DEO C):  helper.dodaj(lista.get(i));
MENJAS: v.put linije -> tvoje kolone i polja.

---------------------------------------------
B2 - Vrati sve korisnike (lista)
---------------------------------------------
    public List<User> vratiSve() {
        List<User> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        if (c.moveToFirst()) {
            do {
                User u = new User(
                        c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                        c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                        c.getString(c.getColumnIndexOrThrow(COL_COUNTRY)));
                u.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
                lista.add(u);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

POZIV:
    List<User> svi = helper.vratiSve();
    for (User u : svi) {
        Log.i("BAZA", u.name);
    }
MENJAS: kolone/polja u konstruktoru -> tvoje.

---------------------------------------------
B3 - Prebroj korisnike
---------------------------------------------
    public int prebroj() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        int broj = c.getCount();
        c.close();
        db.close();
        return broj;
    }

POZIV:
    int n = helper.prebroj();
    tvPrvi.setText("U bazi: " + n);

---------------------------------------------
B4 - Prvi korisnik u tabeli (ne id=1)
---------------------------------------------
    public User vratiPrvi() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        User u = null;
        if (c.moveToFirst()) {
            u = new User(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                    c.getString(c.getColumnIndexOrThrow(COL_COUNTRY)));
            u.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
        }
        c.close();
        db.close();
        return u;
    }

POZIV:
    User prvi = helper.vratiPrvi();
    if (prvi != null) {
        tvDrugi.setText(prvi.name);
    }

---------------------------------------------
B4b - N-ti korisnik iz baze (npr. TRECI)
---------------------------------------------
    public User vratiPoRedu(int index) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC");
        User u = null;
        if (c.moveToPosition(index)) {
            u = new User(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                    c.getString(c.getColumnIndexOrThrow(COL_COUNTRY)));
            u.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
        }
        c.close();
        db.close();
        return u;
    }

POZIV:
    User treci = helper.vratiPoRedu(2);
    if (treci != null) {
        tvDrugi.setText(treci.name);
    }
MENJAS pri pozivu: 2 -> koji po redu (0 prvi, 2 treci).

---------------------------------------------
B5 - Poslednji korisnik (najveci id)
---------------------------------------------
    public User vratiPoslednji() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " DESC", "1");
        User u = null;
        if (c.moveToFirst()) {
            u = new User(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                    c.getString(c.getColumnIndexOrThrow(COL_COUNTRY)));
            u.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
        }
        c.close();
        db.close();
        return u;
    }

POZIV:
    User zadnji = helper.vratiPoslednji();
    if (zadnji != null) tvDrugi.setText(zadnji.name);
MENJAS: razlika od B4 je samo "ASC" -> "DESC".

---------------------------------------------
B6 - Obrisi prvi / poslednji / sve
---------------------------------------------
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

    public void obrisiSve() {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        db.close();
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> helper.obrisiPrvi());
    (za koliko ostalo: int ostalo = helper.prebroj(); posle brisanja)

---------------------------------------------
B7 - Sacuvaj celu listu (sa brisanjem)
---------------------------------------------
    public void sacuvajListu(List<User> lista) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (User u : lista) {
            ContentValues v = new ContentValues();
            v.put(COL_NAME, u.name);
            v.put(COL_EMAIL, u.email);
            v.put(COL_COUNTRY, u.country);
            db.insert(TABLE, null, v);
        }
        db.close();
    }

POZIV: iz onResponse (DEO C):  helper.sacuvajListu(response.body());
MENJAS: v.put linije -> kolone/polja. Ako zadatak trazi "dodaj jos", izbaci db.delete.

---------------------------------------------
B8 - Sacuvaj samo iz odredjene drzave (filter + brisanje)
---------------------------------------------
    public void sacuvajAko(List<User> lista, String drzava) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (User u : lista) {
            if (u.country.equals(drzava)) {
                ContentValues v = new ContentValues();
                v.put(COL_NAME, u.name);
                v.put(COL_EMAIL, u.email);
                v.put(COL_COUNTRY, u.country);
                db.insert(TABLE, null, v);
            }
        }
        db.close();
    }

POZIV: iz onResponse (DEO C):  helper.sacuvajAko(response.body(), "USA");
MENJAS pri pozivu: "USA" -> vrednost.
MENJAS u kodu: if (u.country.equals(drzava)) -> polje i uslov (tekst -> .equals).

Napomena: za sortirano/SUM/nadji po nazivu vidi 06 SQLITE PROSIRENO, User umesto Kontinent.

=============================================
DEO C - SPOJ (Retrofit + SQLite) - NAJCESCE
=============================================

Pravilo (00 PRAVILA, Pravilo 2): baza se puni U onResponse.

---------------------------------------------
C1 - Dobavi sve i sacuvaj u bazu (+ broj)
---------------------------------------------
    private void dobaviPaSacuvajSve() {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaSacuvajSve());
MENJAS: sacuvajListu -> sacuvajAko za filter.

---------------------------------------------
C2 - CEO PRIMER (dugme + checkbox zajedno)
---------------------------------------------
Zadatak (primer): dugme dobavi+upisi sve i prikazi broj; checkbox cekiran -> prvi iz baze;
odcekiran -> obrisi prvi + Toast koliko ostalo.

    // U onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        dobaviPaSacuvajSve();
    });

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            User prvi = helper.vratiPrvi();
            if (prvi != null) {
                tvDrugi.setText(prvi.name);
            }
        } else {
            helper.obrisiPrvi();
            int ostalo = helper.prebroj();
            Toast.makeText(MainActivity.this, "Ostalo je " + ostalo + " korisnika",
                    Toast.LENGTH_SHORT).show();
        }
    });

MENJAS: polja koja prikazujes; id-jeve widgeta.

---------------------------------------------
C3 - Prvi put dobavi+upisi; svaki sledeci citaj iz baze
---------------------------------------------
    private boolean prviPut = true;   // polje IZNAD onCreate

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            if (prviPut) {
                dobaviPaSacuvajSve();
                prviPut = false;
            } else {
                User prvi = helper.vratiPrvi();
                if (prvi != null) {
                    tvPrvi.setText(prvi.name);
                }
            }
        }
    });

MENJAS: telo grana; prvi.name -> polje.

---------------------------------------------
C4 - Dobavi, sacuvaj SAMO iz drzave, prikazi broj
---------------------------------------------
    private void dobaviPaSacuvajDrzavu(String drzava) {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajAko(response.body(), drzava);
                    tvPrvi.setText("U bazi: " + helper.prebroj());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaSacuvajDrzavu("USA"));
MENJAS pri pozivu: "USA" -> drzava.

---------------------------------------------
C5 - Dobavi, sacuvaj, pa prikazi PRVOG iz baze
---------------------------------------------
    private void dobaviPaPrviIzBaze() {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    User prvi = helper.vratiPrvi();
                    if (prvi != null) {
                        tvPrvi.setText(prvi.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaPrviIzBaze());
MENJAS: prvi.name -> polje; vratiPrvi -> vratiPoslednji/vratiPoRedu.

---------------------------------------------
C6 - Dobavi, sacuvaj, pa ISPISI SVE iz baze u TextView
---------------------------------------------
    private void dobaviPaIspisiIzBaze() {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    StringBuilder sb = new StringBuilder();
                    for (User u : helper.vratiSve()) {
                        sb.append(u.name).append("\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaIspisiIzBaze());
MENJAS: u.name -> polje. Citas iz BAZE (vratiSve), ne sa neta.

---------------------------------------------
C7 - Dobavi+sacuvaj (dugme); obrisi poslednjeg + koliko ostalo (drugo dugme)
---------------------------------------------
    // u onCreate:
    dugme.setOnClickListener(v -> dobaviPaSacuvajSve());   // C1

    Button dugmeBrisi = findViewById(R.id.dugmeBrisi);
    dugmeBrisi.setOnClickListener(v -> {
        helper.obrisiPoslednji();
        int ostalo = helper.prebroj();
        Toast.makeText(MainActivity.this, "Ostalo: " + ostalo, Toast.LENGTH_SHORT).show();
    });

MENJAS: obrisiPoslednji -> obrisiPrvi po zadatku; id dugmeta.

---------------------------------------------
C8 - Dobavi JEDNOG (po id) i upisi ga u bazu
---------------------------------------------
    private void dobaviJednogPaUpisi(int id) {
        Call<User> call = ClientUtils.apiService.getUser(id);
        call.enqueue(new Callback<User>() {
            @Override
            public void onResponse(Call<User> call, Response<User> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.dodaj(response.body());
                    Toast.makeText(MainActivity.this, "Upisan", Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<User> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviJednogPaUpisi(1));
MENJAS pri pozivu: 1 -> id. Koristi helper.dodaj (bez brisanja) jer dodajes jednog.

---------------------------------------------
C9 - Brojac cekiranja: prvi put sacuvaj, svaki sledeci obrisi poslednjeg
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
                helper.obrisiPoslednji();
                int ostalo = helper.prebroj();
                Toast.makeText(MainActivity.this, "Ostalo: " + ostalo, Toast.LENGTH_SHORT).show();
            }
        }
    });

MENJAS: obrisiPoslednji -> obrisiPrvi; tekst Toast-a.

---------------------------------------------
C10 - Dobavi+sacuvaj, pa TRECI iz baze (vratiPoRedu)
---------------------------------------------
    private void dobaviPaTreciIzBaze() {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    User treci = helper.vratiPoRedu(2);
                    if (treci != null) {
                        tvPrvi.setText(treci.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<User>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaTreciIzBaze());
MENJAS pri pozivu: vratiPoRedu(2) -> koji po redu; treci.name -> polje.

=============================================
KAKO SAM NAPRAVIS SCENARIO KOJI NIJE OVDE
=============================================

    1. Odakle podatak? net -> DEO A;  baza -> DEO B;  oboje -> DEO C.
    2. Svi ili jedan? svi -> A1/B2;  jedan -> A2 (id) ili A3/A4 (pozicija).
    3. Sta radis? prikaz polja (A2/A3), N-ti (A4), filter (A5), pretraga (A6),
       broj (A1/B3), ispis (A7/B2), upis (C1), citaj iz baze (B4/B4b).
    4. Kada? okidac (ENTITET_POSTS, OKIDACI).
    5. Prvi put drugacije? -> C3.

Za detalj: 00 PRAVILA, 01 RETROFIT PROSIRENO (R1-R32), 06 SQLITE PROSIRENO (S1-S32).

=============================================
CESTE GRESKE (korisnici) - vidi i 00 PRAVILA
=============================================

1. Toast u callback-u sa this -> koristi MainActivity.this.
2. Poredis tekst (country, name) sa == -> koristi .equals ili .contains.
3. column 'X' does not exist -> uskladi DB_CREATE = upis = citanje.
4. broj se gomila -> fali db.delete na pocetku sacuvaj metode.
5. metoda vraca korisnika a nista se ne desi -> uhvati: User x = helper.vratiPrvi();
6. onFailure malformed JSON -> ClientUtils mora lenient (create(gson)).
