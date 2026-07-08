=============================================
ENTITET: COMMENTS (Retrofit + SQLite + spoj)
=============================================

Za zadatke sa KOMENTARIMA sa mocka dummy-json.mock.beeceptor.com.
Delovi: A) Retrofit (dobavi sa neta)  B) SQLite (baza)  C) spoj (najcesce na kolokvijumu).

Opsta pravila (gde ide poziv, spoj, poklapanje kolona, konstruktori, Logcat) su u 00 PRAVILA I SPOJ.
Nacini poziva (dugme/checkbox/switch/EditText) detaljno su u ENTITET_POSTS, sekcija OKIDACI.
Ovaj fajl je konkretan za komentare.

Konvencija: kod je uvucen blok (lepi se). GDE, POZIV, MENJAS su uputstva (ne lepe se).

=============================================
CHECKLISTA ZA GET (uradi ovim redom)
=============================================

   [ ] 1. build.gradle (dependencies): gson + retrofit + converter-gson, pa Sync
   [ ] 2. AndroidManifest: INTERNET dozvola (iznad <application>)
   [ ] 3. Comment.java (model) - polja = JSON kljucevi
   [ ] 4. ApiService (interfejs) - @GET("comments")
   [ ] 5. ClientUtils - link (baseUrl) + apiService
   [ ] 6. MainActivity - metoda sa call.enqueue
   [ ] 7. pozovi metodu iz okidaca (onCreate / dugme / checkbox)

Pada u onFailure -> fali Sync (1) ili INTERNET (2) ili je pogresan link (5).
Polje null/0 -> ime polja se ne poklapa sa JSON kljucem (3).

=============================================
PRAVI JSON JEDNOG KOMENTARA
=============================================

    {
      "postId": 3,
      "id": 1,
      "name": "John Smith",
      "email": "john.smith@example.com",
      "body": "Great blog post! I learned a lot from it."
    }

Sva polja su prosta (postId, id su brojevi; name, email, body su tekst). Nema donje crte,
pa ovde @SerializedName NIJE potreban.

=============================================
FIKSNI DEO (kopiraj redom, celi fajlovi)
=============================================

---------------------------------------------
1. build.gradle (Module: app)
---------------------------------------------
GDE: u blok dependencies { ... } dodaj:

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
3. Comment.java (model) - CEO FAJL
---------------------------------------------
GDE: novi fajl. New > Java Class > ime: Comment. Sva polja + oba konstruktora.

    package com.example.kolokvijum2;

    public class Comment {
        public int postId;
        public int id;
        public String name;
        public String email;
        public String body;

        // prazan konstruktor - OBAVEZAN za Gson (Retrofit)
        public Comment() {
        }

        // konstruktor sa poljima - za brzo pravljenje iz baze
        public Comment(String name, String email, String body) {
            this.name = name;
            this.email = email;
            this.body = body;
        }
    }

Napomena: ovde nema @SerializedName jer nijedan kljuc nema donju crtu.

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

        @GET("comments")
        Call<ArrayList<Comment>> getComments();

        @GET("comments/{id}")
        Call<Comment> getComment(@Path("id") int id);

        @POST("comments")
        Call<Comment> addComment(@Body Comment comment);

        @PUT("comments/{id}")
        Call<Comment> updateComment(@Path("id") int id, @Body Comment comment);
    }

---------------------------------------------
5. ClientUtils.java - CEO FAJL (OVDE JE LINK)
---------------------------------------------
GDE: novi fajl. New > Java Class > ime: ClientUtils.

    package com.example.kolokvijum2;

    import com.google.gson.Gson;
    import com.google.gson.GsonBuilder;
    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {

        public static final String SERVICE_API_PATH =
                "https://dummy-json.mock.beeceptor.com/";

        // lenient Gson (prihvata i "los" JSON npr. countries). Kljucno: create(gson), ne create().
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
GDE: res/layout/activity_main.xml. Dodaj/izbaci widgete po zadatku.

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
GDE: MainActivity.java. Zameni ceo sadrzaj. Metode lepis IZMEDJU zatvorene } od onCreate
i poslednje } klase.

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

            // OVDE lepis okidace (dugme/checkbox...) i pozive.

        }   // <<< KRAJ onCreate

        // <<< ISPOD ovoga idu metode (DEO A / B / C)

    }

Napomena: ako u zadatku NE koristis bazu, izbaci liniju sa helper i import SQLiteHelper-a.

=============================================
DEO A - RETROFIT (komentari sa neta)
=============================================

Sve metode idu ISPOD onCreate. POZIV ide u okidac (vidi ENTITET_POSTS, sekcija OKIDACI).

---------------------------------------------
A1 - Dobavi SVE komentare + prebroj
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void sviKomentari() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Comment> lista = response.body();
                    Toast.makeText(MainActivity.this, "Komentara: " + lista.size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  sviKomentari();
    na dugme:        dugme.setOnClickListener(v -> sviKomentari());
MENJAS: nista bitno.

---------------------------------------------
A2 - Dobavi JEDAN komentar po id
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void jedanKomentar(int id) {
        Call<Comment> call = ClientUtils.apiService.getComment(id);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText(response.body().name);
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  jedanKomentar(2);
    na dugme:        dugme.setOnClickListener(v -> jedanKomentar(2));
MENJAS pri pozivu: broj 2 -> id (comments/2).
MENJAS u kodu: response.body().name -> polje (name, email, body).

---------------------------------------------
A3 - PRVI komentar (name prvog u listi)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void prviKomentar() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Comment> lista = response.body();
                    if (!lista.isEmpty()) {
                        tvPrvi.setText(lista.get(0).name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  prviKomentar();
    na dugme:        dugme.setOnClickListener(v -> prviKomentar());
MENJAS: "prvi" = get(0). name -> polje. Za drugi/treci: get(1)/get(2).
Napomena: "prvi" NIJE getComment(1). Ako pise "prvi u listi", uzmi get(0).

---------------------------------------------
A4 - DRUGI / TRECI / POSLEDNJI komentar u listi
---------------------------------------------
Isto kao A3, menjas samo koji element:

    // drugi:
    if (lista.size() >= 2) {
        tvPrvi.setText(lista.get(1).body);
    }

    // treci:
    if (lista.size() >= 3) {
        tvPrvi.setText(lista.get(2).email);
    }

    // poslednji:
    if (!lista.isEmpty()) {
        tvPrvi.setText(lista.get(lista.size() - 1).name);
    }

PODSETNIK: prvi get(0), drugi get(1), treci get(2), poslednji get(size()-1), N-ti get(N-1).
    Uvek proveri size() pre get-a.
MENJAS: broj u get(...) -> koji po redu; polje (name/email/body).

Napomena: "drugi komentar" (get(1)) je cesto na kolokvijumu (npr. vezbe 7: prvi post + DRUGI komentar).

---------------------------------------------
A5 - Komentar po unetom broju (EditText -> po id)
---------------------------------------------
GDE: metoda ISPOD onCreate. TextWatcher (okidac 5) UNUTAR onCreate.

    private void komentarPoBroju(int broj) {
        Call<Comment> call = ClientUtils.apiService.getComment(broj);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText(response.body().body);
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV: automatski iz TextWatcher-a. Unutra: komentarPoBroju(broj);
MENJAS: response.body().body -> polje.
Napomena: ovo je bas Popravni 3 zadatak (unese broj -> telo komentara tog broja).

---------------------------------------------
A6 - Azuriraj komentar (PUT): dobavi, izmeni email, Toast
---------------------------------------------
GDE: metoda ISPOD onCreate. Ovo je bas popravni zadatak (azuriraj sedmi, email = a@a.a).

    private void azurirajKomentar(int id) {
        Call<Comment> getCall = ClientUtils.apiService.getComment(id);
        getCall.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Comment c = response.body();
                    c.email = "a@a.a";
                    Call<Comment> putCall = ClientUtils.apiService.updateComment(id, c);
                    putCall.enqueue(new Callback<Comment>() {
                        @Override
                        public void onResponse(Call<Comment> call, Response<Comment> response) {
                            if (response.isSuccessful() && response.body() != null) {
                                Toast.makeText(MainActivity.this, "Novi email: " + response.body().email,
                                        Toast.LENGTH_LONG).show();
                            }
                        }
                        @Override
                        public void onFailure(Call<Comment> call, Throwable t) {
                            Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  azurirajKomentar(7);
    na dugme:        dugme.setOnClickListener(v -> azurirajKomentar(7));
MENJAS pri pozivu: 7 -> id.
MENJAS u kodu: c.email = "a@a.a"; -> polje i vrednost koje zadatak trazi.

---------------------------------------------
A7 - Dodaj komentar (POST)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dodajKomentar() {
        Comment c = new Comment();
        c.name = "Pera";
        c.email = "pera@pera.rs";
        c.body = "Tekst komentara";
        Call<Comment> call = ClientUtils.apiService.addComment(c);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.code() == 200 || response.code() == 201) {
                    Toast.makeText(MainActivity.this, "Dodat id: " + response.body().id,
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "POST greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dodajKomentar());
MENJAS: polja c.name/c.email/c.body -> po zadatku.

---------------------------------------------
A8 - Komentari za odredjeni post (filter po postId)
---------------------------------------------
GDE: metoda ISPOD onCreate. Prikaze komentare cije je postId jednako trazenom.

    private void zaPost(int trazeniPostId) {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    int brojac = 0;
                    for (Comment c : response.body()) {
                        if (c.postId == trazeniPostId) {
                            sb.append(c.name).append("\n");
                            brojac++;
                        }
                    }
                    tvPrvi.setText("Ima " + brojac + ":\n" + sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> zaPost(3));
MENJAS pri pozivu: 3 -> koji postId.
MENJAS u kodu: c.postId == trazeniPostId -> polje i uslov (za brojeve == radi; za tekst .equals).

---------------------------------------------
A9 - Pretraga po tekstu (email/name sadrzi uneto)
---------------------------------------------
GDE: metoda ISPOD onCreate. Okida se iz EditText-a (tekst, okidac 6 u OKIDACI).

    private void trazi(String tekst) {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    for (Comment c : response.body()) {
                        if (c.name.contains(tekst)) {
                            tvPrvi.setText(c.email);
                            break;
                        }
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV: iz EditText-a (okidac 6):  trazi(s.toString());
MENJAS: c.name -> polje za pretragu; c.email -> sta prikazujes.
Napomena: za tekst koristi .contains ili .equals (NE ==).

---------------------------------------------
A10 - Ispisi sve (name) kao tekst
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void sviNazivi() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    for (Comment c : response.body()) {
                        sb.append(c.name).append("\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> sviNazivi());
MENJAS: c.name -> polje.

=============================================
DEO B - SQLITE (komentari u lokalnoj bazi)
=============================================

Poziv helper metoda: preko helper (npr. helper.dodaj(c)). Cist SQLite -> poziv u okidac. Spoj -> DEO C.

---------------------------------------------
B0 - SQLiteHelper - CEO FAJL (sa svim kolonama)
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

        public static final String TABLE = "COMMENTS";
        public static final String COL_ID = "_id";
        public static final String COL_NAME = "name";
        public static final String COL_EMAIL = "email";
        public static final String COL_BODY = "body";
        public static final String COL_POST_ID = "post_id";

        private static final String DB_NAME = "kolokvijum.db";
        private static final int DB_VERSION = 1;

        private static final String DB_CREATE = "create table " + TABLE + "("
                + COL_ID + " integer primary key autoincrement, "
                + COL_NAME + " text, "
                + COL_EMAIL + " text, "
                + COL_BODY + " text, "
                + COL_POST_ID + " integer"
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

        // ---- metode B1-B... idu ovde ----

    }

Pazi (00 PRAVILA, Pravilo 6): zarez izmedju kolona, razmak pre tipa (" text").
    Sta upisujes i citas mora biti u DB_CREATE. Promenio tabelu? Deinstaliraj app pa pokreni.

U MainActivity: private SQLiteHelper helper; i u onCreate helper = new SQLiteHelper(this);

---------------------------------------------
B1 - Ubaci komentar (iz objekta)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public void dodaj(Comment c) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_NAME, c.name);
        v.put(COL_EMAIL, c.email);
        v.put(COL_BODY, c.body);
        v.put(COL_POST_ID, c.postId);
        db.insert(TABLE, null, v);
        db.close();
    }

POZIV: najcesce u petlji posle Retrofit-a (DEO C):  helper.dodaj(lista.get(i));
MENJAS: v.put linije -> tvoje kolone i polja.

---------------------------------------------
B2 - Vrati sve komentare (lista)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public List<Comment> vratiSve() {
        List<Comment> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        if (c.moveToFirst()) {
            do {
                Comment kom = new Comment(
                        c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                        c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                        c.getString(c.getColumnIndexOrThrow(COL_BODY)));
                kom.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
                kom.postId = c.getInt(c.getColumnIndexOrThrow(COL_POST_ID));
                lista.add(kom);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

POZIV:
    List<Comment> svi = helper.vratiSve();
    for (Comment kom : svi) {
        Log.i("BAZA", kom.name);
    }
MENJAS: kolone/polja u konstruktoru -> tvoje. Koristimo konstruktor Comment(name, email, body).
Napomena: getColumnIndexOrThrow (ne getColumnIndex) da nema upozorenja.

---------------------------------------------
B3 - Prebroj komentare
---------------------------------------------
GDE: metoda u SQLiteHelper.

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
MENJAS: nista.

---------------------------------------------
B4 - Prvi komentar u tabeli (ne id=1)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public Comment vratiPrvi() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        Comment kom = null;
        if (c.moveToFirst()) {
            kom = new Comment(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                    c.getString(c.getColumnIndexOrThrow(COL_BODY)));
            kom.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
        }
        c.close();
        db.close();
        return kom;
    }

POZIV:
    Comment prvi = helper.vratiPrvi();
    if (prvi != null) {
        tvDrugi.setText(prvi.name);
    }
MENJAS: polja koja prikazujes.

---------------------------------------------
B4b - N-ti komentar iz baze (npr. TRECI)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public Comment vratiPoRedu(int index) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC");
        Comment kom = null;
        if (c.moveToPosition(index)) {
            kom = new Comment(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                    c.getString(c.getColumnIndexOrThrow(COL_BODY)));
            kom.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
        }
        c.close();
        db.close();
        return kom;
    }

POZIV:
    Comment treci = helper.vratiPoRedu(2);
    if (treci != null) {
        tvDrugi.setText(treci.name);
    }
MENJAS pri pozivu: 2 -> koji po redu (0 prvi, 2 treci).
Napomena: baza mora imati bar toliko redova; zato zastita if (treci != null).

---------------------------------------------
B5 - Poslednji komentar (najveci id)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public Comment vratiPoslednji() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " DESC", "1");
        Comment kom = null;
        if (c.moveToFirst()) {
            kom = new Comment(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_EMAIL)),
                    c.getString(c.getColumnIndexOrThrow(COL_BODY)));
            kom.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
        }
        c.close();
        db.close();
        return kom;
    }

POZIV:
    Comment zadnji = helper.vratiPoslednji();
    if (zadnji != null) tvDrugi.setText(zadnji.name);
MENJAS: razlika od B4 je samo "ASC" -> "DESC".

---------------------------------------------
B6 - Obrisi prvi / poslednji / sve
---------------------------------------------
GDE: metode u SQLiteHelper.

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
MENJAS: obrisiPrvi/obrisiPoslednji razlika je ASC/DESC.

---------------------------------------------
B7 - Sacuvaj celu listu (sa brisanjem)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public void sacuvajListu(List<Comment> lista) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Comment c : lista) {
            ContentValues v = new ContentValues();
            v.put(COL_NAME, c.name);
            v.put(COL_EMAIL, c.email);
            v.put(COL_BODY, c.body);
            v.put(COL_POST_ID, c.postId);
            db.insert(TABLE, null, v);
        }
        db.close();
    }

POZIV: iz onResponse (DEO C):  helper.sacuvajListu(response.body());
MENJAS: v.put linije -> kolone/polja. Ako zadatak trazi "dodaj jos", izbaci db.delete.

---------------------------------------------
B8 - Sacuvaj samo za odredjeni post (filter + brisanje)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public void sacuvajAko(List<Comment> lista, int postId) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Comment c : lista) {
            if (c.postId == postId) {
                ContentValues v = new ContentValues();
                v.put(COL_NAME, c.name);
                v.put(COL_EMAIL, c.email);
                v.put(COL_BODY, c.body);
                v.put(COL_POST_ID, c.postId);
                db.insert(TABLE, null, v);
            }
        }
        db.close();
    }

POZIV: iz onResponse (DEO C):  helper.sacuvajAko(response.body(), 3);
MENJAS pri pozivu: 3 -> koji postId.
MENJAS u kodu: if (c.postId == postId) -> polje i uslov.

Napomena: za jos operacija (sortirano, SUM, nadji po nazivu) vidi 06 SQLITE PROSIRENO,
zameni model -> Comment i kolone -> ove gore.

=============================================
DEO C - SPOJ (Retrofit + SQLite) - NAJCESCE
=============================================

Pravilo (00 PRAVILA, Pravilo 2): baza se puni U onResponse. Na dugme zoves metodu koja
dobavlja pa cuva. Sve sto zavisi od baze ide TAKODJE u onResponse.

---------------------------------------------
C1 - Dobavi sve i upisi u bazu (+ prikazi broj)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dobaviPaSacuvajSve() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dobaviPaSacuvajSve());
MENJAS: sacuvajListu -> sacuvajAko za filter.

---------------------------------------------
C2 - Dobavi, upisi SAMO za jedan post, prikazi broj
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dobaviPaSacuvaj(int postId) {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajAko(response.body(), postId);
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dobaviPaSacuvaj(3));
MENJAS pri pozivu: 3 -> postId.

---------------------------------------------
C3 - Dobavi prvih 10, upisi, prikazi name prvog IZ BAZE
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void prvih10PaPrvi() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Comment> lista = response.body();
                    helper.obrisiSve();
                    int granica = Math.min(10, lista.size());
                    for (int i = 0; i < granica; i++) {
                        helper.dodaj(lista.get(i));
                    }
                    Comment prvi = helper.vratiPrvi();
                    if (prvi != null) {
                        tvPrvi.setText(prvi.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na switch:  if (isChecked) prvih10PaPrvi();
    na dugme:   dugme.setOnClickListener(v -> prvih10PaPrvi());
MENJAS: 10 -> koliko; prvi.name -> polje.

---------------------------------------------
C4 - CEO PRIMER (dugme + checkbox zajedno)
---------------------------------------------
Zadatak (primer): dugme dobavi+upisi sve i prikazi broj; checkbox cekiran -> prvi iz baze;
odcekiran -> obrisi prvi + Toast koliko ostalo.

GDE: metoda dobaviPaSacuvajSve ISPOD onCreate. Dva okidaca UNUTAR onCreate.

    // U onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        dobaviPaSacuvajSve();
    });

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            Comment prvi = helper.vratiPrvi();
            if (prvi != null) {
                tvDrugi.setText(prvi.name);
            }
        } else {
            helper.obrisiPrvi();
            int ostalo = helper.prebroj();
            Toast.makeText(MainActivity.this, "Ostalo je " + ostalo + " komentara",
                    Toast.LENGTH_SHORT).show();
        }
    });

Objasnjenje redosleda:
    - dugme: SPOJ (dobavi -> upisi -> broj), sve u onResponse (C1).
    - checkbox cekiran: CIST SQLite -> vratiPrvi direktno u listener.
    - checkbox odcekiran: CIST SQLite -> obrisiPrvi, pa ostalo racunas TU (sveza vrednost).
MENJAS: polja koja prikazujes; id-jeve widgeta.

---------------------------------------------
C5 - Prvi put dobavi+upisi; svaki sledeci citaj iz baze
---------------------------------------------
GDE: polje private boolean prviPut = true; IZNAD onCreate. sw blok UNUTAR onCreate.

    private boolean prviPut = true;

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            if (prviPut) {
                dobaviPaSacuvajSve();
                prviPut = false;
            } else {
                Comment prvi = helper.vratiPrvi();
                if (prvi != null) {
                    tvPrvi.setText(prvi.name);
                }
            }
        }
    });

MENJAS: telo grana; prvi.name -> polje.

---------------------------------------------
C6 - Dobavi+sacuvaj, pa prikazi POSLEDNJI iz baze
---------------------------------------------
    private void dobaviPaPoslednjiIzBaze() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    Comment zadnji = helper.vratiPoslednji();
                    if (zadnji != null) {
                        tvPrvi.setText(zadnji.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaPoslednjiIzBaze());
MENJAS: zadnji.name -> polje.

---------------------------------------------
C7 - Dobavi+sacuvaj, pa TRECI iz baze (vratiPoRedu)
---------------------------------------------
    private void dobaviPaTreciIzBaze() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    Comment treci = helper.vratiPoRedu(2);
                    if (treci != null) {
                        tvPrvi.setText(treci.body);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaTreciIzBaze());
MENJAS pri pozivu: vratiPoRedu(2) -> koji po redu; treci.body -> polje.

---------------------------------------------
C8 - Dobavi+sacuvaj, pa ISPISI SVE iz baze u TextView
---------------------------------------------
    private void dobaviPaIspisiIzBaze() {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getComments();
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    StringBuilder sb = new StringBuilder();
                    for (Comment k : helper.vratiSve()) {
                        sb.append(k.name).append("\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviPaIspisiIzBaze());
MENJAS: k.name -> polje. Citas iz BAZE (vratiSve).

---------------------------------------------
C9 - Dugme dobavi+sacuvaj; checkbox obrisi poslednji + koliko ostalo
---------------------------------------------
    // u onCreate:
    dugme.setOnClickListener(v -> dobaviPaSacuvajSve());   // C1

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            helper.obrisiPoslednji();
            int ostalo = helper.prebroj();
            Toast.makeText(MainActivity.this, "Ostalo: " + ostalo, Toast.LENGTH_SHORT).show();
        }
    });

MENJAS: obrisiPoslednji -> obrisiPrvi po zadatku.

---------------------------------------------
C10 - Brojac: svaki naredni put cekiranja obrisi prvi + Toast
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
                helper.obrisiPrvi();
                int ostalo = helper.prebroj();
                Toast.makeText(MainActivity.this, "Ostalo: " + ostalo, Toast.LENGTH_SHORT).show();
            }
        }
    });

MENJAS: obrisiPrvi -> obrisiPoslednji; tekst.

---------------------------------------------
C11 - Dobavi JEDAN (po id) i upisi ga u bazu
---------------------------------------------
    private void dobaviJedanPaUpisi(int id) {
        Call<Comment> call = ClientUtils.apiService.getComment(id);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.dodaj(response.body());
                    Toast.makeText(MainActivity.this, "Upisan", Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> dobaviJedanPaUpisi(2));
MENJAS pri pozivu: 2 -> id. Koristi helper.dodaj (bez brisanja) jer dodajes jedan.

---------------------------------------------
C12 - Switch DRUGI put on -> drugi komentar iz baze
---------------------------------------------
    private int brojOn = 0;   // polje IZNAD onCreate

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojOn++;
            if (brojOn == 1) {
                dobaviPaSacuvajSve();
            } else if (brojOn == 2) {
                Comment drugi = helper.vratiPoRedu(1);
                if (drugi != null) {
                    tvPrvi.setText(drugi.body);
                }
            }
        }
    });

Objasnjenje: prvi on puni bazu; drugi on prikazuje drugi komentar (vratiPoRedu(1)) iz baze.
MENJAS: == 2 -> koji put; vratiPoRedu(1) -> koji po redu; drugi.body -> polje.

=============================================
KAKO SAM NAPRAVIS SCENARIO KOJI NIJE OVDE
=============================================

    1. Odakle podatak? net -> DEO A;  baza -> DEO B;  oboje -> DEO C.
    2. Svi ili jedan? svi -> A1/B2;  jedan -> A2 (id) ili A3/A4 (pozicija).
    3. Sta radis? prikaz polja (A2/A3), N-ti (A4), filter (A8), pretraga (A9),
       broj (A1/B3), ispis (A10/B2), upis (C1/C2), citaj iz baze (B4/B4b).
    4. Kada? okidac (ENTITET_POSTS, sekcija OKIDACI).
    5. Prvi put drugacije? -> C5.

Za detalj: 00 PRAVILA, 01 RETROFIT PROSIRENO (R1-R32), 06 SQLITE PROSIRENO (S1-S32).

=============================================
CESTE GRESKE (komentari) - vidi i 00 PRAVILA
=============================================

1. Toast u callback-u sa this -> koristi MainActivity.this (u onResponse this ne radi).
2. Poredis tekst sa == -> za String koristi .equals ili .contains.
3. column 'X' does not exist -> uskladi DB_CREATE = upis = citanje.
4. broj se gomila -> fali db.delete na pocetku sacuvaj metode.
5. metoda vraca komentar a nista se ne desi -> uhvati u promenljivu (Comment x = helper.vratiPrvi();).
6. app puca -> Logcat, nadji Caused by (00 PRAVILA, Pravilo 8).
