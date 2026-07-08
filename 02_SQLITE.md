# 06 SQLITE PROSIRENO - kompletne beleske za kolokvijum (SQLite, findViewById, API 30)

Beleske za popravni. Cilj: kad na kolokvijumu vidis bilo koju formulaciju zadatka sa bazom,
ovde nadjes skoro identican primer, prepises ga i samo zamenis nazive svojim.

Cist SQLite (bez Room). findViewById (bez ViewBinding). Java. API 30.
Paket u primerima je com.example.kolokvijum2 - zameni svojim.

============================================================
DEO 0 - KAKO DA KORISTIS OVE BELESKE
============================================================

Baza se pise na TRI mesta:

    1. Model klasa (npr. Kontinent.java)  -> opis jednog reda (jedno "sta cuvamo")
    2. SQLiteHelper.java                    -> tabela + SVE metode za rad sa bazom
    3. MainActivity.java                    -> tu POZIVAS metode helper-a (na klik, checkbox...)

Radni tok na kolokvijumu:
    1. Napravis Model + SQLiteHelper (DEO 2, uvek isto).
    2. Procitas sta zadatak trazi.
    3. U DEO 1 (mapa) nadjes tu formulaciju -> ona ti kaze koji scenario.
    4. Iz scenarija prekopiras metodu u helper i poziv u MainActivity.

Pravilo lokacije (vazno):
    Svaka metoda za bazu ide UNUTAR klase SQLiteHelper, ispod onUpgrade, iznad poslednje } klase.
    Sve metode mogu stajati jedna ispod druge. Nista se ne sudara.
    Poziv (helper.dodaj(...)) ide u MainActivity, u onClick dugmeta ili onCheckedChanged checkboxa.

============================================================
DEO 0b - KONCEPT: sta je to sto ti zapravo menjas (procitaj polako)
============================================================

Ovo je najvaznije da razumes, jer onda sve ostalo lako menjas.

BAZA je kao Excel tabela sacuvana na telefonu.
    TABELA = jedan list u Excelu (npr. tabela KONTINENTI).
    RED (row) = jedan unos, jedan kontinent (npr. Azija). U bazi se zove i "red" ili "zapis".
    KOLONA (column) = jedno svojstvo (npr. naziv, populacija). Sve kolone zajedno cine jedan red.
    _id = posebna kolona koju baza sama popunjava brojevima 1, 2, 3... (jedinstven broj reda).

MODEL KLASA je Java opis jednog reda.
    Svako svojstvo (kolona) postaje jedno POLJE u klasi.
    Primer: kontinent ima naziv i populaciju -> klasa Kontinent ima polja name i population.
    Model je samo "kutija" za podatke, nema logiku.

Veza (zapamti ovaj lanac):
    svojstvo entiteta  ->  polje u modelu  ->  kolona u tabeli
    npr:  populacija    ->  long population ->  kolona "population"

STA JE TO STO MENJAS na kolokvijumu:
    Menjas ENTITET (sta cuvas) i njegova SVOJSTVA. Sve ostalo (struktura koda) je isto.
    Ako zadatak trazi kontinente -> model Kontinent, kolone naziv/populacija.
    Ako trazi proizvode -> model Proizvod, kolone title/description.
    Ako trazi postove -> model Post, kolone title/body.
    Znaci uvek se menjaju iste tri stvari: ime modela, imena polja, imena kolona.

Ovaj mock (beeceptor) ima gotove entitete koje mozes dobiti sa interneta:
    posts, comments, companies, users, roles, todos, quotes, countries, continents.
    Za svaki od njih pravis model sa poljima koja odgovaraju tome (vidi Retrofit fajl za polja).
    U BAZI onda cuvas onaj entitet koji zadatak trazi.

VAZNA razlika (bitna kad podaci dolaze sa interneta):
    - Ime KOLONE u bazi biras slobodno (moze "naziv", moze "name", svejedno).
    - Ime POLJA u modelu, AKO podaci dolaze sa interneta preko Retrofita, MORA da bude
      identicno kljucu u JSON-u (jer Gson spaja po imenu). Vidi Retrofit fajl.
    - Ako je baza cisto lokalna (ti sam ubacujes), imena polja biras slobodno.

============================================================
LEGENDA - STA MENJAS (vazi za SVE scenarije; procitaj jednom)
============================================================

U primerima koristim tabelu KONTINENTI, model Kontinent i kolone naziv i populacija.
To je samo primer da kod bude konkretan. Menjas ovako:

    Kod mene pise            Sta menjas                        Sta je to
    -----------------------------------------------------------------------------------
    TABLE ("KONTINENTI")     ime tvoje tabele                  naziv Excel-lista
    COL_NAZIV ("naziv")      tvoja tekstualna kolona           svojstvo tipa tekst
    COL_POPULACIJA           tvoja brojcana kolona             svojstvo tipa broj
    Kontinent                tvoj model (klasa)                opis jednog reda
    k.naziv, k.populacija    polja tvog modela                 vrednosti tog reda
    getString(...)           koristis ako je kolona TEKST      cita tekst iz kolone
    getLong / getInt(...)    koristis ako je kolona BROJ       cita broj iz kolone

Zlatno pravilo: kad vidis rec "kontinent", "naziv" ili "populacija" u kodu,
to je mesto koje zamenjujes svojim. Redosled linija ostaje isti.

============================================================
DEO 1 - MAPA: kad vidis OVU formulaciju, idi na OVAJ scenario
============================================================

"ubaci / dodaj u bazu"                                 -> S1 ili S2
"prikazi sve / ispisi sve iz baze"                    -> S3 (lista) ili S16 (u TextView)
"ukupan broj / koliko ima"                            -> S4
"ako je baza prazna ..."                              -> S5 (+ DEO 4 notifikacija)
"obrisi sve"                                          -> S6
"obrisi po id"                                        -> S7
"obrisi PRVI red / prvi post"                         -> S8
"obrisi POSLEDNJI"                                    -> S9
"broj drzava TRECEG kontinenta iz baze"               -> S10 (treci = index 2)
"izmeni / azuriraj red"                               -> S11
"nadji po nazivu"                                     -> S12
"dobavi sve i SACUVAJ u bazu (bez filtera)"           -> S13
"sacuvaj one sa populacijom > prag"                   -> S14
"koliko ima preko praga"                              -> S15
"obrisi poslednji i prikazi koliko ostalo"            -> S9 + S4
"sa najvecom populacijom"                             -> S17
"prikazi sortirano"                                   -> S18
"svaki naredni put kad se cekira ..."                 -> S19 (brojac)
"promenio tabelu a puca / no such column"             -> S20
"ContentProvider / standardizovan pristup"            -> S21
"ime prvog kontakta"                                  -> S22
"PRVI post u tabeli (ne sa id=1)"                     -> S23
"da li postoji red sa nazivom X"                      -> S24
"obrisi po nazivu"                                    -> S25
"vrati sve preko praga (kao lista)"                   -> S26
"vrati samo imena / jednu kolonu"                     -> S27
"zbir / prosek kolone"                                -> S28
"POSLEDNJI ubaceni (najveci id)"                      -> S29
"tabela sa vise kolona (3+)"                          -> S30
"neki specifican SQL / SELECT"                        -> S31
"prvih N redova"                                      -> S32

============================================================
DEO 2 - FIKSNI DEO (napravi ga UVEK prvo)
============================================================

------------------------------------------------------------
2a - Model klasa Kontinent
------------------------------------------------------------
GDE: novi fajl. Desni klik na paket > New > Java Class > ime: Kontinent

    package com.example.kolokvijum2;

    public class Kontinent {
        public int id;
        public String naziv;
        public long populacija;

        // prazan konstruktor - OBAVEZAN ako model puni Gson (Retrofit)
        public Kontinent() {
        }

        // konstruktor sa poljima - za brzo pravljenje iz baze
        public Kontinent(String naziv, long populacija) {
            this.naziv = naziv;
            this.populacija = populacija;
        }
    }

Detaljno objasnjenje:
    Model je kutija za jedan red. public polja da im pristupas preko tacke (k.naziv), bez get/set.
    Dva konstruktora (vidi 00 PRAVILA, Pravilo 5): prazan Kontinent() je obavezan za Gson,
    a Kontinent(naziv, populacija) sluzi za brzo pravljenje objekta iz baze u jednoj liniji.
    id ne ide u konstruktor jer ga baza sama dodeljuje (autoincrement). Postavljamo ga pri citanju.
    populacija je long jer populacija kontinenta prelazi 2.1 milijarde, a int ne moze toliko.
    this.naziv = naziv znaci "polje naziv ovog objekta postavi na vrednost koja je stigla".

MENJAS:
    Kontinent            -> ime tvog entiteta (sta je to: naziv "vrste stvari" koju cuvas)
    naziv                -> tvoja tekst kolona (sta je to: svojstvo koje je tekst, npr title)
    populacija (long)    -> tvoja broj kolona (sta je to: svojstvo koje je broj; long ako je veliki)
    Ako imas jos svojstava, dodaj jos polja i prosiri konstruktor.
    Primer za proizvod:
        public class Proizvod {
            public int id;
            public String title;
            public String description;
            public Proizvod(String title, String description) {
                this.title = title;
                this.description = description;
            }
        }

------------------------------------------------------------
2b - SQLiteHelper (tabela + kasnije sve metode)
------------------------------------------------------------
GDE: novi fajl. Desni klik na paket > New > Java Class > ime: SQLiteHelper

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
        public static final String COL_NAZIV = "naziv";
        public static final String COL_POPULACIJA = "populacija";

        private static final String DB_NAME = "kolokvijum.db";
        private static final int DB_VERSION = 1;

        private static final String DB_CREATE = "create table " + TABLE + "("
                + COL_ID + " integer primary key autoincrement, "
                + COL_NAZIV + " text, "
                + COL_POPULACIJA + " integer"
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

        // ---- OVDE dodajes metode iz scenarija (S1, S2, ...) ----

    }

Detaljno objasnjenje (red po red):
    extends SQLiteOpenHelper - nasledjujemo gotovu Android klasu za bazu.
    TABLE, COL_* su KONSTANTE (imena tabele i kolona). Drzimo ih da ne kucamo string rucno i ne gresimo.
    COL_ID = "_id" - standardno ime prve kolone. Ne menjaj.
    DB_CREATE je SQL tekst koji kad se sve spoji glasi:
        create table KONTINENTI(_id integer primary key autoincrement, naziv text, populacija integer)
        "integer primary key autoincrement" = _id sam raste; "text" = tekst; "integer" = ceo broj.
    Konstruktor prosledjuje ime baze i verziju roditelju (super).
    onCreate se poziva SAMO PRVI PUT i pravi tabelu.
    onUpgrade se poziva kad povecas DB_VERSION - obrise staru i napravi novu (vidi S20).

MENJAS:
    "KONTINENTI"                  -> ime tvoje tabele (sta je to: naziv lista sa podacima)
    COL_NAZIV = "naziv"           -> tvoja tekst kolona (npr COL_TITLE = "title")
    COL_POPULACIJA = "populacija" -> tvoja broj kolona (npr COL_CENA = "cena")
    U DB_CREATE tip: "text" za tekst, "integer" za broj. Uskladi sa kolonama.
    COL_ID = "_id"                -> NE menjaj

------------------------------------------------------------
2c - MainActivity osnova
------------------------------------------------------------
GDE: MainActivity.java. Zameni sadrzaj klase ovim, pa dodaj widgete koje zadatak trazi.

    package com.example.kolokvijum2;

    import android.os.Bundle;
    import androidx.appcompat.app.AppCompatActivity;

    public class MainActivity extends AppCompatActivity {

        private SQLiteHelper helper;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            helper = new SQLiteHelper(this);

            // odavde zoves metode helper-a
        }
    }

Detaljno objasnjenje:
    private SQLiteHelper helper; je POLJE klase (stoji iznad onCreate) da ga vide sve metode.
    helper = new SQLiteHelper(this); pravi helper JEDNOM u onCreate. this = trenutna aktivnost.
    Iz bilo kog listenera onda samo zoves helper.nekaMetoda(...). Baza se otvara unutar metoda helper-a.

MENJAS:
    Skoro nista. Samo dodajes findViewById za widgete i njihove listenere.

Obrazac poziva iz dugmeta:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> { helper.dodaj("Azija", 4700000000L); });

Obrazac poziva iz checkboxa:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) { /* cekiran */ } else { /* odcekiran */ }
    });

Napomena: veliki broj u Java kodu ima L na kraju (4700000000L) jer je long. U bazi to nije potrebno.

============================================================
DEO 3 - SCENARIJI (svaki: sta trazi, GDE, kod, objasnjenje, MENJAS)
============================================================

Sve metode ispod idu UNUTAR SQLiteHelper (ispod onUpgrade, iznad poslednje } klase).

------------------------------------------------------------
S1 - Dodaj jedan red (naziv + populacija)
------------------------------------------------------------
Trazi se: "ubaci kontinent u bazu", "dodaj red".

    public void dodaj(String naziv, long populacija) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_NAZIV, naziv);
        v.put(COL_POPULACIJA, populacija);
        db.insert(TABLE, null, v);
        db.close();
    }

Poziv u MainActivity: helper.dodaj("Azija", 4700000000L);

Detaljno objasnjenje (red po red):
    getWritableDatabase() otvara bazu za PISANJE.
    ContentValues v je "paket" u koji pakujemo podatke za jedan red.
    v.put(COL_NAZIV, naziv) stavlja: u kolonu naziv ide vrednost promenljive naziv.
    db.insert(TABLE, null, v) ubaci taj paket kao nov red. Drugi argument je uvek null.
    db.close() zatvara bazu na kraju.

MENJAS:
    COL_NAZIV, COL_POPULACIJA -> tvoje kolone
    argumente (String naziv, long populacija) -> tip i ime tvojih kolona
    "Azija", broj u pozivu -> stvarne vrednosti
    (sta je to: svaki v.put je jedno svojstvo koje upisujes; koliko kolona, toliko v.put linija)

------------------------------------------------------------
S2 - Dodaj red iz objekta modela
------------------------------------------------------------
Trazi se: kao S1, ali kad vec imas objekat Kontinent (npr. sa interneta).

    public void dodaj(Kontinent k) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_NAZIV, k.naziv);
        v.put(COL_POPULACIJA, k.populacija);
        db.insert(TABLE, null, v);
        db.close();
    }

Poziv: Kontinent k = new Kontinent("Evropa", 750000000L); helper.dodaj(k);

Detaljno objasnjenje:
    Isto kao S1, samo vrednosti citas iz objekta (k.naziv) umesto iz odvojenih argumenata.
    k je objekat tipa Kontinent koji prosledis. Tacka (k.naziv) uzima polje naziv iz njega.
    Java dozvoljava dve metode istog imena "dodaj" ako imaju razlicite argumente (overload) - zato S1 i S2 mogu zajedno.

MENJAS:
    Kontinent k -> tvoj model (Proizvod p...)
    k.naziv, k.populacija -> polja tvog modela (p.title...)
    COL_* -> tvoje kolone
    (sta je to: ovde spajas polje modela sa kolonom baze; k.naziv (polje) ide u COL_NAZIV (kolona))

------------------------------------------------------------
S3 - Vrati SVE redove kao listu (NAJVAZNIJI obrazac)
------------------------------------------------------------
Trazi se: "prikazi sve", "dobavi sve iz baze".

    public List<Kontinent> vratiSve() {
        List<Kontinent> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        if (c.moveToFirst()) {
            do {
                Kontinent k = new Kontinent(
                        c.getString(c.getColumnIndex(COL_NAZIV)),
                        c.getLong(c.getColumnIndex(COL_POPULACIJA)));
                k.id = c.getInt(c.getColumnIndex(COL_ID));
                lista.add(k);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

Poziv:
    List<Kontinent> sve = helper.vratiSve();
    for (Kontinent k : sve) { Log.i("BAZA", k.naziv + " - " + k.populacija); }

Detaljno objasnjenje (uci napamet):
    List<Kontinent> lista = new ArrayList<>() - prazna lista u koju cemo ubacivati redove.
    getReadableDatabase() - baza za CITANJE.
    db.query(TABLE, null, null, null, null, null, null) - trazi redove, vraca Cursor. 6 null = sve kolone, bez uslova, bez sortiranja.
    Cursor c je pokazivac na jedan red. Krecemo se:
        c.moveToFirst() - stane na prvi red; false ako je prazno (preskoci petlju).
        do { ... } while (c.moveToNext()) - uradi telo pa predji na sledeci red, dok ih ima.
    c.getColumnIndex(COL_NAZIV) - redni broj kolone naziv; c.getString(taj broj) - procita tekst.
    k.id = c.getInt(...) - dodatno upise _id iz baze u objekat.
    lista.add(k) - doda objekat u listu. c.close()/db.close() na kraju. return lista - vrati je.

MENJAS:
    Kontinent, COL_NAZIV, COL_POPULACIJA -> tvoj model i kolone
    getString / getLong -> po tipu kolone (tekst -> getString, broj -> getLong/getInt)
    (sta je to: petlja pretvara SVAKI red baze u JEDAN objekat modela; koliko kolona citas, toliko getString/getLong)

------------------------------------------------------------
S4 - Prebroj redove
------------------------------------------------------------
Trazi se: "koliko ima u bazi", "ukupan broj".

    public int prebroj() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        int broj = c.getCount();
        c.close();
        db.close();
        return broj;
    }

Poziv: int n = helper.prebroj();

Detaljno objasnjenje:
    Sedam argumenata query metode: (1) tabela, (2) kolone (null=sve), (3) uslov WHERE (null=bez),
    (4) vrednosti za uslov, (5) groupBy, (6) having, (7) orderBy. Kad ti nesto ne treba - null.
    c.getCount() vrati broj redova. Ne prolazis kroz redove.

MENJAS:
    Nista (TABLE je preko konstante). (sta je to: getCount je ugradjeno prebrojavanje redova)

------------------------------------------------------------
S5 - Da li je baza prazna
------------------------------------------------------------
Trazi se: "ako je baza prazna ...".

    public boolean jePrazna() {
        return prebroj() == 0;
    }

Poziv: if (helper.jePrazna()) { ... }

Detaljno objasnjenje:
    Iskoristi prebroj() (S4) i uporedi sa 0. Ako je 0 redova -> true.

MENJAS:
    Nista. Uslov: da imas metodu prebroj().

------------------------------------------------------------
S6 - Obrisi SVE
------------------------------------------------------------
Trazi se: "obrisi sve", "isprazni bazu".

    public void obrisiSve() {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        db.close();
    }

Poziv: helper.obrisiSve();

Detaljno objasnjenje:
    db.delete(TABLE, uslov, vrednosti). Uslov null = obrisi SVE redove. Tabela ostaje, redovi se prazne.

MENJAS:
    Nista.

------------------------------------------------------------
S7 - Obrisi po id
------------------------------------------------------------
Trazi se: "obrisi red sa datim id".

    public void obrisiPoId(int id) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, COL_ID + "=" + id, null);
        db.close();
    }

Poziv: helper.obrisiPoId(3);

Detaljno objasnjenje:
    Drugi argument je USLOV. COL_ID + "=" + id daje tekst "_id=3" -> obrisi red gde je _id=3.

MENJAS:
    3 u pozivu -> id za brisanje. (sta je to: uslov bira KOJI red; menjas kolonu/vrednost uslova)

------------------------------------------------------------
S8 - Obrisi PRVI red
------------------------------------------------------------
Trazi se: "obrisi prvi red / prvi post".

    public void obrisiPrvi() {
        SQLiteDatabase db = getWritableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        if (c.moveToFirst()) {
            int id = c.getInt(c.getColumnIndex(COL_ID));
            db.delete(TABLE, COL_ID + "=" + id, null);
        }
        c.close();
        db.close();
    }

Poziv: helper.obrisiPrvi();

Detaljno objasnjenje:
    Sedmi argument je sortiranje: COL_ID + " ASC" (po _id rastuce, najmanji prvi).
    Osmi argument "1" je LIMIT (uzmi samo 1). Ta verzija query ima 8 argumenata.
    Dobijes prvi red, procitas mu _id, obrises po tom _id.

MENJAS:
    Nista sustinski (radi preko _id).

------------------------------------------------------------
S9 - Obrisi POSLEDNJI (+ koliko ostalo)
------------------------------------------------------------
Trazi se: "obrisi poslednji i prikazi koliko ostalo".

    public void obrisiPoslednji() {
        SQLiteDatabase db = getWritableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " DESC", "1");
        if (c.moveToFirst()) {
            int id = c.getInt(c.getColumnIndex(COL_ID));
            db.delete(TABLE, COL_ID + "=" + id, null);
        }
        c.close();
        db.close();
    }

Poziv:
    helper.obrisiPoslednji();
    int ostalo = helper.prebroj();
    Toast.makeText(this, "Ostalo: " + ostalo, Toast.LENGTH_SHORT).show();

Detaljno objasnjenje:
    Kao S8, samo "DESC" (opadajuce) da najveci _id (poslednji ubaceni) bude prvi u Cursoru.
    Za "koliko ostalo" pozovi prebroj() posle brisanja.

MENJAS:
    Razlika od S8: samo "ASC" -> "DESC". Tekst Toast-a po zelji.

------------------------------------------------------------
S10 - Uzmi N-ti red (TRECI) i procitaj vrednost
------------------------------------------------------------
Trazi se: "broj drzava TRECEG kontinenta iz baze". Treci = index 2.

    public Kontinent vratiPoRedu(int index) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC");
        Kontinent k = null;
        if (c.moveToPosition(index)) {
            k = new Kontinent(
                    c.getString(c.getColumnIndex(COL_NAZIV)),
                    c.getLong(c.getColumnIndex(COL_POPULACIJA)));
            k.id = c.getInt(c.getColumnIndex(COL_ID));
        }
        c.close();
        db.close();
        return k;
    }

Poziv:
    Kontinent treci = helper.vratiPoRedu(2);
    if (treci != null) { tv.setText(String.valueOf(treci.populacija)); }

Detaljno objasnjenje:
    c.moveToPosition(index) skoci na red sa tim indeksom. Index 2 = treci red (0 prvi, 1 drugi, 2 treci).
        Vraca false ako toliko redova nema, zato proveravamo (k != null).
    String.valueOf(broj) pretvara broj u tekst za setText.

MENJAS:
    2 u pozivu -> koji red (prvi=0, drugi=1, treci=2...)
    treci.populacija -> polje koje trazis
    Ako je "broj drzava", dodaj kolonu broj_drzava (vidi S30) pa citaj nju.
    (sta je to: index je pozicija reda; menjas ga po tome koji red zadatak trazi)

------------------------------------------------------------
S11 - Izmeni (update) po id
------------------------------------------------------------
Trazi se: "izmeni / azuriraj red".

    public void izmeni(int id, String naziv, long populacija) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_NAZIV, naziv);
        v.put(COL_POPULACIJA, populacija);
        db.update(TABLE, v, COL_ID + "=" + id, null);
        db.close();
    }

Poziv: helper.izmeni(2, "Azija", 4800000000L);

Detaljno objasnjenje:
    Isto pakovanje kao upis. db.update(tabela, noveVrednosti, uslov, null). Uslov "_id=2" bira red.
    Kolone koje stavis u v se menjaju; ostale ostaju.

MENJAS:
    COL_*, argumente -> tvoje kolone; 2 u pozivu -> id reda; ostalo -> nove vrednosti

------------------------------------------------------------
S12 - Nadji po nazivu (uslov WHERE sa ?)
------------------------------------------------------------
Trazi se: "nadji po imenu".

    public Kontinent nadjiPoNazivu(String naziv) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, COL_NAZIV + "=?",
                new String[]{naziv}, null, null, null);
        Kontinent k = null;
        if (c.moveToFirst()) {
            k = new Kontinent(
                    c.getString(c.getColumnIndex(COL_NAZIV)),
                    c.getLong(c.getColumnIndex(COL_POPULACIJA)));
            k.id = c.getInt(c.getColumnIndex(COL_ID));
        }
        c.close();
        db.close();
        return k;
    }

Poziv: Kontinent k = helper.nadjiPoNazivu("Azija");

Detaljno objasnjenje:
    Treci argument je uslov COL_NAZIV + "=?" (gde je naziv jednak necemu).
    Cetvrti new String[]{naziv} popunjava taj "?". Taj nacin je bezbedniji od lepljenja teksta.

MENJAS:
    COL_NAZIV -> kolona po kojoj trazis; "Azija" u pozivu -> trazena vrednost

------------------------------------------------------------
S13 - Sacuvaj CELU listu (bez filtera, bez duplikata)
------------------------------------------------------------
Trazi se: "dobavi sve i sacuvaj u bazu".

    public void sacuvajListu(List<Kontinent> lista) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Kontinent k : lista) {
            ContentValues v = new ContentValues();
            v.put(COL_NAZIV, k.naziv);
            v.put(COL_POPULACIJA, k.populacija);
            db.insert(TABLE, null, v);
        }
        db.close();
    }

Poziv (u onResponse Retrofita): helper.sacuvajListu(listaSaInterneta);

Detaljno objasnjenje:
    db.delete(TABLE, null, null) prvo isprazni tabelu (da se ne gomilaju duplikati). Ako ne zelis - izbaci tu liniju.
    for petlja prolazi kroz svaki element i ubacuje ga (kao S1, u petlji).

MENJAS:
    Kontinent, k.naziv, k.populacija, COL_* -> tvoj model, polja, kolone
    Ako ne treba brisanje starih -> obrisi db.delete liniju

------------------------------------------------------------
S14 - Sacuvaj SAMO one preko praga (filter)
------------------------------------------------------------
Trazi se: "sacuvaj one sa populacijom > 10000".

    public void sacuvajAko(List<Kontinent> lista, long prag) {
        SQLiteDatabase db = getWritableDatabase();
        for (Kontinent k : lista) {
            if (k.populacija > prag) {
                ContentValues v = new ContentValues();
                v.put(COL_NAZIV, k.naziv);
                v.put(COL_POPULACIJA, k.populacija);
                db.insert(TABLE, null, v);
            }
        }
        db.close();
    }

Poziv: helper.sacuvajAko(listaSaInterneta, 10000);

Detaljno objasnjenje:
    Kao S13, ali if (k.populacija > prag) ubacuje samo one koji prolaze. prag prosledis pri pozivu.

MENJAS:
    k.populacija -> polje po kojem filtriras; znak > -> <, >=, ==; 10000 -> prag iz zadatka

------------------------------------------------------------
S15 - Prebroj preko praga
------------------------------------------------------------
Trazi se: "koliko ima preko praga".

    public int prebrojPreko(long prag) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, COL_POPULACIJA + ">?",
                new String[]{String.valueOf(prag)}, null, null, null);
        int broj = c.getCount();
        c.close();
        db.close();
        return broj;
    }

Poziv: int n = helper.prebrojPreko(1000000);

Detaljno objasnjenje:
    Kao S4, ali sa uslovom COL_POPULACIJA + ">?". "?" se popuni sa String.valueOf(prag) (broj kao tekst).

MENJAS:
    COL_POPULACIJA -> kolona; > -> po zadatku; 1000000 -> prag

------------------------------------------------------------
S16 - Vrati sve kao TEKST (za TextView)
------------------------------------------------------------
Trazi se: "ispisi sve u TextView".

    public String vratiSveKaoTekst() {
        StringBuilder sb = new StringBuilder();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        if (c.moveToFirst()) {
            do {
                sb.append(c.getString(c.getColumnIndex(COL_NAZIV)));
                sb.append(" - ");
                sb.append(c.getLong(c.getColumnIndex(COL_POPULACIJA)));
                sb.append("\n");
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return sb.toString();
    }

Poziv: tvLista.setText(helper.vratiSveKaoTekst());

Detaljno objasnjenje:
    Isti Cursor obrazac kao S3, ali umesto liste pravimo jedan tekst.
    StringBuilder sb je rastuci tekst; sb.append dodaje na kraj. "\n" prelazi u novi red.

MENJAS:
    COL_* -> kolone koje prikazujes; " - ", "\n" -> format po zelji

------------------------------------------------------------
S17 - Red sa najvecom vrednoscu
------------------------------------------------------------
Trazi se: "sa najvecom populacijom".

    public Kontinent najveci() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_POPULACIJA + " DESC", "1");
        Kontinent k = null;
        if (c.moveToFirst()) {
            k = new Kontinent(
                    c.getString(c.getColumnIndex(COL_NAZIV)),
                    c.getLong(c.getColumnIndex(COL_POPULACIJA)));
            k.id = c.getInt(c.getColumnIndex(COL_ID));
        }
        c.close();
        db.close();
        return k;
    }

Poziv: Kontinent max = helper.najveci();

Detaljno objasnjenje:
    Sortiramo po populaciji OPADAJUCE (DESC) i uzmemo prvi red (LIMIT "1") -> najveci.

MENJAS:
    COL_POPULACIJA -> kolona; "DESC" -> "ASC" za najmanju

------------------------------------------------------------
S18 - Vrati sve sortirano po nazivu
------------------------------------------------------------
Trazi se: "prikazi sortirano".

    public List<Kontinent> vratiSveSortirano() {
        List<Kontinent> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_NAZIV + " ASC");
        if (c.moveToFirst()) {
            do {
                Kontinent k = new Kontinent(
                        c.getString(c.getColumnIndex(COL_NAZIV)),
                        c.getLong(c.getColumnIndex(COL_POPULACIJA)));
                k.id = c.getInt(c.getColumnIndex(COL_ID));
                lista.add(k);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

Poziv: List<Kontinent> s = helper.vratiSveSortirano();

Detaljno objasnjenje:
    Identicno S3, jedina razlika je sedmi argument: COL_NAZIV + " ASC" (sortiraj po nazivu rastuce).

MENJAS:
    COL_NAZIV -> kolona sortiranja; "ASC" -> "DESC" obrnuto; ili COL_POPULACIJA po broju

------------------------------------------------------------
S19 - "Svaki naredni put kad se cekira" (brojac)
------------------------------------------------------------
Trazi se: "svaki naredni put kad se cekira, uradi X".

GDE: polje ide UNUTAR MainActivity, iznad onCreate, pored helper.

    private int brojacCekiranja = 0;

Poziv (u onCheckedChanged drugog checkboxa):

    cbDrugi.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojacCekiranja++;
            helper.obrisiPoslednji();
            int ostalo = helper.prebroj();
            Toast.makeText(this, "Obrisano " + brojacCekiranja + " puta, ostalo: " + ostalo,
                    Toast.LENGTH_SHORT).show();
        }
    });

Detaljno objasnjenje:
    brojacCekiranja je int polje klase, pocinje od 0. brojacCekiranja++ ga poveca za 1 pri svakom cekiranju.
    Ako PRVI put jedna stvar a "svaki naredni" druga:
        if (brojacCekiranja == 0) { prvaAkcija(); } else { drugaAkcija(); }  pa brojacCekiranja++;

MENJAS:
    telo if-a -> akcija iz zadatka; cbDrugi -> id tvog checkboxa

------------------------------------------------------------
S20 - Promenio tabelu a app puca (no such column)
------------------------------------------------------------
Zamka, ne zadatak. Ako promenis kolonu a baza vec postoji -> "no such column".

    Resenje 1: povecaj DB_VERSION (1 -> 2). Nadji red private static final int DB_VERSION = 1;
    Resenje 2: deinstaliraj app sa emulatora, pa pokreni ponovo.

Detaljno objasnjenje:
    Baza se pravi samo prvi put (onCreate). Ako kasnije menjas strukturu, stara tabela je i dalje na uredjaju.
    Povecanje verzije okine onUpgrade (obrise + napravi novu). Brisanje app-a isto resi.

MENJAS:
    Samo broj DB_VERSION.

------------------------------------------------------------
S21 - Pun ContentProvider (samo ako se EKSPLICITNO trazi)
------------------------------------------------------------
Trazi se: "koristiti ContentProvider". Inace koristi obican helper (brze).

KORAK A - klasa DBContentProvider (novi fajl):

    package com.example.kolokvijum2;

    import android.content.ContentProvider;
    import android.content.ContentValues;
    import android.content.UriMatcher;
    import android.database.Cursor;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteQueryBuilder;
    import android.net.Uri;

    public class DBContentProvider extends ContentProvider {

        private SQLiteHelper database;
        private static final int SVI = 10;
        private static final int JEDAN_ID = 20;
        private static final String AUTHORITY = "com.example.kolokvijum2";
        private static final String PATH = "kontinenti";
        public static final Uri CONTENT_URI = Uri.parse("content://" + AUTHORITY + "/" + PATH);

        private static final UriMatcher sURIMatcher = new UriMatcher(UriMatcher.NO_MATCH);
        static {
            sURIMatcher.addURI(AUTHORITY, PATH, SVI);
            sURIMatcher.addURI(AUTHORITY, PATH + "/#", JEDAN_ID);
        }

        @Override
        public boolean onCreate() {
            database = new SQLiteHelper(getContext());
            return true;
        }

        @Override
        public Uri insert(Uri uri, ContentValues values) {
            SQLiteDatabase db = database.getWritableDatabase();
            long id = db.insert(SQLiteHelper.TABLE, null, values);
            getContext().getContentResolver().notifyChange(uri, null);
            return Uri.parse(PATH + "/" + id);
        }

        @Override
        public Cursor query(Uri uri, String[] projection, String selection,
                            String[] selectionArgs, String sortOrder) {
            SQLiteQueryBuilder qb = new SQLiteQueryBuilder();
            qb.setTables(SQLiteHelper.TABLE);
            if (sURIMatcher.match(uri) == JEDAN_ID) {
                qb.appendWhere(SQLiteHelper.COL_ID + "=" + uri.getLastPathSegment());
            }
            SQLiteDatabase db = database.getWritableDatabase();
            Cursor c = qb.query(db, projection, selection, selectionArgs, null, null, sortOrder);
            c.setNotificationUri(getContext().getContentResolver(), uri);
            return c;
        }

        @Override
        public int update(Uri uri, ContentValues values, String selection, String[] selectionArgs) {
            SQLiteDatabase db = database.getWritableDatabase();
            int rows = db.update(SQLiteHelper.TABLE, values, selection, selectionArgs);
            getContext().getContentResolver().notifyChange(uri, null);
            return rows;
        }

        @Override
        public int delete(Uri uri, String selection, String[] selectionArgs) {
            SQLiteDatabase db = database.getWritableDatabase();
            int rows = db.delete(SQLiteHelper.TABLE, selection, selectionArgs);
            getContext().getContentResolver().notifyChange(uri, null);
            return rows;
        }

        @Override
        public String getType(Uri uri) { return null; }
    }

KORAK B - Manifest, UNUTAR <application>, pored <activity>:

    <provider
        android:name=".DBContentProvider"
        android:authorities="com.example.kolokvijum2"
        android:exported="false" />

KORAK C - poziv u MainActivity:

    ContentValues v = new ContentValues();
    v.put(SQLiteHelper.COL_NAZIV, "Azija");
    v.put(SQLiteHelper.COL_POPULACIJA, 4700000000L);
    getContentResolver().insert(DBContentProvider.CONTENT_URI, v);

    Cursor c = getContentResolver().query(DBContentProvider.CONTENT_URI, null, null, null, null);
    if (c != null && c.moveToFirst()) {
        do { Log.i("BAZA", c.getString(c.getColumnIndex(SQLiteHelper.COL_NAZIV))); }
        while (c.moveToNext());
        c.close();
    }

Detaljno objasnjenje:
    Tok: MainActivity -> ContentResolver -> DBContentProvider -> SQLite. Sve preko CONTENT_URI.
    UriMatcher razlikuje celu tabelu (SVI) od jednog reda (JEDAN_ID). notifyChange javi promenu.

MENJAS:
    AUTHORITY -> tvoj paket (isti u Manifestu); PATH -> ime putanje; COL_* -> tvoje kolone

------------------------------------------------------------
S22 - Ime prvog kontakta (sistemski provider)
------------------------------------------------------------
Trazi se: "ime prvog kontakta iz Contacts".

Manifest (iznad <application>): <uses-permission android:name="android.permission.READ_CONTACTS" />

    // u onCreate:
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.READ_CONTACTS)
            != PackageManager.PERMISSION_GRANTED) {
        ActivityCompat.requestPermissions(this,
                new String[]{Manifest.permission.READ_CONTACTS}, 1);
    } else { ucitajPrviKontakt(); }

    // metoda ispod onCreate:
    private void ucitajPrviKontakt() {
        Cursor c = getContentResolver().query(
                ContactsContract.CommonDataKinds.Phone.CONTENT_URI, null, null, null, null);
        if (c != null && c.moveToFirst()) {
            int idx = c.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME);
            tvKontakt.setText("Prvi: " + c.getString(idx));
        }
        if (c != null) c.close();
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (requestCode == 1 && grantResults.length > 0
                && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            ucitajPrviKontakt();
        }
    }

Importi: android.Manifest; android.content.pm.PackageManager; android.database.Cursor;
android.provider.ContactsContract; androidx.core.app.ActivityCompat; androidx.core.content.ContextCompat;

Detaljno objasnjenje:
    Prvo proverimo dozvolu; ako je nemamo, trazimo je. Kad korisnik odobri, onRequestPermissionsResult opet zove citanje.
    Citanje je isti Cursor princip, samo SISTEMSKI URI (kontakti). DISPLAY_NAME je kolona imena.

MENJAS:
    tvKontakt -> id tvog TextView-a. (Emulator je cesto bez kontakata - dodaj jedan pa testiraj.)

------------------------------------------------------------
S23 - Vrati PRVI red u tabeli (ne sa id=1)
------------------------------------------------------------
Trazi se: "prvi post u bazi (ne sa id=1 vec prvi u tabeli)" (Priprema, mock postovi).

    public Kontinent vratiPrvi() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        Kontinent k = null;
        if (c.moveToFirst()) {
            k = new Kontinent(
                    c.getString(c.getColumnIndex(COL_NAZIV)),
                    c.getLong(c.getColumnIndex(COL_POPULACIJA)));
            k.id = c.getInt(c.getColumnIndex(COL_ID));
        }
        c.close();
        db.close();
        return k;
    }

Poziv:
    Kontinent prvi = helper.vratiPrvi();
    if (prvi != null) { Toast.makeText(this, prvi.naziv, Toast.LENGTH_SHORT).show(); }

Detaljno objasnjenje:
    "prvi u tabeli" znaci prvi po redosledu (_id ASC), LIMIT "1". To NIJE isto sto i "id = 1".
    Ako je prvi red obrisan, prvi u tabeli je sledeci po _id, a ne onaj sa _id=1.

MENJAS:
    prvi.naziv -> polje koje trazis (npr title). Ovo je isto sto i vratiPoRedu(0), samo kraca varijanta.

------------------------------------------------------------
S24 - Da li postoji red sa nazivom X
------------------------------------------------------------
Trazi se: "da li vec postoji", "ako nema, dodaj".

    public boolean postoji(String naziv) {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, COL_NAZIV + "=?",
                new String[]{naziv}, null, null, null);
        boolean ima = c.getCount() > 0;
        c.close();
        db.close();
        return ima;
    }

Poziv: if (!helper.postoji("Azija")) { helper.dodaj("Azija", 4700000000L); }

Detaljno objasnjenje:
    Trazimo redove sa tim nazivom. Ako ih ima bar 1 (getCount > 0), postoji.
    Korisno da izbegnes duplikate.

MENJAS:
    COL_NAZIV -> kolona po kojoj proveravas; "Azija" -> trazena vrednost

------------------------------------------------------------
S25 - Obrisi po nazivu
------------------------------------------------------------
Trazi se: "obrisi red sa nazivom X".

    public void obrisiPoNazivu(String naziv) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, COL_NAZIV + "=?", new String[]{naziv});
        db.close();
    }

Poziv: helper.obrisiPoNazivu("Azija");

Detaljno objasnjenje:
    Isto kao brisanje po id, samo uslov po nazivu, sa "?" i vrednoscu (bezbednije za tekst).

MENJAS:
    COL_NAZIV -> kolona uslova; "Azija" -> vrednost

------------------------------------------------------------
S26 - Vrati sve PREKO praga (kao lista)
------------------------------------------------------------
Trazi se: "prikazi samo one preko praga".

    public List<Kontinent> vratiPreko(long prag) {
        List<Kontinent> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, COL_POPULACIJA + ">?",
                new String[]{String.valueOf(prag)}, null, null, null);
        if (c.moveToFirst()) {
            do {
                Kontinent k = new Kontinent(
                        c.getString(c.getColumnIndex(COL_NAZIV)),
                        c.getLong(c.getColumnIndex(COL_POPULACIJA)));
                k.id = c.getInt(c.getColumnIndex(COL_ID));
                lista.add(k);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

Poziv: List<Kontinent> veliki = helper.vratiPreko(1000000);

Detaljno objasnjenje:
    Kombinacija S3 (lista) i S15 (uslov). Vraca samo redove koji prolaze uslov, kao listu objekata.

MENJAS:
    COL_POPULACIJA -> kolona; > -> po zadatku; 1000000 -> prag

------------------------------------------------------------
S27 - Vrati samo jednu kolonu (npr. sva imena)
------------------------------------------------------------
Trazi se: "prikazi sva imena / listu naziva".

    public List<String> vratiImena() {
        List<String> imena = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        if (c.moveToFirst()) {
            do {
                imena.add(c.getString(c.getColumnIndex(COL_NAZIV)));
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return imena;
    }

Poziv: List<String> imena = helper.vratiImena();

Detaljno objasnjenje:
    Kao S3, ali citamo samo jednu kolonu i pravimo listu tekstova (String), ne objekata.

MENJAS:
    COL_NAZIV -> kolona koju citas; getString -> getLong ako je broj (pa List<Long>)

------------------------------------------------------------
S28 - Zbir ili prosek kolone (SUM / AVG)
------------------------------------------------------------
Trazi se: "ukupna populacija svih", "prosecna vrednost".

    public long zbirPopulacije() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.rawQuery("SELECT SUM(" + COL_POPULACIJA + ") FROM " + TABLE, null);
        long zbir = 0;
        if (c.moveToFirst()) {
            zbir = c.getLong(0);
        }
        c.close();
        db.close();
        return zbir;
    }

Poziv: long ukupno = helper.zbirPopulacije();

Detaljno objasnjenje:
    rawQuery izvrsava obican SQL koji sam napises. SUM(kolona) sabira sve vrednosti kolone.
    Rezultat je jedan red sa jednom vrednoscu; c.getLong(0) uzme prvu (i jedinu) kolonu rezultata.
    Za prosek zameni SUM sa AVG (i tip u double, c.getDouble(0)).

MENJAS:
    COL_POPULACIJA -> kolona; SUM -> AVG za prosek, COUNT za broj, MAX/MIN za najvece/najmanje

------------------------------------------------------------
S29 - Vrati POSLEDNJI ubaceni (najveci id)
------------------------------------------------------------
Trazi se: "poslednji dodati red".

    public Kontinent vratiPoslednji() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " DESC", "1");
        Kontinent k = null;
        if (c.moveToFirst()) {
            k = new Kontinent(
                    c.getString(c.getColumnIndex(COL_NAZIV)),
                    c.getLong(c.getColumnIndex(COL_POPULACIJA)));
            k.id = c.getInt(c.getColumnIndex(COL_ID));
        }
        c.close();
        db.close();
        return k;
    }

Poziv: Kontinent zadnji = helper.vratiPoslednji();

Detaljno objasnjenje:
    Kao S23 (prvi), samo "DESC" da najveci _id (poslednji ubaceni) bude prvi u Cursoru.
    Razlika od S9: ovaj samo VRATI poslednji (ne brise ga).

MENJAS:
    Nista sustinski (radi preko _id).

------------------------------------------------------------
S30 - Tabela sa VISE kolona (pun primer, 3 podatka)
------------------------------------------------------------
Trazi se: kad entitet ima vise svojstava (npr. kontinent: naziv, populacija, broj drzava).

Model (Kontinent sa 3 podatka):

    public class Kontinent {
        public int id;
        public String naziv;
        public long populacija;
        public int brojDrzava;

        public Kontinent() {
        }

        public Kontinent(String naziv, long populacija, int brojDrzava) {
            this.naziv = naziv;
            this.populacija = populacija;
            this.brojDrzava = brojDrzava;
        }
    }

U SQLiteHelper dodaj konstantu i kolonu:

    public static final String COL_BROJ_DRZAVA = "broj_drzava";

    // u DB_CREATE, dodaj jos jednu kolonu (pazi na zarez pre nje):
    private static final String DB_CREATE = "create table " + TABLE + "("
            + COL_ID + " integer primary key autoincrement, "
            + COL_NAZIV + " text, "
            + COL_POPULACIJA + " integer, "
            + COL_BROJ_DRZAVA + " integer"
            + ")";

Upis (dodaj jos jedan v.put):

    public void dodaj(Kontinent k) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_NAZIV, k.naziv);
        v.put(COL_POPULACIJA, k.populacija);
        v.put(COL_BROJ_DRZAVA, k.brojDrzava);
        db.insert(TABLE, null, v);
        db.close();
    }

Citanje (dodaj jos jedno citanje kolone):

    public List<Kontinent> vratiSve() {
        List<Kontinent> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        if (c.moveToFirst()) {
            do {
                Kontinent k = new Kontinent(
                        c.getString(c.getColumnIndex(COL_NAZIV)),
                        c.getLong(c.getColumnIndex(COL_POPULACIJA)),
                        c.getInt(c.getColumnIndex(COL_BROJ_DRZAVA)));
                k.id = c.getInt(c.getColumnIndex(COL_ID));
                lista.add(k);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

Detaljno objasnjenje (ovo je odgovor na "kako dodajem kolone"):
    Za SVAKU novu kolonu diras 4 mesta:
        1. Model: dodaj polje (public int brojDrzava) i u konstruktor.
        2. Helper konstanta: public static final String COL_BROJ_DRZAVA = "broj_drzava";
        3. DB_CREATE: dodaj + ", " + COL_BROJ_DRZAVA + " integer" (zarez pre, tip po podatku).
        4. Upis: jos jedan v.put(COL_BROJ_DRZAVA, k.brojDrzava). Citanje: jos jedan c.getInt(...).
    To je sve. Broj kolona je broj v.put linija pri upisu i broj get linija pri citanju.

MENJAS:
    COL_BROJ_DRZAVA, "broj_drzava" -> tvoja treca kolona
    tip "integer"/"text" -> po podatku; getInt/getString -> po tipu
    "broj drzava treceg kontinenta iz baze" onda je: helper.vratiPoRedu(2).brojDrzava (S10)

------------------------------------------------------------
S31 - Specifican SQL (rawQuery)
------------------------------------------------------------
Trazi se: kad ti treba nesto sto je lakse napisati kao cist SQL.

    public List<Kontinent> vratiPrekoSortirano(long prag) {
        List<Kontinent> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        String sql = "SELECT * FROM " + TABLE
                + " WHERE " + COL_POPULACIJA + " > ?"
                + " ORDER BY " + COL_POPULACIJA + " DESC";
        Cursor c = db.rawQuery(sql, new String[]{String.valueOf(prag)});
        if (c.moveToFirst()) {
            do {
                Kontinent k = new Kontinent(
                        c.getString(c.getColumnIndex(COL_NAZIV)),
                        c.getLong(c.getColumnIndex(COL_POPULACIJA)));
                k.id = c.getInt(c.getColumnIndex(COL_ID));
                lista.add(k);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

Poziv: List<Kontinent> r = helper.vratiPrekoSortirano(1000000);

Detaljno objasnjenje:
    rawQuery(sql, vrednosti) izvrsava cist SQL koji sam napises. "?" u SQL-u se popuni iz niza vrednosti.
    Prednost: mozes u jednoj liniji spojiti uslov + sortiranje + limit.
    Citanje Cursora je isto kao svuda.

MENJAS:
    SQL string (kolone, uslov, ORDER BY) -> po zadatku; vrednosti za "?" u nizu

------------------------------------------------------------
S32 - Vrati prvih N redova (LIMIT)
------------------------------------------------------------
Trazi se: "prikazi prvih 5", "prvih 10 iz baze".

    public List<Kontinent> vratiPrvih(int n) {
        List<Kontinent> lista = new ArrayList<>();
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", String.valueOf(n));
        if (c.moveToFirst()) {
            do {
                Kontinent k = new Kontinent(
                        c.getString(c.getColumnIndex(COL_NAZIV)),
                        c.getLong(c.getColumnIndex(COL_POPULACIJA)));
                k.id = c.getInt(c.getColumnIndex(COL_ID));
                lista.add(k);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return lista;
    }

Poziv: List<Kontinent> prvih5 = helper.vratiPrvih(5);

Detaljno objasnjenje:
    Osmi argument query-ja je LIMIT: String.valueOf(n) ogranici na n redova.
    Sortiramo po _id ASC da to budu prvih n po redosledu.

MENJAS:
    n u pozivu -> koliko redova; "ASC" -> "DESC" za poslednjih n

============================================================
DEO 4 - NOTIFIKACIJA KAD JE BAZA PRAZNA (ispravljeno za API 30)
============================================================

"obrisi prvi, ako je baza prazna posalji notifikaciju" (Priprema).
PAZNJA: na API 30 NEMA dozvole POST_NOTIFICATIONS (ona je od API 33). Ne stavljaj je.

GDE: kreirajKanal i posaljiNotifikaciju su metode UNUTAR MainActivity, ispod onCreate.
Kanal se pravi jednom, u onCreate.

    // u onCreate:
    kreirajKanal();

    private void kreirajKanal() {
        NotificationChannel kanal = new NotificationChannel(
                "kanal", "Kanal", NotificationManager.IMPORTANCE_HIGH);
        getSystemService(NotificationManager.class).createNotificationChannel(kanal);
    }

    private void posaljiNotifikaciju() {
        NotificationCompat.Builder b = new NotificationCompat.Builder(this, "kanal")
                .setSmallIcon(R.drawable.ic_launcher_foreground)
                .setContentTitle("Obavestenje")
                .setContentText("Nema vise postova!")
                .setPriority(NotificationCompat.PRIORITY_HIGH);
        getSystemService(NotificationManager.class).notify(1, b.build());
    }

Poziv:
    helper.obrisiPrvi();
    if (helper.jePrazna()) { posaljiNotifikaciju(); }

Importi: android.app.NotificationChannel; android.app.NotificationManager; androidx.core.app.NotificationCompat;

Detaljno objasnjenje:
    NotificationChannel je obavezan (bez njega notifikacija ne izadje). Prvi argument "kanal" je id kanala; isti id ide u Builder.
    notify(1, ...) prikaze notifikaciju (1 je njen id). Nema trazenja dozvole na API 30.

MENJAS:
    "Nema vise postova!" -> tekst iz zadatka; "kanal"/"Obavestenje" -> nazivi (id kanala isti na oba mesta)

============================================================
DEO 5 - SPAJANJE: DB delovi pravih kolokvijuma (sa ovim mockom)
============================================================

Mock ima /continents (naziv, populacija, drzave) i /countries. To je verovatno izvor palog kolokvijuma.

Pali kolokvijum (kontinenti), DB deo:
    "prvi checkbox -> dobavi kontinente -> sacuvaj one sa populacijom > prag"
        -> helper.sacuvajAko(lista, 10000);  (S14)
    "drugi checkbox -> broj drzava TRECEG kontinenta iz baze u TextView"
        -> Kontinent treci = helper.vratiPoRedu(2); tv.setText(String.valueOf(treci.brojDrzava));  (S10 + S30)

Varijanta B (drzave), DB deo:
    "dobavi sve drzave i sacuvaj (bez filtera)"        -> helper.sacuvajListu(lista);  (S13)
    "svaki naredni put -> obrisi poslednju i prikazi koliko ostalo" -> brojac + obrisiPoslednji + prebroj  (S19 + S9 + S4)

Priprema (postovi sa mocka, sa bazom):
    "prvi put switch on -> upisi prvih 10 postova"      -> S32/subList + S13/S2
    "svaki sledeci put -> title prvog posta iz baze"    -> helper.vratiPrvi().title  (S23)
    "klik na dugme -> obrisi prvi; ako prazno -> notifikacija" -> S8 + S5 + DEO 4

============================================================
DEO 6 - CESTE GRESKE I ZAMKE (procitaj pred ispit)
============================================================

1. Promenio kolonu a app puca (no such column).
   -> Povecaj DB_VERSION ILI deinstaliraj app. (S20)
2. Veliki broj (populacija) pogresan / puca.
   -> Koristi long i getLong (int puca preko ~2.1 milijarde). U Java kodu veliki broj ima L (4700000000L).
3. getColumnIndex vrati -1 pa puca.
   -> Ime kolone se ne poklapa. Koristi konstante (COL_*), ne kucaj string.
4. App puca na praznoj bazi.
   -> Uvek if (c.moveToFirst()) pre citanja.
5. Cursor/baza curi.
   -> Uvek c.close() i db.close().
6. Zaboravljen ContentValues pri upisu.
   -> Podaci se pakuju u ContentValues (put), ne direktno.
7. (Provider) build puca "unexpected element <provider>".
   -> <provider> mora biti direktno dete <application>.
8. (Provider) resolver ne nadje provider.
   -> AUTHORITY u klasi i android:authorities u Manifestu moraju biti identicni.
9. (Notifikacija) stavio POST_NOTIFICATIONS.
   -> Na API 30 ne postoji, ruSi build. Skloni je, koristi samo kanal (DEO 4).

============================================================
DEO 7 - MINI RECNIK
============================================================

Tabela            - "list" sa podacima (redovi i kolone).
Red (zapis)       - jedan unos (npr. jedan kontinent).
Kolona            - jedno svojstvo (npr. naziv, populacija).
_id               - kolona koju baza sama popunjava (1, 2, 3...).
Model klasa       - Java opis jednog reda; polja = kolone.
SQLiteOpenHelper  - klasa za pravljenje/azuriranje baze (onCreate, onUpgrade).
SQLiteDatabase    - sama baza; ima insert/query/update/delete.
getWritableDatabase / getReadableDatabase - baza za pisanje / citanje.
ContentValues     - paket kolona->vrednost za upis (put).
Cursor            - pokazivac kroz redove (moveToFirst, moveToNext, getString/getLong/getInt, close).
getColumnIndex    - redni broj kolone po imenu.
moveToPosition(n) - skoci na red sa indeksom n (0 prvi, 2 treci).
db.query args     - (tabela, kolone, uslov, argUslova, groupBy, having, orderBy, [limit]).
rawQuery          - izvrsi cist SQL koji sam napises.
ContentProvider   - standardizovan sloj (samo kad se trazi).
ContentResolver   - spona aplikacija-provider preko CONTENT_URI.
