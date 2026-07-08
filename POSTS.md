=============================================
ENTITET: POSTS (Retrofit + SQLite + spoj)
=============================================

Za zadatke sa POSTOVIMA sa mocka dummy-json.mock.beeceptor.com.
Delovi: A) Retrofit (dobavi sa neta)  B) SQLite (baza)  C) spoj (najcesce na kolokvijumu).

VAZNO: opsta pravila (gde ide poziv, spoj, poklapanje kolona, Logcat) su u fajlu
00 PRAVILA I SPOJ. Ovaj fajl je konkretan za postove. Ako nesto puca, prvo pogledaj pravila.

Konvencija u ovom fajlu:
   - Kod je uvek uvucen kao blok (cetiri razmaka). To je jedino sto se lepi u editor.
   - GDE, POZIV, MENJAS su UPUTSTVA tebi, NE lepe se u kod.
   - Importi se pisu odvojeno kao spisak; idu na vrh fajla, iznad public class.

=============================================
CHECKLISTA ZA GET (uradi ovim redom)
=============================================

   [ ] 1. build.gradle (dependencies): gson + retrofit + converter-gson, pa Sync
   [ ] 2. AndroidManifest: INTERNET dozvola (iznad <application>)
   [ ] 3. Post.java (model) - polja = JSON kljucevi
   [ ] 4. ApiService (interfejs) - @GET("posts")
   [ ] 5. ClientUtils - link (baseUrl) + apiService
   [ ] 6. MainActivity - metoda sa call.enqueue
   [ ] 7. pozovi metodu iz okidaca (onCreate / dugme / checkbox)

Pada u onFailure -> fali Sync (1) ili INTERNET (2) ili je pogresan link (5).
Polje null/0 -> ime polja se ne poklapa sa JSON kljucem (3); za donju crtu treba @SerializedName.

=============================================
PRAVI JSON JEDNOG POSTA
=============================================

    {
      "userId": 1,
      "id": 1,
      "title": "Introduction to Artificial Intelligence",
      "body": "Learn the basics of ...",
      "link": "https://example.com/article1",
      "comment_count": 8
    }

=============================================
FIKSNI DEO (kopiraj redom, celi fajlovi)
=============================================

---------------------------------------------
1. build.gradle (Module: app)
---------------------------------------------
GDE: fajl build.gradle koji ima blok dependencies { ... }. Unutar tog bloka dodaj:

    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'

Pa klikni Sync Now.

---------------------------------------------
2. AndroidManifest.xml
---------------------------------------------
GDE: izmedju <manifest ...> i <application ...> (dakle iznad <application>):

    <uses-permission android:name="android.permission.INTERNET" />

---------------------------------------------
3. Post.java (model) - CEO FAJL
---------------------------------------------
GDE: novi fajl. Desni klik na paket > New > Java Class > ime: Post.
Ubacena su SVA polja iz JSON-a (visak ne smeta, ali ti nikad ne fali).

    package com.example.kolokvijum2;

    import com.google.gson.annotations.SerializedName;

    public class Post {
        public int userId;
        public int id;
        public String title;
        public String body;
        public String link;

        @SerializedName("comment_count")
        public int commentCount;

        // prazan konstruktor - OBAVEZAN za Gson (Retrofit)
        public Post() {
        }

        // konstruktor sa poljima - za brzo pravljenje iz baze
        public Post(String title, int commentCount) {
            this.title = title;
            this.commentCount = commentCount;
        }
    }

Napomena o konstruktorima (vidi 00 PRAVILA, Pravilo 5):
    Prazan Post() mora da postoji zbog Gson-a (Retrofit njime pravi objekat iz JSON-a).
    Post(title, commentCount) sluzi da iz baze napravis objekat u jednoj liniji.
    Ako ti treba jos polja u konstruktoru (npr. i body), samo prosiri konstruktor.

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

        @GET("posts")
        Call<ArrayList<Post>> getPosts();

        @GET("posts/{id}")
        Call<Post> getPost(@Path("id") int id);

        @POST("posts")
        Call<Post> addPost(@Body Post post);

        @PUT("posts/{id}")
        Call<Post> updatePost(@Path("id") int id, @Body Post post);
    }

---------------------------------------------
5. ClientUtils.java - CEO FAJL (OVDE JE LINK)
---------------------------------------------
GDE: novi fajl. New > Java Class > ime: ClientUtils.
VAZNO: koristi lenient Gson (create(gson), ne create()). Neki endpointi (npr. countries)
vracaju "los" JSON pa bez ovoga puca sa greskom "malformed JSON / setLenient".

    package com.example.kolokvijum2;

    import com.google.gson.Gson;
    import com.google.gson.GsonBuilder;
    import retrofit2.Retrofit;
    import retrofit2.converter.gson.GsonConverterFactory;

    public class ClientUtils {

        public static final String SERVICE_API_PATH =
                "https://dummy-json.mock.beeceptor.com/";

        // Gson koji prihvata i "lose" formatiran JSON (jednostruki navodnici, kljucevi bez navodnika)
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

Napomena: kljucno je create(gson) (sa gson u zagradi). Ako ostane create() prazno, lenient se
ignorise i countries puca. Ako Logcat kaze "Use JsonReader.setLenient(true)", ovo je resenje.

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
OKIDACI - kako se poziva metoda (detaljno)
=============================================

Metoda (npr. sviPostovi) samo DEFINISE sta se radi. Da bi se izvrsila, mora da je POZOVES.
Poziv uvek ide u neki OKIDAC (dogadjaj: pokretanje, klik, cekiranje...).

Pravilo mesta (vazi za sve dole):
   - Sama metoda (private void ...) ide ISPOD onCreate (posle njegove zatvorene }).
   - Okidac (findViewById + listener) se PRAVI UNUTAR onCreate.
   - POZIV metode ide u TELO okidaca (izmedju { i } listenera).

U primerima ispod, pozovilMetodu(); je mesto gde ti stavis svoj poziv (npr. sviPostovi();
ili jedanPost(3);). Sve sto je u bloku KOD lepi se u editor; ostalo je uputstvo.

---------------------------------------------
1) PRI POKRETANJU APLIKACIJE
---------------------------------------------
KADA: zadatak kaze "prilikom pokretanja", "cim se app otvori".
GDE: poziv ide UNUTAR onCreate, na kraju (posle setContentView i findViewById).
    Nema widgeta ni listenera, samo pozoves metodu.

KOD (lepi unutar onCreate):

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvPrvi = findViewById(R.id.tvPrvi);   // widgeti koje koristis

        pozovilMetodu();                      // <-- OVDE tvoj poziv, npr. prviPost();
    }

STA MENJAS:
    pozovilMetodu();  ->  poziv iz scenarija (prviPost();  ili  jedanPost(3);  itd.)

---------------------------------------------
2) KLIK NA DUGME
---------------------------------------------
KADA: zadatak kaze "klikom na dugme", "na dugme uraditi".
PRIPREMA: u activity_main.xml dodaj Button sa id (npr. android:id="@+id/dugme").
GDE: ceo KOD blok ide UNUTAR onCreate (posle findViewById ostalih widgeta).
IMPORT (na vrh fajla): import android.widget.Button;

KOD (lepi unutar onCreate):

    Button dugme = findViewById(R.id.dugme);          // nadji dugme po id
    dugme.setOnClickListener(v -> {                   // "kad se klikne, uradi ovo"
        pozovilMetodu();                              // <-- OVDE poziv, npr. sviPostovi();
    });

STA MENJAS:
    R.id.dugme        ->  id tvog dugmeta iz xml-a
    pozovilMetodu();  ->  poziv iz scenarija

---------------------------------------------
3) CHECKBOX (cekiran / odcekiran)
---------------------------------------------
KADA: zadatak kaze "kada je checkbox cekiran / odcekiran".
PRIPREMA: u xml dodaj CheckBox sa id (npr. android:id="@+id/cb").
GDE: ceo KOD blok ide UNUTAR onCreate.
IMPORT (na vrh): import android.widget.CheckBox;

KOD (lepi unutar onCreate):

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            pozovilMetodu();        // <-- poziv KAD JE CEKIRAN
        } else {
            // pozovilMetodu2();    // <-- poziv KAD JE ODCEKIRAN (ako zadatak trazi)
        }
    });

STA MENJAS:
    R.id.cb                       ->  id tvog checkboxa
    poziv u grani if (isChecked)  ->  sta se radi kad se CEKIRA
    poziv u else grani            ->  sta se radi kad se ODCEKIRA (ako ne treba, ostavi prazno)

---------------------------------------------
4) SWITCH (on / off)
---------------------------------------------
KADA: zadatak kaze "kada se switch prebaci na on / off".
PRIPREMA: u xml dodaj Switch sa id (npr. android:id="@+id/sw").
GDE: ceo KOD blok ide UNUTAR onCreate. Isti listener kao checkbox.
IMPORT (na vrh): import android.widget.Switch;

KOD (lepi unutar onCreate):

    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            pozovilMetodu();        // <-- switch je na ON
        } else {
            // pozovilMetodu2();    // <-- switch je na OFF (ako zadatak trazi)
        }
    });

STA MENJAS:
    R.id.sw                       ->  id tvog switcha
    grana if (isChecked)          ->  akcija za ON
    else grana                    ->  akcija za OFF

---------------------------------------------
5) UNOS BROJA U EDITTEXT
---------------------------------------------
KADA: zadatak kaze "kada se unese broj", "po unetom broju".
PRIPREMA: u xml dodaj EditText sa id (npr. etBroj) i android:inputType="number".
GDE: ceo KOD blok ide UNUTAR onCreate (posle findViewById za etBroj).
    Ovde je poziv AUTOMATSKI: metoda se zove sama cim korisnik kuca. Ne pozivas je nigde drugde.
IMPORTI (na vrh): import android.text.Editable;  i  import android.text.TextWatcher;

KOD (lepi unutar onCreate):

    etBroj.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            String t = s.toString();                 // tekst koji je korisnik ukucao
            if (!t.isEmpty()) {                       // ako polje nije prazno
                try {
                    int broj = Integer.parseInt(t);   // pretvori tekst u broj
                    pozovilMetodu(broj);              // <-- poziv metode koja PRIMA broj
                } catch (NumberFormatException e) { } // ako nije broj, ignorisi
            }
        }
        @Override public void afterTextChanged(Editable s) { }
    });

STA MENJAS:
    etBroj              ->  id tvog EditText-a (mora imati findViewById gore u onCreate)
    pozovilMetodu(broj) ->  metoda koja prima int (npr. jedanPost(broj);  ili postPoBroju(broj);)

---------------------------------------------
6) UNOS TEKSTA U EDITTEXT
---------------------------------------------
KADA: zadatak kaze "kada se unese tekst / ime / rec".
PRIPREMA: u xml EditText sa id (npr. etIme).
GDE: UNUTAR onCreate. Isto kao (5), samo BEZ parseInt (jer je tekst, ne broj).
IMPORTI (na vrh): import android.text.Editable;  i  import android.text.TextWatcher;

KOD (lepi unutar onCreate):

    etIme.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            pozovilMetodu(s.toString());   // <-- poziv metode koja PRIMA tekst
        }
        @Override public void afterTextChanged(Editable s) { }
    });

STA MENJAS:
    etIme                        ->  id tvog EditText-a
    pozovilMetodu(s.toString())  ->  metoda koja prima String (npr. trazi(s.toString());)

---------------------------------------------
DVA CELA PRIMERA (metoda + poziv spojeni)
---------------------------------------------
Primer 1 - "klikom na dugme dobavi sve postove":

    // 1) metoda ide ISPOD onCreate:
    private void sviPostovi() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText("Postova: " + response.body().size());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

    // 2) okidac + poziv idu UNUTAR onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        sviPostovi();
    });

Primer 2 - "kada je checkbox cekiran prikazi post broj 3":

    // 1) metoda ISPOD onCreate:
    private void jedanPost(int id) {
        Call<Post> call = ClientUtils.apiService.getPost(id);
        call.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText(response.body().title);
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

    // 2) okidac + poziv UNUTAR onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            jedanPost(3);
        }
    });

---------------------------------------------
IMPORTI ZA OKIDACE (na vrh fajla, po potrebi)
---------------------------------------------

    import android.widget.Button;
    import android.widget.CheckBox;
    import android.widget.Switch;
    import android.text.Editable;
    import android.text.TextWatcher;
=============================================
DEO A - RETROFIT (postovi sa neta)
=============================================

Sve metode idu ISPOD onCreate. POZIV ide u okidac iz sekcije OKIDACI.

---------------------------------------------
A1 - Dobavi SVE postove + prebroj
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void sviPostovi() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    Toast.makeText(MainActivity.this, "Postova: " + lista.size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  u onCreate ->  sviPostovi();
    na dugme:        dugme.setOnClickListener(v -> sviPostovi());
    na checkbox:     u if (isChecked) ->  sviPostovi();
MENJAS: nista bitno (osim gde/sta prikazujes).

---------------------------------------------
A2 - Dobavi JEDAN post po id
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void jedanPost(int id) {
        Call<Post> call = ClientUtils.apiService.getPost(id);
        call.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText(response.body().title);
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  jedanPost(3);
    na dugme:        dugme.setOnClickListener(v -> jedanPost(3));
    na checkbox:     if (isChecked) jedanPost(3);
MENJAS pri pozivu: broj 3 -> id iz zadatka.
MENJAS u kodu: u liniji tvPrvi.setText(response.body().title); rec title -> polje (body, link).
    Ako je broj:  tvPrvi.setText(String.valueOf(response.body().commentCount));
    tvPrvi -> id tvog TextView-a.

---------------------------------------------
A3 - PRVI post (title prvog u listi)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void prviPost() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    if (!lista.isEmpty()) {
                        tvPrvi.setText(lista.get(0).title);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  prviPost();
    na dugme:        dugme.setOnClickListener(v -> prviPost());
MENJAS: "prvi" = get(0). Za N-ti: lista.get(N-1). title -> polje. tvPrvi -> tvoj TextView.
Napomena: "prvi" NIJE getPost(1). Ako pise "prvi u listi/sa sajta", uzmi get(0).

---------------------------------------------
A4 - N-ti / POSLEDNJI post u listi
---------------------------------------------
Isto kao A3, menjas samo koji element uzimas:

    // treci:
    if (lista.size() >= 3) {
        tvPrvi.setText(lista.get(2).title);
    }

    // poslednji:
    if (!lista.isEmpty()) {
        tvPrvi.setText(lista.get(lista.size() - 1).title);
    }

PODSETNIK (iz LISTE sa neta):
    prvi -> get(0), treci -> get(2), poslednji -> get(size() - 1), N-ti -> get(N - 1).
    Uvek proveri if (!lista.isEmpty()) ili size() >= N.
MENJAS: broj u get(...) -> koji po redu; title -> polje.

---------------------------------------------
A5 - Post po unetom broju (EditText -> po id)
---------------------------------------------
GDE: metoda postPoBroju ISPOD onCreate. TextWatcher (okidac 5) ide UNUTAR onCreate.

    private void postPoBroju(int broj) {
        Call<Post> call = ClientUtils.apiService.getPost(broj);
        call.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText(response.body().title);
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV: automatski iz TextWatcher-a (okidac 5), poziva se sam kad korisnik kuca. Unutra: postPoBroju(broj);
MENJAS: title -> polje. Za "redni broj" (pozicija u listi) koristi getPosts() pa lista.get(broj).

---------------------------------------------
A6 - Azuriraj post (PUT): dobavi, izmeni, posalji, Toast
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void azurirajPost(int id) {
        Call<Post> getCall = ClientUtils.apiService.getPost(id);
        getCall.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Post p = response.body();
                    p.title = "Izmenjen naslov";
                    Call<Post> putCall = ClientUtils.apiService.updatePost(id, p);
                    putCall.enqueue(new Callback<Post>() {
                        @Override
                        public void onResponse(Call<Post> call, Response<Post> response) {
                            if (response.isSuccessful() && response.body() != null) {
                                Toast.makeText(MainActivity.this, "Novo: " + response.body().title,
                                        Toast.LENGTH_LONG).show();
                            }
                        }
                        @Override
                        public void onFailure(Call<Post> call, Throwable t) {
                            Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> azurirajPost(7));
MENJAS pri pozivu: 7 -> id.
MENJAS u kodu: p.title = "Izmenjen naslov"; -> polje i nova vrednost.

---------------------------------------------
A7 - Dodaj post (POST)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dodajPost() {
        Post p = new Post();
        p.title = "Naslov";
        p.body = "Sadrzaj";
        Call<Post> call = ClientUtils.apiService.addPost(p);
        call.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.code() == 200 || response.code() == 201) {
                    Toast.makeText(MainActivity.this, "Dodat id: " + response.body().id,
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "POST greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dodajPost());
MENJAS: linije p.title = ...; p.body = ...; -> polja i vrednosti.

---------------------------------------------
A8 - Postovi sa comment_count preko praga (broj + ispis)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void popularni(int prag) {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    int brojac = 0;
                    for (Post p : response.body()) {
                        if (p.commentCount > prag) {
                            sb.append(p.title).append("\n");
                            brojac++;
                        }
                    }
                    tvPrvi.setText("Ima " + brojac + ":\n" + sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> popularni(5));
MENJAS pri pozivu: 5 -> prag.
MENJAS u kodu: if (p.commentCount > prag) -> polje i znak; sta ispisujes.

---------------------------------------------
A9 - Post sa najvise komentara (max)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void najviseKomentara() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    if (!lista.isEmpty()) {
                        Post max = lista.get(0);
                        for (Post p : lista) {
                            if (p.commentCount > max.commentCount) {
                                max = p;
                            }
                        }
                        tvPrvi.setText(max.title);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> najviseKomentara());
MENJAS: commentCount -> polje (> za max, < za min); max.title -> sta prikazujes.

---------------------------------------------
A10 - Ispisi sve naslove kao tekst
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void sviNaslovi() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    for (Post p : response.body()) {
                        sb.append(p.title).append("\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> sviNaslovi());
MENJAS: p.title -> polje; tvPrvi -> TextView.

=============================================
DEO B - SQLITE (postovi u lokalnoj bazi)
=============================================

Poziv helper metoda: preko objekta helper (npr. helper.dodaj(p)). helper si napravio u onCreate.
Cist SQLite (baza vec puna) -> poziv ide direktno u okidac. Spoj -> vidi DEO C.

---------------------------------------------
B0 - SQLiteHelper - CEO FAJL (sa svim kolonama)
---------------------------------------------
GDE: novi fajl SQLiteHelper. Ubacene su SVE kolone (title, body, link, comment_count, user_id).

    package com.example.kolokvijum2;

    import android.content.ContentValues;
    import android.content.Context;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;
    import java.util.ArrayList;
    import java.util.List;

    public class SQLiteHelper extends SQLiteOpenHelper {

        public static final String TABLE = "POSTS";
        public static final String COL_ID = "_id";
        public static final String COL_TITLE = "title";
        public static final String COL_BODY = "body";
        public static final String COL_LINK = "link";
        public static final String COL_COMMENT_COUNT = "comment_count";
        public static final String COL_USER_ID = "user_id";

        private static final String DB_NAME = "kolokvijum.db";
        private static final int DB_VERSION = 1;

        private static final String DB_CREATE = "create table " + TABLE + "("
                + COL_ID + " integer primary key autoincrement, "
                + COL_TITLE + " text, "
                + COL_BODY + " text, "
                + COL_LINK + " text, "
                + COL_COMMENT_COUNT + " integer, "
                + COL_USER_ID + " integer"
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

Pazi (vidi 00 PRAVILA, Pravilo 4):
    Svaka kolona sem poslednje ima zarez. Tip ima razmak pre (" text", ne "text").
    Sta upisujes i sta citas mora da postoji u DB_CREATE.
    Ako menjas DB_CREATE posle prvog pokretanja: deinstaliraj app sa emulatora pa pokreni.

U MainActivity: private SQLiteHelper helper; (polje) i u onCreate helper = new SQLiteHelper(this);

---------------------------------------------
B1 - Ubaci post (iz objekta)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public void dodaj(Post p) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_TITLE, p.title);
        v.put(COL_BODY, p.body);
        v.put(COL_LINK, p.link);
        v.put(COL_COMMENT_COUNT, p.commentCount);
        v.put(COL_USER_ID, p.userId);
        db.insert(TABLE, null, v);
        db.close();
    }

POZIV (iz MainActivity):
    najcesce u petlji posle Retrofit-a (DEO C), npr:  helper.dodaj(lista.get(i));
MENJAS: v.put linije -> tvoje kolone i polja (koliko kolona, toliko v.put).

---------------------------------------------
B2 - Vrati sve postove (lista)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public List<Post> vratiSve() {
        List<Post> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        if (c.moveToFirst()) {
            do {
                Post p = new Post();
                p.title = c.getString(c.getColumnIndexOrThrow(COL_TITLE));
                p.body = c.getString(c.getColumnIndexOrThrow(COL_BODY));
                p.link = c.getString(c.getColumnIndexOrThrow(COL_LINK));
                p.commentCount = c.getInt(c.getColumnIndexOrThrow(COL_COMMENT_COUNT));
                p.userId = c.getInt(c.getColumnIndexOrThrow(COL_USER_ID));
                lista.add(p);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

POZIV (iz okidaca):
    List<Post> svi = helper.vratiSve();
    for (Post p : svi) {
        Log.i("BAZA", p.title);
    }
MENJAS: p.polje = c.getString/getInt(...) -> tvoja polja i kolone; getString za tekst, getInt za broj.
Napomena: getColumnIndexOrThrow (ne getColumnIndex) da nema upozorenja.

---------------------------------------------
B3 - Prebroj postove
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

POZIV (iz okidaca ili iz onResponse posle upisa):
    int n = helper.prebroj();
    tvPrvi.setText("U bazi: " + n);
MENJAS: nista.

---------------------------------------------
B4 - Prvi post u tabeli (ne id=1)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public Post vratiPrvi() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        Post p = null;
        if (c.moveToFirst()) {
            p = new Post();
            p.title = c.getString(c.getColumnIndexOrThrow(COL_TITLE));
            p.commentCount = c.getInt(c.getColumnIndexOrThrow(COL_COMMENT_COUNT));
        }
        c.close();
        db.close();
        return p;
    }

POZIV (iz okidaca, cist SQLite):
    Post prvi = helper.vratiPrvi();
    if (prvi != null) {
        tvDrugi.setText(prvi.title);
    }
MENJAS: polja koja citas/prikazujes.
Napomena: "prvi u tabeli" = prvi po _id (ASC, LIMIT 1). Ako je prvi obrisan, vraca sledeci, ne id=1.

---------------------------------------------
B4b - N-ti post iz baze (npr. TRECI)
---------------------------------------------
GDE: metoda u SQLiteHelper. Za "treci post iz baze" (index 2).

    public Post vratiPoRedu(int index) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC");
        Post p = null;
        if (c.moveToPosition(index)) {
            p = new Post();
            p.title = c.getString(c.getColumnIndexOrThrow(COL_TITLE));
            p.commentCount = c.getInt(c.getColumnIndexOrThrow(COL_COMMENT_COUNT));
            p.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));
        }
        c.close();
        db.close();
        return p;
    }

POZIV (iz okidaca, cist SQLite):
    Post treci = helper.vratiPoRedu(2);
    if (treci != null) {
        tvDrugi.setText(treci.title);
    }
MENJAS pri pozivu: 2 -> koji po redu (prvi 0, drugi 1, treci 2...).
MENJAS u kodu: polja koja citas/prikazujes.
Napomena: moveToPosition(index) skoci na red sa tim indeksom. Vraca false ako toliko redova nema,
    zato je zastita if (treci != null). Baza mora imati bar toliko redova (npr. za treci -> bar 3).

---------------------------------------------
B5 - Poslednji post u tabeli (najveci id)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public Post vratiPoslednji() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " DESC", "1");
        Post p = null;
        if (c.moveToFirst()) {
            p = new Post();
            p.title = c.getString(c.getColumnIndexOrThrow(COL_TITLE));
            p.commentCount = c.getInt(c.getColumnIndexOrThrow(COL_COMMENT_COUNT));
        }
        c.close();
        db.close();
        return p;
    }

POZIV:
    Post zadnji = helper.vratiPoslednji();
    if (zadnji != null) tvDrugi.setText(zadnji.title);
MENJAS: samo "ASC" -> "DESC" u odnosu na B4.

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

POZIV (iz okidaca):
    na checkbox (odcekiran):  else { helper.obrisiPrvi(); }
    na dugme:                 dugme.setOnClickListener(v -> helper.obrisiSve());
MENJAS: obrisiPrvi/obrisiPoslednji razlika je samo ASC/DESC.

---------------------------------------------
B7 - Izmeni post po id
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public void izmeni(int id, String noviTitle) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_TITLE, noviTitle);
        db.update(TABLE, v, COL_ID + "=" + id, null);
        db.close();
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> helper.izmeni(2, "Novi naslov"));
MENJAS pri pozivu: 2 -> id reda; "Novi naslov" -> nova vrednost.

---------------------------------------------
B8 - Sacuvaj celu listu (sa brisanjem, bez duplikata)
---------------------------------------------
GDE: metoda u SQLiteHelper.

    public void sacuvajListu(List<Post> lista) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Post p : lista) {
            ContentValues v = new ContentValues();
            v.put(COL_TITLE, p.title);
            v.put(COL_BODY, p.body);
            v.put(COL_LINK, p.link);
            v.put(COL_COMMENT_COUNT, p.commentCount);
            v.put(COL_USER_ID, p.userId);
            db.insert(TABLE, null, v);
        }
        db.close();
    }

POZIV: iz onResponse Retrofit-a (DEO C):  helper.sacuvajListu(response.body());
MENJAS: v.put linije -> tvoje kolone/polja. Ako zadatak trazi "dodaj jos", izbaci db.delete.

---------------------------------------------
B9 - Sacuvaj samo preko praga (filter + brisanje)
---------------------------------------------
GDE: metoda u SQLiteHelper. VAZNO: ima db.delete na pocetku (da se ne gomila).

    public void sacuvajAko(List<Post> lista, int prag) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Post p : lista) {
            if (p.commentCount > prag) {
                ContentValues v = new ContentValues();
                v.put(COL_TITLE, p.title);
                v.put(COL_BODY, p.body);
                v.put(COL_LINK, p.link);
                v.put(COL_COMMENT_COUNT, p.commentCount);
                v.put(COL_USER_ID, p.userId);
                db.insert(TABLE, null, v);
            }
        }
        db.close();
    }

POZIV: iz onResponse (DEO C):  helper.sacuvajAko(response.body(), 5);
MENJAS pri pozivu: 5 -> prag.
MENJAS u kodu: if (p.commentCount > prag) -> polje i znak.

Napomena: za jos operacija (N-ti red, sortirano, SUM, nadji po nazivu) vidi 06 SQLITE PROSIRENO,
zameni Kontinent -> Post i kolone -> ove gore. Struktura je ista.

=============================================
DEO C - SPOJ (Retrofit + SQLite) - NAJCESCE
=============================================

Pravilo (vidi 00 PRAVILA, Pravilo 2): baza se puni U onResponse. Na dugme zoves metodu
koja dobavlja pa cuva. Sve sto zavisi od baze (broj, prvi iz baze) ide TAKODJE u onResponse.

---------------------------------------------
C1 - Dobavi sve i upisi u bazu (+ prikazi broj)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dobaviPaSacuvajSve() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dobaviPaSacuvajSve());
MENJAS: sacuvajListu -> sacuvajAko za filter (vidi C2).

---------------------------------------------
C2 - Dobavi, upisi SAMO preko praga, prikazi broj  [test tacke 4+5]
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dobaviPaSacuvaj() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    helper.sacuvajAko(lista, 5);
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dobaviPaSacuvaj());
MENJAS pri pozivu: nista.
MENJAS u kodu: 5 -> prag; sacuvajAko ima db.delete pa se broj ne gomila.

---------------------------------------------
C3 - Dobavi prvih 10, upisi, prikazi title prvog IZ BAZE
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void prvih10PaPrvi() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    helper.obrisiSve();
                    int granica = Math.min(10, lista.size());
                    for (int i = 0; i < granica; i++) {
                        helper.dodaj(lista.get(i));
                    }
                    Post prvi = helper.vratiPrvi();
                    if (prvi != null) {
                        tvPrvi.setText(prvi.title);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na switch:  if (isChecked) prvih10PaPrvi();
    na dugme:   dugme.setOnClickListener(v -> prvih10PaPrvi());
MENJAS: 10 -> koliko; prvi.title -> polje.

---------------------------------------------
C4 - Dobavi+upisi, pa ispisi SVE iz baze u TextView
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dobaviPaIspisiIzBaze() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());

                    StringBuilder sb = new StringBuilder();
                    for (Post p : helper.vratiSve()) {
                        sb.append(p.title).append("\n");
                    }
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dobaviPaIspisiIzBaze());
MENJAS: p.title -> polje. Ovde citas iz BAZE (helper.vratiSve()), ne sa neta.

---------------------------------------------
C5 - CEO TEST ZADATAK (dugme + checkbox, sve zajedno)
---------------------------------------------
Zadatak: dugme dobavi+upisi (filter >5) i prikazi broj; checkbox cekiran -> prvi iz baze;
odcekiran -> obrisi prvi + Toast koliko ostalo.

GDE: metoda dobaviPaSacuvaj ISPOD onCreate (kao C2). Dva okidaca (dugme, checkbox) UNUTAR onCreate.

    // U onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        dobaviPaSacuvaj();
    });

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            Post prvi = helper.vratiPrvi();
            if (prvi != null) {
                tvDrugi.setText(prvi.title);
            }
        } else {
            helper.obrisiPrvi();
            int ostalo = helper.prebroj();
            Toast.makeText(MainActivity.this, "Ostalo je " + ostalo + " postova",
                    Toast.LENGTH_SHORT).show();
        }
    });

    // Metoda dobaviPaSacuvaj je kao u C2 (ISPOD onCreate).

Objasnjenje redosleda:
    - dugme: SPOJ (dobavi sa neta -> upisi -> broj), sve u onResponse. Vidi C2.
    - checkbox cekiran: CIST SQLite (baza vec puna) -> vratiPrvi direktno u listener.
    - checkbox odcekiran: CIST SQLite -> obrisiPrvi, pa ostalo racunas TU (sveza vrednost).
MENJAS: 5 (prag) u dobaviPaSacuvaj; polja koja prikazujes; id-jeve widgeta.

---------------------------------------------
C6 - Prvi put dobavi+upisi; svaki sledeci put citaj iz baze
---------------------------------------------
GDE: polje private boolean prviPut = true; IZNAD onCreate. Ceo sw blok UNUTAR onCreate.
Metoda dobaviPaSacuvaj (C2) ISPOD onCreate.

    // polje klase (iznad onCreate):
    private boolean prviPut = true;

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            if (prviPut) {
                dobaviPaSacuvaj();
                prviPut = false;
            } else {
                Post prvi = helper.vratiPrvi();
                if (prvi != null) {
                    tvPrvi.setText(prvi.title);
                }
            }
        }
    });

MENJAS: telo grana; prvi.title -> polje.
Napomena: prvi put ide na net; svaki sledeci cita iz baze (bez neta).

---------------------------------------------
C7 - Svaki naredni put cekiranja: obrisi poslednji + koliko ostalo
---------------------------------------------
GDE: polje private int brojac = 0; IZNAD onCreate. cb blok UNUTAR onCreate.
Podrazumeva da je baza vec puna (npr. dugme je pre toga dobavilo).

    // polje klase:
    private int brojac = 0;

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojac++;
            helper.obrisiPoslednji();
            int ostalo = helper.prebroj();
            Toast.makeText(MainActivity.this,
                    "Obrisano " + brojac + " puta, ostalo " + ostalo,
                    Toast.LENGTH_SHORT).show();
        }
    });

MENJAS: obrisiPoslednji -> obrisiPrvi ako zadatak trazi prvi; tekst Toast-a.

---------------------------------------------
C8 - Dobavi JEDAN (po id) i upisi taj jedan u bazu
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dobaviJedanPaUpisi(int id) {
        Call<Post> call = ClientUtils.apiService.getPost(id);
        call.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.dodaj(response.body());
                    Toast.makeText(MainActivity.this, "Upisan u bazu",
                            Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dobaviJedanPaUpisi(3));
MENJAS pri pozivu: 3 -> id. Ovde koristis helper.dodaj (bez brisanja) jer dodajes jedan.

=============================================
KAKO SAM NAPRAVIS SCENARIO KOJI NIJE OVDE
=============================================

Sklapaj po pitanjima:
    1. Odakle podatak? net -> DEO A;  baza -> DEO B;  oboje -> DEO C.
    2. Svi ili jedan? svi -> A1/B2;  jedan -> A2 (id) ili A3/A4 (pozicija).
    3. Sta radis? prikaz polja (A2/A3), filter (A8), max (A9), broj (A1/B3),
       ispis svih (A10/B2+StringBuilder), upis (C1/C2), citaj iz baze (B4).
    4. Kada? okidac iz sekcije OKIDACI (pokretanje/dugme/checkbox/switch/EditText).
    5. Prvi put drugacije? -> C6. Brojac cekiranja? -> C7.

Za detalj bilo kog koraka: 00 PRAVILA (pravila), 01 RETROFIT PROSIRENO (R1-R32),
06 SQLITE PROSIRENO (S1-S32).

=============================================
CESTE GRESKE (postovi) - vidi i 00 PRAVILA
=============================================

1. comment_count ostane 0 -> fali @SerializedName("comment_count") + njen import.
2. column 'X' does not exist -> citas kolonu koje nema u DB_CREATE (uskladi DB_CREATE=upis=citanje).
3. broj se gomila (51, 102...) -> fali db.delete na pocetku sacuvaj metode.
4. uvek isti broj u Toast-u -> racunas vrednost u onCreate umesto u listeneru (racunaj u trenutku).
5. baza prazna / broj 0 posle klika -> citas bazu na klik umesto u onResponse (spoj ide u onResponse).
6. app puca na cekiranje -> otvori Logcat, nadji Caused by (vidi 00 PRAVILA, Pravilo 6).
7. mesas post.id (server) i _id (red u tabeli) -> to su dve razlicite stvari.
