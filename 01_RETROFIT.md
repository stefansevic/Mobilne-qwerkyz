# 01 RETROFIT PROSIRENO - kompletne beleske za kolokvijum (Retrofit + Gson, findViewById, API 30)

Beleske za popravni. Cilj: kad na kolokvijumu vidis bilo koji zadatak sa internetom (dobavi,
posalji, azuriraj podatke), ovde nadjes skoro identican primer i samo zamenis nazive svojim.

findViewById (bez ViewBinding). Java. API 30. Radi i sa jsonplaceholder i sa beeceptor mockom.

============================================================
DEO 0 - GDE JE LINK i sta se pise gde
============================================================

Retrofit ima 6 mesta gde se pise kod. Link (URL servera) ide na TACNO JEDNO mesto:

    Link se upisuje u klasi ClientUtils, u polje baseUrl (SERVICE_API_PATH).

    1. build.gradle        -> dodas biblioteke Retrofit + Gson, pa Sync
    2. AndroidManifest.xml -> dodas INTERNET dozvolu
    3. Model klasa         -> opis podatka (polja = kljucevi iz JSON-a)
    4. ApiService (interfejs) -> spisak zahteva (@GET, @POST, @PUT) i putanje
    5. ClientUtils         -> OVDE je link (baseUrl) + pravljenje Retrofit instance
    6. MainActivity        -> tu POZIVAS zahtev (enqueue) i obradis odgovor

Kako se link spaja sa putanjom:

    baseUrl u ClientUtils:   https://dummy-json.mock.beeceptor.com/
    putanja u @GET("posts"):                                  posts
    ceo URL:                 https://dummy-json.mock.beeceptor.com/posts

Dva pravila:
    baseUrl (link) MORA da se zavrsava sa /
    putanja u @GET/@POST NE pocinje sa / (samo "posts", ne "/posts")

============================================================
DEO 0b - KONCEPT: sta je to sto menjas (procitaj polako)
============================================================

Retrofit je biblioteka koja salje zahtev na internet i vraca odgovor.
Server vraca podatke u JSON formatu (tekst sa parovima kljuc: vrednost).
Gson je pomocnik koji taj JSON pretvara u Java objekat (i obrnuto).

Lanac koji moras da razumes:

    JSON kljuc (sa servera)  ->  polje u modelu (isto ime!)  ->  koristis u kodu

    Primer, server vrati:  { "title": "AI", "comment_count": 8 }
    Model mora imati:      public String title;  i polje za comment_count.

NAJVAZNIJE PRAVILO:
    Ime polja u modelu MORA biti IDENTICNO kljucu u JSON-u.
    Ako se ne poklapa, Gson ne popuni polje i ostane null (tekst) ili 0 (broj).
    Ako kljuc ima donju crtu (comment_count), koristis @SerializedName (vidi R22).

STA JE TO STO MENJAS na kolokvijumu:
    Menjas ENTITET (sta dobavljas) i njegov ENDPOINT. Sve ostalo (struktura poziva) je isto.
    Ako zadatak trazi postove -> model Post, endpoint "posts".
    Ako trazi korisnike -> model User, endpoint "users".
    Ako trazi todos -> model Todo, endpoint "todos".
    Menjaju se uvek iste stvari: model (polja), endpoint (putanja), i koje polje prikazujes.

Entiteti na ovom mocku (dummy-json.mock.beeceptor.com):
    posts, comments, companies, users, roles, todos, quotes, countries, continents.
    Za svaki entitet vec imas gotov model u zasebnim fajlovima po entitetu.

Vazna olaksica:
    NE moras da stavis SVA polja iz JSON-a u model. Samo ona koja koristis.
    Gson ignorise kljuceve za koje nemas polje. (Vidi R32.)

Veza sa bazom (SQLite):
    Retrofit dobavi podatke. Ako zadatak trazi "sacuvaj u bazu", tu dobijenu listu prosledis
    metodi iz SQLite fajla (helper.sacuvajListu / sacuvajAko). Link je i dalje samo u ClientUtils.
    Vidi R11, R12, R13.

============================================================
DEO 1 - MAPA: kad vidis OVU formulaciju, idi na OVAJ scenario
============================================================

"dobavi sve / prebroj koliko ima"                     -> R1
"dobavi jedan po id (npr. posts/3)"                   -> R2
"title/name PRVOG (prvi u listi)"                     -> R3 (get(0))
"email/telo TRECEG"                                   -> R4 (get(2))
"unese broj u EditText -> stavka tog broja"           -> R5 (po id) ili R6 (po poziciji)
"azuriraj sedmi (polje = vrednost) i Toast"           -> R7 (GET pa PUT)
"dodaj nov (POST)"                                     -> R8
"dobavi sa parametrom (?postId=1)"                    -> R9
"model sa beeceptor / dummy-json ..."                 -> R10 (endpoint pravilo)
"dobavi sve i UPISI u bazu"                            -> R11
"upisi one preko praga"                               -> R12
"upisi prvih 10"                                       -> R13
"ispisi sve kao tekst"                                -> R14
"prilikom pokretanja ..."                             -> R15
"klikom na dugme ..."                                 -> R16
"kada je checkbox cekiran ..."                        -> R17
"kada je switch na on ..."                            -> R18
"prvi put ... svaki sledeci put ..."                  -> R19
"greska / provera odgovora"                           -> R20
"vise poziva odjednom"                                -> R21
"kljuc ima donju crtu (comment_count)"                -> R22 (@SerializedName)
"samo zavrsene / completed = true (todos)"            -> R23 (boolean filter)
"JSON ima listu (lines, oceans...)"                   -> R24 (List polje)
"koliko ima onih koji zadovoljavaju uslov"            -> R25
"sa najvecim marketCap / popularityIndex"             -> R26 (max po polju)
"filtriraj po tekstu (industry = Technology)"         -> R27
"broj drzava TRECEG kontinenta"                       -> R28
"obrisi (DELETE)"                                     -> R29
"dobavi, upisi, pa procitaj iz baze i prikazi"        -> R30
"kada se u EditText unese TEKST (ime) ..."            -> R31
"entitet ima mnogo polja"                             -> R32

============================================================
DEO 2 - FIKSNI DEO (podesis prvo)
============================================================

------------------------------------------------------------
2a - build.gradle (Module: app)
------------------------------------------------------------
GDE: u blok dependencies { ... } dodaj:

    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'

Pa klikni Sync Now.

Objasnjenje: gson (JSON <-> Java), retrofit (zahtevi), converter-gson (spaja to dvoje).

------------------------------------------------------------
2b - AndroidManifest.xml (INTERNET)
------------------------------------------------------------
GDE: IZNAD taga <application>:

    <uses-permission android:name="android.permission.INTERNET" />

Bez ove dozvole svaki zahtev pada u onFailure.
Napomena (zamka): ako je link http (ne https), dodaj u <application> tag android:usesCleartextTraffic="true".
    jsonplaceholder i beeceptor su https, pa ti to najcesce ne treba.

------------------------------------------------------------
2c - Model klasa (polja = JSON kljucevi)
------------------------------------------------------------
GDE: novi fajl. Desni klik na paket > New > Java Class > ime: Post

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
    }

Detaljno objasnjenje:
    Polja se zovu kao JSON kljucevi (title, body, link...). Gson po imenu spaja JSON sa poljem.
    comment_count ima donju crtu, pa polje zovemo commentCount a @SerializedName kaze pravi kljuc (vidi R22).
    userId i id su brojevi (int), title/body/link su tekst (String).

MENJAS:
    Post -> ime entiteta koji dobavljas (User, Todo, Company...)
    polja -> tacni kljucevi iz JSON-a tog entiteta (imas gotove modele u entitet fajlovima)
    (sta je to: model je Java opis onoga sto server vraca; menjas ga po entitetu iz zadatka)

------------------------------------------------------------
2d - ApiService (INTERFEJS, ne klasa)
------------------------------------------------------------
GDE: novi fajl. Desni klik na paket > New > Java Class > tip Interface > ime: ApiService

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

Detaljno objasnjenje:
    @GET("posts") je zahtev na /posts (vraca sve). @GET("posts/{id}") vraca jedan; {id} popuni @Path.
    @POST dodaje, @PUT menja; oba salju objekat preko @Body.
    Call<Tip> je zahtev; Tip je sta ocekujes nazad (Post ili ArrayList<Post>).
    Ne pises telo metoda; Retrofit ga sam pravi.

MENJAS:
    "posts" u putanjama -> tvoj endpoint ("users", "todos"...)
    Post u tipovima -> tvoj model
    (sta je to: ovde samo NABRAJAS koje zahteve zelis; dodaj onoliko metoda koliko ti treba)

------------------------------------------------------------
2e - ClientUtils (OVDE JE LINK)
------------------------------------------------------------
GDE: novi fajl. Desni klik na paket > New > Java Class > ime: ClientUtils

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

Detaljno objasnjenje:
    SERVICE_API_PATH je LINK servera. Menjas ga po zadatku (mora zavrsiti sa /).
    Retrofit.Builder pravi instancu; addConverterFactory ukljucuje Gson.
    apiService je preko cega pozivas zahteve iz MainActivity (ClientUtils.apiService.getPosts()).

MENJAS:
    SERVICE_API_PATH -> link iz zadatka. Za jsonplaceholder: "https://jsonplaceholder.typicode.com/".

------------------------------------------------------------
2f - MainActivity osnova + obrazac poziva
------------------------------------------------------------
GDE: MainActivity.java. Importi na vrh.

    package com.example.kolokvijum2;

    import android.os.Bundle;
    import android.util.Log;
    import android.widget.Toast;
    import androidx.appcompat.app.AppCompatActivity;
    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.Callback;
    import retrofit2.Response;

    public class MainActivity extends AppCompatActivity {

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            // odavde zoves metode koje rade zahteve
        }

        // metode sa zahtevima idu ovde, ispod onCreate
    }

Obrazac SVAKOG poziva (zapamti napamet):

    Call<TIP> call = ClientUtils.apiService.METODA(...);
    call.enqueue(new Callback<TIP>() {
        @Override
        public void onResponse(Call<TIP> call, Response<TIP> response) {
            if (response.isSuccessful() && response.body() != null) {
                // ovde koristis response.body()
            }
        }
        @Override
        public void onFailure(Call<TIP> call, Throwable t) {
            Log.e("RETROFIT", "Greska: " + t.getMessage());
        }
    });

Detaljno objasnjenje:
    enqueue radi zahtev U POZADINI (ne sme na glavnoj niti, inace app puca).
    Kad odgovor stigne -> onResponse; ako pukne veza -> onFailure.
    response.body() postoji SAMO unutar onResponse. Ne mozes ga koristiti odmah posle enqueue.
    response.isSuccessful() je true za kodove 200-299. Moze i response.code() == 200.

============================================================
DEO 3 - SCENARIJI (svaki: sta trazi, GDE, kod, objasnjenje, MENJAS)
============================================================

Sve metode ispod idu UNUTAR MainActivity, ispod onCreate.
Poziv (npr. ucitajSve();) ide u okidac (onCreate, onClick, onCheckedChanged) - vidi R15-R18.

------------------------------------------------------------
R1 - Dobavi SVE (lista) i/ili prebroj
------------------------------------------------------------
Trazi se: "dobavi sve postove", "koliko ima".

    private void ucitajSve() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    Toast.makeText(MainActivity.this, "Ima ih: " + lista.size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    getPosts() vrati celu listu. lista.size() je broj elemenata.
    Kroz listu prolazis petljom: for (Post p : lista) { ... }.

MENJAS:
    Post, getPosts -> tvoj model i metoda. (sta je to: ArrayList<Post> je lista objekata koju server vrati)

------------------------------------------------------------
R2 - Dobavi JEDAN po id (@Path)
------------------------------------------------------------
Trazi se: "dobavi post broj 3", "posts/3".

    private void ucitajJedan(int id) {
        Call<Post> call = ClientUtils.apiService.getPost(id);
        call.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Post p = response.body();
                    tvNaslov.setText(p.title);
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Poziv: ucitajJedan(3);

Detaljno objasnjenje:
    getPost(3) napravi URL .../posts/3 (broj ubaci u {id}). Vraca JEDAN objekat, ne listu.

MENJAS:
    getPost -> tvoja metoda; p.title -> polje koje prikazujes; 3 -> id iz zadatka

------------------------------------------------------------
R3 - PRVI u listi (get(0)) + odredjeno polje
------------------------------------------------------------
Trazi se: "title PRVOG posta", "name prvog komentara".

    private void prvi() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    if (!lista.isEmpty()) {
                        tvNaslov.setText(lista.get(0).title);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje (vazna razlika):
    "prvi" = prvi u listi = getPosts() pa lista.get(0). To NIJE isto sto i getPost(1) (id=1).
    Na jsonplaceholder ispadne isto, ali na drugom serveru ne mora. Ako pise "prvi", uzmi get(0).

MENJAS:
    .title -> polje koje trazis; Post/getPosts -> tvoj model i metoda

------------------------------------------------------------
R4 - TRECI u listi (get(2))
------------------------------------------------------------
Trazi se: "email TRECEG komentara", "treci po redu".

    // ... isto kao R3, samo:
    if (lista.size() >= 3) {
        tvNaslov.setText(lista.get(2).title);
    }

Detaljno objasnjenje:
    lista.get(2) je treci element (0 prvi, 1 drugi, 2 treci). Proveri size() >= 3 da ne pukne.
    Ako pise "sa id 3", onda je getPost(3) (R2), ne get(2).

MENJAS:
    2 -> koji po redu (prvi 0, treci 2...); .title -> polje

------------------------------------------------------------
R5 - Broj u EditText -> stavka tog broja (PO ID)
------------------------------------------------------------
Trazi se: "kad se unese broj, prikazi stavku pod tim brojem".

GDE: TextWatcher se kaci u onCreate (posle findViewById). Metoda je ispod onCreate.

    // u onCreate:
    etBroj.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            String t = s.toString();
            if (!t.isEmpty()) {
                try { ucitajPoBroju(Integer.parseInt(t)); }
                catch (NumberFormatException e) { }
            }
        }
        @Override public void afterTextChanged(Editable s) { }
    });

    // metoda ispod onCreate:
    private void ucitajPoBroju(int broj) {
        Call<Post> call = ClientUtils.apiService.getPost(broj);
        call.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    etTekst.setText(response.body().title);
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Importi: import android.text.Editable; import android.text.TextWatcher;

Detaljno objasnjenje:
    TextWatcher hvata svaku promenu teksta. Integer.parseInt pretvori tekst u broj (u try-catch jer moze ne biti broj).
    getPost(broj) dobavi stavku sa tim id.

MENJAS:
    getPost -> tvoja metoda; .title -> polje koje prikazujes; etBroj/etTekst -> id tvojih polja

------------------------------------------------------------
R6 - Broj u EditText -> stavka tog REDNOG BROJA (PO POZICIJI)
------------------------------------------------------------
Trazi se: "stavka pod REDNIM brojem koji odgovara unetom broju".

    private void ucitajPoRednom(int broj) {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    if (broj >= 0 && broj < lista.size()) {
                        etTekst.setText(lista.get(broj).title);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    Razlika od R5: uzimas element sa POZICIJE u listi (get(broj)), ne po id. Proveri granice.
    Na jsonplaceholder je R5 (po id) najcesce dovoljna.

MENJAS:
    .title -> polje; ostalo isto

------------------------------------------------------------
R7 - Azuriraj (PUT): dobavi, izmeni polje, posalji, Toast
------------------------------------------------------------
Trazi se: "azuriraj sedmi tako da polje = vrednost i prikazi u Toast".
Logika: prvo GET (da dobijes objekat), pa PUT (izmenjen). PUT je UNUTAR onResponse od GET-a.

    private void azurirajSedmi() {
        Call<Post> getCall = ClientUtils.apiService.getPost(7);
        getCall.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Post p = response.body();
                    p.title = "Izmenjeno";
                    posaljiIzmenu(p);
                }
            }
            @Override
            public void onFailure(Call<Post> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

    private void posaljiIzmenu(Post p) {
        Call<Post> putCall = ClientUtils.apiService.updatePost(7, p);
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

Poziv: azurirajSedmi();

Detaljno objasnjenje:
    PUT mora biti POSLE GET-a jer prvo moramo dobiti objekat pa mu promeniti polje.
    Zato je posaljiIzmenu pozvan iznutra, iz onResponse GET poziva. Razdvojeno u dve metode radi preglednosti.

MENJAS:
    7 -> id koji menjas; p.title = "..." -> polje i vrednost koje zadatak trazi; getPost/updatePost -> tvoje metode

------------------------------------------------------------
R8 - Dodaj nov (POST)
------------------------------------------------------------
Trazi se: "POST metoda za dodavanje".

    private void dodaj() {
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

Detaljno objasnjenje:
    Napravis objekat, popunis polja, posaljes preko @Body (Gson ga pretvori u JSON).
    POST cesto vrati 201 (Created), zato proveravamo i 200 i 201.

MENJAS:
    Post, addPost -> tvoj model i metoda; polja koja postavljas -> po zadatku

------------------------------------------------------------
R9 - Dobavi sa parametrom (@Query)
------------------------------------------------------------
Trazi se: "dobavi samo komentare za postId=1".

U ApiService dodaj:

    @GET("comments")
    Call<ArrayList<Comment>> getCommentsByPost(@retrofit2.http.Query("postId") int postId);

Metoda:

    private void ucitajZaPost(int postId) {
        Call<ArrayList<Comment>> call = ClientUtils.apiService.getCommentsByPost(postId);
        call.enqueue(new Callback<ArrayList<Comment>>() {
            @Override
            public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Log.i("RETROFIT", "Broj: " + response.body().size());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    @Query("postId") napravi URL .../comments?postId=1.
    Razlika od @Path: @Path menja deo putanje ({id}); @Query dodaje ?ime=vrednost na kraj.

MENJAS:
    "postId" -> ime parametra; Comment -> tvoj model

------------------------------------------------------------
R10 - beeceptor endpoint (VAZNO, ispravljeno)
------------------------------------------------------------
Trazi se: zadatak koristi beeceptor mock.

Pravi endpoint (baseUrl) je onaj koji pise na VRHU tvoje beeceptor kontrolne table.
Na ovom mocku to je:

    public static final String SERVICE_API_PATH = "https://dummy-json.mock.beeceptor.com/";

PAZNJA: format je .mock.beeceptor.com (stari format .free.beeceptor.com vise ne vazi za ovaj mock).
Uvek prepisi TACAN link sa vrha table i dodaj / na kraj.

Kako da proveris: otvori link + putanju u browseru (npr .../posts). Ako vidis JSON, tacno je.

Putanja i dalje ide u @GET:
    @GET("posts")  ->  ceo URL https://dummy-json.mock.beeceptor.com/posts

Detaljno objasnjenje:
    Sve ostalo je isto kao jsonplaceholder. Jedina razlika je oblik linka.
    Model klasa mora imati polja koja odgovaraju JSON kljucevima sa TVOG mocka.

MENJAS:
    SERVICE_API_PATH -> tacan link sa vrha tvoje beeceptor table (sa / na kraju)

------------------------------------------------------------
R11 - Dobavi sve pa UPISI U BAZU (Retrofit + SQLite)
------------------------------------------------------------
Trazi se: "dobaviti sve i sacuvati u bazu".
Preduslov: SQLiteHelper sa metodom sacuvajListu i polje helper u MainActivity.

    private void dobaviPaSacuvaj() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    helper.sacuvajListu(lista);
                    Toast.makeText(MainActivity.this, "Sacuvano: " + lista.size(),
                            Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    Retrofit dobavi listu. Cim stigne, prosledis je helper.sacuvajListu(lista).
    Upis se radi UNUTAR onResponse, jer lista postoji tek kad odgovor stigne.
    Isti model (Post) koristis i za Retrofit i za bazu.

MENJAS:
    Post, getPosts -> tvoj model i metoda; helper.sacuvajListu -> metoda tvoje baze

------------------------------------------------------------
R12 - Dobavi pa upisi SAMO one preko praga (filter)
------------------------------------------------------------
Trazi se: "sacuvaj one sa comment_count > 5".

    // unutar onResponse, umesto helper.sacuvajListu(lista):
    helper.sacuvajAko(lista, 5);

Detaljno objasnjenje:
    Ceo Retrofit deo je identican R11. Menja se samo koju metodu baze zoves.
    Filter radi metoda u bazi (poredi npr. p.commentCount > prag).

MENJAS:
    5 -> prag; sacuvajAko mora da poredi tacno tvoje polje (commentCount, populacija...)

------------------------------------------------------------
R13 - Dobavi pa upisi PRVIH N
------------------------------------------------------------
Trazi se: "u bazu upisati prvih 10".

    private void sacuvajPrvih10() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    int granica = Math.min(10, lista.size());
                    for (int i = 0; i < granica; i++) {
                        helper.dodaj(lista.get(i));
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    Math.min(10, lista.size()) sprecava pucanje ako ima manje od 10.
    Petlja od 0 do granica upisuje prvih 10 (helper.dodaj iz SQLite fajla).

MENJAS:
    10 -> koliko; Post/getPosts/helper.dodaj -> tvoje

------------------------------------------------------------
R14 - Ispisi celu listu kao TEKST (u TextView)
------------------------------------------------------------
Trazi se: "ispisi sve kao tekst".

    private void ispisiSve() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    for (Post p : response.body()) {
                        sb.append(p.title).append("\n");
                    }
                    tvSve.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    StringBuilder spaja sve u jedan tekst; "\n" prelazi u novi red. Na kraju tvSve.setText.
    Ako lista dolazi iz BAZE (ne sa neta), koristi helper.vratiSveKaoTekst() (S16 iz SQLite fajla).

MENJAS:
    p.title -> polje koje ispisujes; Post/getPosts -> tvoje

------------------------------------------------------------
R15 - OKIDAC: prilikom pokretanja
------------------------------------------------------------
GDE: poziv ide UNUTAR onCreate, posle setContentView i findViewById.

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        tvNaslov = findViewById(R.id.tvNaslov);
        prvi();   // "prilikom pokretanja"
    }

------------------------------------------------------------
R16 - OKIDAC: klik na dugme
------------------------------------------------------------
GDE: u onCreate, posle findViewById dugmeta.

    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> { ucitajSve(); });

Import: import android.widget.Button;

------------------------------------------------------------
R17 - OKIDAC: checkbox cekiran
------------------------------------------------------------
GDE: u onCreate, posle findViewById checkboxa.

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) { dobaviPaSacuvaj(); }
    });

Import: import android.widget.CheckBox;

------------------------------------------------------------
R18 - OKIDAC: switch na on
------------------------------------------------------------
GDE: u onCreate, posle findViewById switcha.

    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) { dobaviPaSacuvaj(); } else { /* off */ }
    });

Import: import android.widget.Switch;

Detaljno objasnjenje:
    Switch i CheckBox koriste ISTI listener (setOnCheckedChangeListener); isChecked je true kad je ukljucen.

------------------------------------------------------------
R19 - "PRVI PUT ... svaki SLEDECI put" (zastavica)
------------------------------------------------------------
Trazi se: "prvi put dobavi i upisi; svaki sledeci put procitaj iz baze".

GDE: polje ide UNUTAR MainActivity, iznad onCreate.

    private boolean prviPut = true;

Poziv (npr. switch on):

    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            if (prviPut) {
                dobaviPaSacuvaj();
                prviPut = false;
            } else {
                Post prva = helper.vratiPrvi();
                if (prva != null) {
                    Toast.makeText(MainActivity.this, prva.title, Toast.LENGTH_SHORT).show();
                }
            }
        }
    });

Detaljno objasnjenje:
    prviPut je true na pocetku. Prvi put udje u prvu granu pa se postavi na false. Svaki sledeci ide u drugu.
    "prvi post u bazi (ne id 1 vec prvi u tabeli)" = helper.vratiPrvi() (S23 iz SQLite fajla).
    Ako treba da prezivi gasenje app-a, umesto boolean koristi SharedPreferences.

MENJAS:
    telo grana -> akcije iz zadatka; prva.title -> polje

------------------------------------------------------------
R20 - Greske i provera odgovora
------------------------------------------------------------
Uvek u onResponse proveri PRE koriscenja:

    if (response.isSuccessful() && response.body() != null) {
        // tek sad koristi response.body()
    }

onFailure se poziva kad NEMA interneta ili pukne veza:

    @Override
    public void onFailure(Call<...> call, Throwable t) {
        Log.e("RETROFIT", "Greska: " + t.getMessage());
    }

Detaljno objasnjenje:
    isSuccessful proverava da je kod 200-299. body() != null da odgovor nije prazan.
    Bez ovih provera app pukne (NullPointerException) ako nesto ne stigne.

------------------------------------------------------------
R21 - Vise poziva odjednom (nezavisni)
------------------------------------------------------------
Trazi se: "prikazi prvi post, drugi komentar i broj korisnika".

    // u onCreate:
    ucitajPost();
    ucitajKomentar();
    ucitajKorisnike();

    // svaka metoda po uzoru na R2/R1, npr:
    private void ucitajKorisnike() {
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

Detaljno objasnjenje:
    Pozivi su asinhroni i nezavisni, ne cekaju jedan drugog. Svaki ima svoju metodu i callback.
    U ApiService dodaj sve potrebne metode.

MENJAS:
    entitete i metode -> po zadatku

------------------------------------------------------------
R22 - Kljuc ima donju crtu (comment_count) - @SerializedName
------------------------------------------------------------
Trazi se: kad JSON kljuc ima donju crtu ili ne odgovara imenu polja koje zelis.

U modelu:

    import com.google.gson.annotations.SerializedName;

    @SerializedName("comment_count")
    public int commentCount;

Detaljno objasnjenje:
    Gson spaja po imenu. JSON kljuc je comment_count, a u Javi je lepse commentCount.
    @SerializedName("comment_count") kaze Gson-u: "ovo polje puni iz kljuca comment_count".
    Bez toga polje ostane 0 jer se imena ne poklapaju.
    Alternativa: polje mozes nazvati tacno comment_count (radi), ali @SerializedName je urednije.

MENJAS:
    "comment_count" -> tacan JSON kljuc; commentCount -> ime polja po zelji

------------------------------------------------------------
R23 - Boolean polje: samo zavrsene (completed = true) - todos
------------------------------------------------------------
Trazi se: "prikazi samo zavrsene todos", "koliko je zavrseno".

Model Todo ima: public boolean completed;

    private void samoZavrsene() {
        Call<ArrayList<Todo>> call = ClientUtils.apiService.getTodos();
        call.enqueue(new Callback<ArrayList<Todo>>() {
            @Override
            public void onResponse(Call<ArrayList<Todo>> call, Response<ArrayList<Todo>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    for (Todo t : response.body()) {
                        if (t.completed) {
                            sb.append(t.title).append("\n");
                        }
                    }
                    tvSve.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Todo>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    completed je boolean (true/false). if (t.completed) propusti samo one zavrsene.
    Za "koliko je zavrseno" umesto ispisa broji: int brojac = 0; ... if (t.completed) brojac++;

MENJAS:
    t.completed -> tvoje boolean polje; obrni na if (!t.completed) za nezavrsene

------------------------------------------------------------
R24 - JSON ima LISTU (lines, oceans, developedCountries)
------------------------------------------------------------
Trazi se: entitet ima polje koje je niz u JSON-u (npr. continent.lines je ["Equator", ...]).

U modelu takvo polje je List<String>:

    import java.util.List;

    public List<String> lines;
    public List<String> developedCountries;

Koriscenje:

    Continent c = response.body();
    int brojLinija = c.lines.size();
    String prvaLinija = c.lines.get(0);

Detaljno objasnjenje:
    Gson niz iz JSON-a mapira u List<String> ako je polje tog tipa.
    Iz liste uzimas .size() (koliko) ili .get(0) (prvi element).
    U BAZU obicno ne cuvas celu listu, nego njen broj (size) ili prvi element (kao tekst).

MENJAS:
    lines -> tvoj kljuc koji je niz; String -> tip elemenata (ako su brojevi, List<Integer>)

------------------------------------------------------------
R25 - Prebroj one koji zadovoljavaju uslov
------------------------------------------------------------
Trazi se: "koliko ima onih sa ... vecim od ...", "koliko zavrsenih".

    private void prebrojUslov() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    int brojac = 0;
                    for (Post p : response.body()) {
                        if (p.commentCount > 5) { brojac++; }
                    }
                    Toast.makeText(MainActivity.this, "Ima: " + brojac, Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    Prodjes kroz listu, i za svaki koji prolazi uslov povecas brojac.

MENJAS:
    p.commentCount > 5 -> tvoj uslov (polje, znak, vrednost)

------------------------------------------------------------
R26 - Sa najvecom vrednoscu (max po polju)
------------------------------------------------------------
Trazi se: "firma sa najvecim marketCap", "citat sa najvecim popularityIndex".

    private void najveci() {
        Call<ArrayList<Company>> call = ClientUtils.apiService.getCompanies();
        call.enqueue(new Callback<ArrayList<Company>>() {
            @Override
            public void onResponse(Call<ArrayList<Company>> call, Response<ArrayList<Company>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Company> lista = response.body();
                    if (!lista.isEmpty()) {
                        Company max = lista.get(0);
                        for (Company c : lista) {
                            if (c.marketCap > max.marketCap) { max = c; }
                        }
                        tvNaslov.setText(max.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Company>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    Krenemo od prvog kao "trenutno najveci". Prolazimo kroz sve; ako je neko veci, on postaje max.
    Na kraju max drzi element sa najvecom vrednoscu.

MENJAS:
    Company/getCompanies -> tvoj entitet; c.marketCap -> polje po kojem trazis max; max.name -> sta prikazujes
    Za najmanji obrni znak na <.

------------------------------------------------------------
R27 - Filtriraj po tekstu (industry = Technology)
------------------------------------------------------------
Trazi se: "sve firme u industriji Technology", "svi u drzavi USA".

    private void poIndustriji(String industrija) {
        Call<ArrayList<Company>> call = ClientUtils.apiService.getCompanies();
        call.enqueue(new Callback<ArrayList<Company>>() {
            @Override
            public void onResponse(Call<ArrayList<Company>> call, Response<ArrayList<Company>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    for (Company c : response.body()) {
                        if (c.industry.equals(industrija)) {
                            sb.append(c.name).append("\n");
                        }
                    }
                    tvSve.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Company>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Poziv: poIndustriji("Technology");

Detaljno objasnjenje:
    Za tekst poredis sa .equals (NE sa ==). c.industry.equals(industrija) je true ako su isti tekst.
    Za "sadrzi" umesto tacnog poklapanja koristi c.industry.contains(industrija).

MENJAS:
    c.industry -> polje po kom filtriras; "Technology" -> vrednost; c.name -> sta prikazujes

------------------------------------------------------------
R28 - Broj drzava TRECEG kontinenta (continents, countries je broj)
------------------------------------------------------------
Trazi se: "broj drzava treceg kontinenta". Na ovom mocku continent.countries je BROJ (npr 54).

    private void brojDrzavaTreceg() {
        Call<ArrayList<Continent>> call = ClientUtils.apiService.getContinents();
        call.enqueue(new Callback<ArrayList<Continent>>() {
            @Override
            public void onResponse(Call<ArrayList<Continent>> call, Response<ArrayList<Continent>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Continent> lista = response.body();
                    if (lista.size() >= 3) {
                        tvNaslov.setText(String.valueOf(lista.get(2).countries));
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Continent>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    lista.get(2) je treci kontinent. Njegovo polje countries je BROJ (int), pa ga direktno prikazes.
    (Da je countries lista, koristio bi .size(). Ovde nije, direktno je broj.)

MENJAS:
    .countries -> polje sa brojem; 2 -> koji po redu
    Ako iz baze: helper.vratiPoRedu(2).brojDrzava (S10 iz SQLite fajla)

------------------------------------------------------------
R29 - Obrisi (DELETE)
------------------------------------------------------------
Trazi se: "obrisi stavku sa servera".

U ApiService:

    @retrofit2.http.DELETE("posts/{id}")
    Call<Void> deletePost(@Path("id") int id);

Metoda:

    private void obrisi(int id) {
        Call<Void> call = ClientUtils.apiService.deletePost(id);
        call.enqueue(new Callback<Void>() {
            @Override
            public void onResponse(Call<Void> call, Response<Void> response) {
                if (response.isSuccessful()) {
                    Toast.makeText(MainActivity.this, "Obrisano", Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<Void> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    @DELETE brise resurs. Call<Void> jer server obicno ne vrati telo (Void = nista).
    Proveravas samo isSuccessful (nema body da citas).

MENJAS:
    "posts/{id}", deletePost -> tvoj endpoint i metoda; id -> koji se brise

------------------------------------------------------------
R30 - Dobavi, upisi u bazu, pa procitaj iz baze i prikazi
------------------------------------------------------------
Trazi se: cest spoj (Priprema): dobavi sa neta, upisi u bazu, pa iz baze uzmi prvi i prikazi.

    private void dobaviUpisiPaProcitaj() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());     // upis u bazu
                    Post prvi = helper.vratiPrvi();            // citanje iz baze
                    if (prvi != null) {
                        tvNaslov.setText(prvi.title);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Detaljno objasnjenje:
    Redosled unutar onResponse: prvo upisi u bazu (sacuvajListu), pa odmah procitaj iz baze (vratiPrvi).
    Ovo je bas obrazac "dobavi prvih N u bazu, pa prikazi title prvog IZ BAZE".

MENJAS:
    Post/getPosts -> tvoje; prvi.title -> polje; helper metode -> tvoje iz SQLite fajla

------------------------------------------------------------
R31 - U EditText se unese TEKST (ime) -> pretraga
------------------------------------------------------------
Trazi se: "kad se unese tekst, prikazi onog cije ime pocinje/sadrzi taj tekst".

    // u onCreate, TextWatcher (kao R5 ali bez parseInt):
    etIme.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            trazi(s.toString());
        }
        @Override public void afterTextChanged(Editable s) { }
    });

    private void trazi(String tekst) {
        Call<ArrayList<User>> call = ClientUtils.apiService.getUsers();
        call.enqueue(new Callback<ArrayList<User>>() {
            @Override
            public void onResponse(Call<ArrayList<User>> call, Response<ArrayList<User>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    for (User u : response.body()) {
                        if (u.name.contains(tekst)) {
                            etRezultat.setText(u.email);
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

Importi: import android.text.Editable; import android.text.TextWatcher;

Detaljno objasnjenje:
    Kao R5, ali koristis tekst direktno (bez parseInt jer nije broj).
    u.name.contains(tekst) je true ako ime sadrzi uneti tekst. break izadje posle prvog pogotka.

MENJAS:
    u.name -> polje za pretragu; u.email -> sta prikazujes; User/getUsers -> tvoje

------------------------------------------------------------
R32 - Entitet ima MNOGO polja (ne moras sva)
------------------------------------------------------------
Trazi se: kad JSON ima puno kljuceva (npr. company ima 11 polja), a tebi trebaju 2-3.

    // JSON company ima: id, name, address, zip, country, employeeCount,
    // industry, marketCap, domain, logo, ceoName
    // Ako ti trebaju samo name i marketCap, model moze biti SAMO:

    public class Company {
        public String name;
        public long marketCap;
    }

Detaljno objasnjenje:
    Gson IGNORISE kljuceve za koje nemas polje. Ne mora model da ima sva polja iz JSON-a.
    Stavis samo ona koja koristis u zadatku. Manje kucanja, manje greske.
    (marketCap je long jer je veliki broj, npr milijarde.)

MENJAS:
    Ostavi samo polja koja ti trebaju za taj zadatak.

============================================================
DEO 4 - AKO NEMA SCENARIJA KOJI TI TREBA (kako da ga sam napravis)
============================================================

Skoro svaki zadatak je kombinacija ovih delova. Sklopi ga ovako:

    1. Koji ENTITET? -> napravi/uzmi model i endpoint (DEO 2c, 2d, entitet fajlovi).
    2. Dobavljas SVE ili JEDAN? -> R1 (lista) ili R2 (po id).
    3. Sta radis sa rezultatom? ->
        prikaz jednog polja (R3), N-ti element (R4), filter (R23/R27), max (R26),
        broj (R25), ispis svih (R14), upis u bazu (R11/R12/R13), citanje iz baze (R30).
    4. Kada se pokrece? -> okidac: pokretanje (R15), dugme (R16), checkbox (R17),
        switch (R18), broj u EditText (R5/R6), tekst u EditText (R31).
    5. Treba li "prvi put drugacije"? -> R19 (zastavica).

Primer sklapanja: "kad se klikne dugme, dobavi todos i prikazi koliko je zavrseno":
    okidac R16 (dugme) + R1 (dobavi listu) + R23 (broji completed) -> spojis u jednu metodu.

============================================================
DEO 5 - CESTE GRESKE I ZAMKE
============================================================

1. Zaboravljena INTERNET dozvola. -> zahtev pada u onFailure.
2. baseUrl ne zavrsava sa / ILI putanja pocinje sa /. -> pogresan URL.
3. Imena polja se ne poklapaju sa JSON kljucevima. -> polje null/0. Otvori link u browseru, prepisi kljuceve. Za donju crtu koristi @SerializedName (R22).
4. beeceptor: pogresan oblik linka. -> koristi tacan link sa vrha table (.mock.beeceptor.com), sa / na kraju. Proveri u browseru.
5. Koristis response.body() odmah posle enqueue. -> ne radi; podatak postoji tek u onResponse.
6. NetworkOnMainThreadException. -> nisi koristio enqueue. Uvek enqueue.
7. PUT/POST ne salje nista. -> fali @Body.
8. App pukne na get(2)/get(0). -> lista prazna/kraca. Proveri size().
9. Poredis tekst sa == umesto .equals. -> za String uvek .equals (ili .contains).
10. Link je http. -> dodaj android:usesCleartextTraffic="true". (beeceptor/jsonplaceholder su https.)

============================================================
DEO 6 - MINI RECNIK
============================================================

Retrofit        - biblioteka za HTTP zahteve.
Gson            - pretvara JSON u Java objekat i obrnuto, po imenu polja.
Model klasa     - opis podatka; polja = JSON kljucevi.
@SerializedName - kad se ime polja razlikuje od JSON kljuca (comment_count).
ApiService      - interfejs sa spiskom zahteva (@GET, @POST, @PUT, @DELETE).
ClientUtils     - pravi Retrofit; OVDE je link (baseUrl).
Call<T>         - jedan zahtev; T je tip odgovora.
enqueue         - izvrsi zahtev u pozadini.
onResponse      - kad odgovor stigne; tu koristis response.body().
onFailure       - kad nema interneta / pukne veza.
response.body() - Java objekat iz JSON odgovora.
response.isSuccessful() - true za kodove 200-299.
@Path           - popuni {id} u putanji.
@Query          - doda ?ime=vrednost na kraj URL-a.
@Body           - objekat koji se salje (PUT/POST).
