=============================================
00 PRAVILA I SPOJ (procitaj pre svih ostalih)
=============================================

Ovaj fajl resava stvari koje vaze za SVE entitete (posts, comments, users, todos...).
Nisu scenariji, nego pravila koja su te rusila na testu. Nauci ova pravila napamet.

=============================================
PRAVILO 1 - GDE IDE POZIV (najvaznije)
=============================================

Postoje TRI mesta gde moze da ide poziv. Biras po tome odakle dolaze podaci.

A) CIST RETROFIT (samo dobavljanje sa neta, bez baze)
   Metoda sa call.enqueue ide ISPOD onCreate.
   Poziv te metode ide u OKIDAC (onCreate za "pri pokretanju", ili u dugme/checkbox/switch).

B) CIST SQLITE (samo rad sa vec punom bazom, bez neta)
   helper metoda je u SQLiteHelper.
   Poziv helper.necega() ide direktno u OKIDAC (dugme/checkbox/switch),
   jer baza vec postoji, ne cekamo internet.

C) SPOJ (dobavi sa neta PA upisi/citaj bazu) - ovo je najcesce na kolokvijumu
   NE zoves helper direktno na dugme.
   Na dugme zoves metodu koja PRVO dobavlja, pa TEK U onResponse radi sa bazom.
   (Ceo recept je u PRAVILO 2.)

Kako da znas koje je koje (pitaj se: odakle dolaze podaci?):
   - "prikazi title prvog posta sa sajta"      -> A (cist Retrofit)
   - "prikazi prvi post IZ BAZE na cekiranje"   -> B (cist SQLite, baza vec puna)
   - "dobavi postove i upisi u bazu"            -> C (spoj)

=============================================
PRAVILO 2 - RECEPT ZA SPOJ RETROFIT + SQLITE
=============================================

Ovo je srce kolokvijuma. Nauci ovaj redosled napamet.

KLJUCNA ISTINA:
   Retrofit dobavlja u POZADINI. Lista podataka NE postoji odmah.
   Ona postoji TEK unutar onResponse, kad odgovor stigne.
   Zato se baza puni UNUTAR onResponse, nikad odmah na klik.

REDOSLED (dijagram):

   klik na dugme
        |
        v
   pokreni GET (getPosts)           <- ovo se vrati ODMAH, podaci jos nisu tu
        |
        v  (par delica sekunde kasnije, u pozadini)
   onResponse se pozove             <- TEK OVDE imas listu
        |
        v
   uzmi listu = response.body()
        |
        v
   helper.sacuvajAko(lista, prag)   <- upis u bazu OVDE
        |
        v
   sve ostalo sto zavisi od baze    <- broj, prvi iz baze, itd. TAKODJE OVDE

SABLON (kopiraj i menjaj):

    private void dobaviPaSacuvaj() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();

                    // 1) upis u bazu
                    helper.sacuvajAko(lista, 5);

                    // 2) SVE sto zavisi od baze ide OVDE, posle upisa:
                    int n = helper.prebroj();
                    tvUkupanBrojPostova.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

A na dugme (u onCreate) zoves TU metodu:

    Button ucitajButton = findViewById(R.id.ucitajButton);
    ucitajButton.setOnClickListener(v -> {
        dobaviPaSacuvaj();
    });

CESTA GRESKA (koju smo imali):
   NE ovako:
       ucitajButton.setOnClickListener(v -> {
           dobaviPaSacuvaj();
           int n = helper.prebroj();              // GRESKA: baza je jos prazna ovde
           tvUkupanBrojPostova.setText("" + n);   // pokazace 0
       });
   dobaviPaSacuvaj samo POKRENE GET i odmah se vrati. prebroj bi se izvrsio pre nego
   sto podaci stignu. Zato broj MORA u onResponse (u samu metodu), ne posle poziva.

=============================================
PRAVILO 3 - SVEZA VREDNOST SE RACUNA U TRENUTKU DOGADJAJA
=============================================

Vrednost koja se menja (broj redova, tekst) mora da se racuna U LISTENERU, svaki put iznova.
NE racunaj je jednom u onCreate i cuvaj u promenljivu.

GRESKA (koju smo imali - uvek je pisalo 102):

    // u onCreate, JEDNOM:
    int n = helper.prebroj();
    CharSequence text = "ostalo je " + n + " postova";
    // ...
    // u else grani:
    Toast.makeText(this, text, Toast.LENGTH_SHORT).show();   // uvek stari broj

Problem: n i text su izracunati jednom, na pocetku. Kad kasnije odcekiras, prikazujes
stari text sa starim brojem. Ne menja se.

ISPRAVNO (racunaj u trenutku, u samoj grani):

    } else {
        helper.obrisiPrvi();
        int ostalo = helper.prebroj();                                   // racunaj SAD
        Toast.makeText(this, "Ostalo je " + ostalo + " postova",
                Toast.LENGTH_SHORT).show();
    }

Pravilo: sve sto treba da bude "trenutno tacno" racunaj tacno tamo gde se koristi.

=============================================
PRAVILO 4 - UHVATI POVRATNU VREDNOST METODE
=============================================

Ako metoda VRACA nesto (ima return), moras to da UHVATIS u promenljivu, pa da uradis nesto s tim.
Ako samo pozoves metodu, rezultat se baci i nista se ne desi.

GRESKA koju smo imali (post se vrati, ali se izgubi):

    helper.vratiPoRedu(2);          // vrati Post, ali ga niko ne hvata -> dzabe

ISPRAVNO (uhvati u promenljivu, pa koristi):

    Post treci = helper.vratiPoRedu(2);   // uhvati rezultat u promenljivu treci
    if (treci != null) {                  // zastita ako u bazi nema toliko redova
        tvDrugi.setText(treci.title);     // sad koristi (prikazi polje)
    }

Kako da znas da li metoda vraca nesto: pogledaj njen pocetak.
    - pocinje sa void (npr. public void obrisiPrvi())  -> NE vraca nista.
      Samo je pozoves:  helper.obrisiPrvi();
    - pocinje sa tipom (npr. public Post vratiPrvi(), public int prebroj())  -> VRACA taj tip.
      Moras da uhvatis:  Post p = helper.vratiPrvi();   ili   int n = helper.prebroj();

Sablon (zapamti):
    Tip ime = objekat.metoda(argumenti);
    npr:  Post prvi = helper.vratiPrvi();
          int broj = helper.prebroj();
          List<Post> svi = helper.vratiSve();
          Post treci = helper.vratiPoRedu(2);

Pravilo: void metode samo pozivas; metode koje vracaju vrednost moras da uhvatis u promenljivu.
Za objekte (Post, User...) uvek proveri if (promenljiva != null) pre koriscenja.

=============================================
PRAVILO 5 - KONSTRUKTORI MODELA (Gson + baza)
=============================================

Svaki model (Post, User, Todo...) treba da ima DVA konstruktora:

    public class Post {
        public int id;
        public String title;
        public int commentCount;

        public Post() {
        }

        public Post(String title, int commentCount) {
            this.title = title;
            this.commentCount = commentCount;
        }
    }

Zasto dva:
    - prazan Post() je OBAVEZAN za Gson (Retrofit ga koristi da napravi objekat iz JSON-a).
      Ako dodas konstruktor sa argumentima a NE dodas prazan, Java vise ne pravi prazan sama,
      pa Retrofit moze da pukne ili polja ostanu prazna.
    - Post(title, commentCount) sluzi da brzo napravis objekat iz baze u jednoj liniji.

Posledica na citanje iz baze (da bude svuda ISTO):
    Ako model IMA konstruktor sa poljima, citanje je u jednoj liniji:
        p = new Post(
                c.getString(c.getColumnIndexOrThrow(COL_TITLE)),
                c.getInt(c.getColumnIndexOrThrow(COL_COMMENT_COUNT)));
        p.id = c.getInt(c.getColumnIndexOrThrow(COL_ID));

    Ako model NEMA taj konstruktor, moras prazan pa punjenje polja:
        p = new Post();
        p.title = c.getString(c.getColumnIndexOrThrow(COL_TITLE));
        p.commentCount = c.getInt(c.getColumnIndexOrThrow(COL_COMMENT_COUNT));

Oba rade. Preporuka: dodaj konstruktor sa poljima svakom modelu, pa je citanje svuda isto
i mozes da kopiras metode iz jednog entiteta u drugi bez prepravke.

=============================================
PRAVILO 6 - KOLONE: DB_CREATE = UPIS = CITANJE
=============================================

Tri mesta moraju da se poklapaju. Ako se ne poklapaju, app puca.

1. DB_CREATE definise KOJE kolone tabela ima.
2. Upis (v.put) sme da puni SAMO kolone koje postoje u DB_CREATE.
3. Citanje (c.getString/getInt) sme da cita SAMO kolone koje postoje u DB_CREATE.

VAZNO: definisanje konstante NE pravi kolonu.

    public static final String COL_BODY = "body";   // ovo je samo IME, ne kolona

Kolona postoji SAMO ako je navedena u DB_CREATE:

    private static final String DB_CREATE = "create table " + TABLE + "("
            + COL_ID + " integer primary key autoincrement, "
            + COL_TITLE + " text, "
            + COL_COMMENT_COUNT + " integer"
            + ")";
    // ova tabela NEMA body, iako COL_BODY konstanta postoji

GRESKA koju smo imali:
    column 'body' does not exist. Available columns: [_id, title, comment_count]
   Uzrok: vratiPrvi je citao body (c.getString(... COL_BODY)), a body nije u DB_CREATE.
   Resenje: ili ne citaj body, ili ga dodaj u DB_CREATE I u upis.

ZAMKE u samom DB_CREATE tekstu (pazi):
   - razmak PRE tipa: mora " text", ne "text" (inace se spoji u "bodytext")
   - zarez izmedju kolona: svaka kolona sem poslednje mora imati zarez na kraju
   ispravno:
            + COL_TITLE + " text, "
            + COL_BODY + " text, "
            + COL_COMMENT_COUNT + " integer"

PROMENA TABELE POSLE PRVOG POKRETANJA:
   onCreate se poziva SAMO PRVI PUT (kad baza ne postoji). Ako kasnije menjas DB_CREATE
   (dodas/izbacis kolonu), stara tabela je i dalje na emulatoru.
   Resenje: deinstaliraj app sa emulatora (dugi klik na ikonicu > Uninstall) pa pokreni,
   ILI povecaj DB_VERSION (1 -> 2).

SAVET (da izbegnes ovu klasu gresaka): u model klasu i u DB_CREATE ubaci SVA polja iz JSON-a.
   Visak kolona ne smeta (Gson ignorise nekoriscene, baza cuva i nekoriscene). Ali ti nikad
   ne fali kolona kad ti zatreba.

=============================================
PRAVILO 7 - BRISANJE PRE UPISA (da se ne gomila)
=============================================

Ako pri svakom kliku ponovo dobavis i upises, a NE obrises staro, baza raste (51, 102, 153...).

GRESKA koju smo imali: broj se svaki klik povecavao.

Ako zadatak trazi "dobavi i upisi" (a ne "dodaj jos"), na pocetak metode upisa stavi brisanje:

    public void sacuvajAko(List<Post> lista, int prag) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);              // <- isprazni PRE upisa
        for (Post p : lista) {
            if (p.commentCount > prag) {
                ContentValues v = new ContentValues();
                v.put(COL_TITLE, p.title);
                v.put(COL_COMMENT_COUNT, p.commentCount);
                db.insert(TABLE, null, v);
            }
        }
        db.close();
    }

Kada NE brises: samo ako zadatak izricito kaze "dodaj" ili "svaki put dodaj jos".
Kada brises (najcesce): "dobavi i upisi u bazu", "sacuvaj u bazu" - podrazumeva svezu bazu.

=============================================
PRAVILO 8 - KAD APP PUKNE: LOGCAT (najkorisnija vestina)
=============================================

Kad te app izbaci, NE pogadjaj. Android Studio ti tacno kaze sta je.

Koraci:
   1. Dole u Android Studiju otvori tab Logcat.
   2. Kad app pukne, iskoci crveni blok. Trazi red: FATAL EXCEPTION: main.
   3. Ispod njega nadji red koji pocinje sa: Caused by:  (ili prvi red posle FATAL).
   4. Tu pise TIP greske i cesto tacno sta fali.
   5. Nadji red koji spominje TVOJ fajl: at com.example...MainActivity.java:39
      Broj 39 je linija u tvom kodu gde je puklo. Idi tamo.

Primer (nas stvaran):
   java.lang.IllegalArgumentException: column 'body' does not exist.
       Available columns: [_id, title, comment_count]
       at ...SQLiteHelper.vratiPrvi(SQLiteHelper.java:72)
   Cita se: puklo u vratiPrvi, linija 72, jer kolona body ne postoji. Resenje ocigledno.

Najcesci tipovi i sta znace:
   NullPointerException          -> nesto je null (cesto findViewById vratio null: pogresan id
                                    u xml, ili widget ne postoji). Vidi liniju, tamo je null.
   IllegalArgumentException:
       column X does not exist    -> citas kolonu koje nema u DB_CREATE (Pravilo 4).
   NumberFormatException          -> parseInt na necem sto nije broj (prazan EditText npr).
   NetworkOnMainThreadException   -> nisi koristio enqueue za Retrofit.

Pravilo: prvo procitaj Caused by, pa tek onda menjaj kod. 90 posto gresaka resis za minut.

=============================================
PRAVILO 9 - FORMAT KODA (da ne polomis zagrade)
=============================================

1. NIKAD ne lepi kod u jedan red. Zagrade i komentari se polome.
   LOSE (sve u jednom redu):
       cb.setOnCheckedChangeListener((b, isChecked) -> { if (isChecked) { f(); } else { // komentar } });
       (// komentar pojede zatvorene zagrade do kraja reda -> gomila gresaka)
   DOBRO (vise redova):
       cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
           if (isChecked) {
               f();
           } else {
               // komentar je sam u svom redu, ne smeta
           }
       });

2. Uputstvo NIJE kod. Kad u beleskama vidis "Import: ..." ili "GDE: ..." ili "MENJAS: ...",
   to je uputstvo TEBI, NE lepi to u editor. Importi idu na vrh fajla, iznad public class.

3. Granica onCreate. Metode idu ISPOD onCreate (posle njegove zatvorene }).
   Pazi da ti metoda ne upadne UNUTAR onCreate (tada "Modifier private not allowed here").
       protected void onCreate(...) {
           ...
       }   // <- onCreate se zatvara OVDE

       private void mojaMetoda() {   // <- metoda je IZVAN onCreate
           ...
       }

4. @SerializedName se crveni? Fali import u modelu:
       import com.google.gson.annotations.SerializedName;

=============================================
PRAVILO 10 - LENIENT GSON (malformed JSON)
=============================================

Neki endpointi na ovom mocku (npr. countries) vracaju "los" JSON: jednostruki navodnici i
kljucevi bez navodnika, npr:  {name: 'Afghanistan', code: 'AF'}
Standardni JSON trazi duple navodnike:  {"name": "Afghanistan", "code": "AF"}
Gson podrazumevano to ODBIJA, pa zahtev pada u onFailure sa greskom:
    Use JsonReader.setLenient(true) to accept malformed JSON

Resenje: u ClientUtils napravi lenient Gson i PROSLEDI ga konvertoru (create(gson), NE create()).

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

NAJCESCA GRESKA: napravis lenient gson gore, ali u konvertoru ostane create() prazno.
    Tada se lenient IGNORISE i i dalje puca. Mora create(gson) sa gson u zagradi.
Savet: koristi lenient ClientUtils UVEK (ne smeta uredan JSON), pa te countries nikad ne iznenadi.

=============================================
PRAVILO 11 - ENTITET BEZ ID (napravi svoj _id)
=============================================

Neki entiteti sa servera nemaju id (npr. countries: {name, code}, bez id).
Ako ti treba id u bazi (za "obrisi poslednji", "obrisi po id"), NE vezujes ga za server.
Napravis SVOJ _id u bazi kao autoincrement. Baza ga sama dodeljuje (1, 2, 3...) pri upisu.

U SQLiteHelper:

    public static final String COL_ID = "_id";

    private static final String DB_CREATE = "create table " + TABLE + "("
            + COL_ID + " integer primary key autoincrement, "
            + COL_NAZIV + " text, "
            + COL_CODE + " text"
            + ")";

Model (Country) i dalje NEMA id i ne treba mu. Baza svakom redu da svoj _id pri upisu.
"obrisi poslednji" onda radi preko _id (najveci _id = poslednji upisani), iako countries nema id.

Pravilo: _id u bazi je TVOJ, autoincrement, nezavisan od servera. Uvek ga imas ako ga stavis u DB_CREATE.

=============================================
BRZA CHECKLISTA PRE PREDAJE (prodji je)
=============================================

   [ ] Retrofit koji puni bazu: upis i sve sto zavisi od baze su U onResponse (ne na klik)
   [ ] Sveze vrednosti (broj, tekst) racunate u listeneru, ne u onCreate
   [ ] DB_CREATE, upis (v.put) i citanje (getString) koriste ISTE kolone
   [ ] sacuvaj metoda ima db.delete na pocetku ako zadatak ne trazi "dodaj jos"
   [ ] getColumnIndexOrThrow (ne getColumnIndex) da nema upozorenja
   [ ] INTERNET dozvola u Manifestu, Sync uradjen
   [ ] baseUrl zavrsava sa /, putanja u @GET bez /
   [ ] promenio tabelu? deinstaliraj app sa emulatora pre pokretanja
   [ ] kod nigde nije u jednom redu; importi na vrhu, ne u onCreate
