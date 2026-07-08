=============================================
SHARED PREFERENCES (cuvanje malih podataka)
=============================================

SharedPreferences cuva male podatke (tekst, broj, boolean) koji ostaju i posle gasenja app
(za razliku od promenljive koja se izgubi). Koristi se za: ulogovan korisnik, podesavanja,
zapamceni tekst, izbor sinhronizacije... Nije za liste podataka (to je SQLite).

Ideja: kao mali recnik kljuc -> vrednost. Upisujes preko editora, citas direktno.

Opsta pravila (okidaci, gde sta ide) su i u WIDGETI i 00 PRAVILA.

=============================================
FIKSNI DEO - UPIS I CITANJE
=============================================

---------------------------------------------
Gde sta ide u MainActivity
---------------------------------------------
    import android.content.SharedPreferences;

    // POLJE (iznad onCreate):
    private SharedPreferences prefs;

    // U onCreate (posle setContentView):
    prefs = getSharedPreferences("moji_podaci", MODE_PRIVATE);

Objasnjenje: "moji_podaci" je ime fajla u kome se cuva (proizvoljno, samo budi dosledan).
    MODE_PRIVATE znaci da samo tvoja app moze da cita. prefs koristis svuda za upis/citanje.

---------------------------------------------
UPIS (uvek preko editora + apply)
---------------------------------------------
    SharedPreferences.Editor editor = prefs.edit();
    editor.putString("tekst", "neka vrednost");   // upisi tekst pod kljuc "tekst"
    editor.putInt("broj", 5);                      // upisi broj
    editor.putBoolean("ulogovan", true);           // upisi boolean
    editor.apply();                                // SACUVAJ (bez ovoga se ne upise)

Objasnjenje: prefs.edit() da editor; put... upisuje po tipu; apply() sacuva. apply je OBAVEZAN.
    Kljuc ("tekst") je ime pod kojim cuvas; vrednost je sta cuvas.

---------------------------------------------
CITANJE (direktno iz prefs, sa podrazumevanom vrednoscu)
---------------------------------------------
    String tekst = prefs.getString("tekst", "");        // "" ako ne postoji
    int broj = prefs.getInt("broj", 0);                  // 0 ako ne postoji
    boolean ulogovan = prefs.getBoolean("ulogovan", false);

Objasnjenje: getString("tekst", "") cita pod kljucem "tekst"; drugi argument je sta vrati
    ako kljuc ne postoji (podrazumevana vrednost). Tip citanja mora da odgovara tipu upisa.

---------------------------------------------
BRISANJE
---------------------------------------------
    prefs.edit().remove("tekst").apply();     // obrisi jedan kljuc
    prefs.edit().clear().apply();             // obrisi sve

=============================================
OSNOVNI SCENARIJI
=============================================

---------------------------------------------
SP1 - Sacuvaj tekst iz TextView-a u prefs
---------------------------------------------
    String sadrzaj = tvPrvi.getText().toString();
    prefs.edit().putString("tekst", sadrzaj).apply();

Objasnjenje: procitaj tekst iz TextView-a (getText().toString()) pa ga upisi pod kljuc "tekst".

---------------------------------------------
SP2 - Ucitaj tekst iz prefs u TextView (pri pokretanju)
---------------------------------------------
    // u onCreate:
    String tekst = prefs.getString("tekst", "");
    tvPrvi.setText(tekst);

Objasnjenje: cita zapamceni tekst i vraca ga u TextView. Ako nista nije sacuvano, prazan string.

---------------------------------------------
SP3 - Sacuvaj tekst iz EditText-a
---------------------------------------------
    String uneto = etTekst.getText().toString();
    prefs.edit().putString("tekst", uneto).apply();

---------------------------------------------
SP4 - Zapamti stanje checkboxa / switcha (boolean)
---------------------------------------------
    // upis (kad se promeni):
    prefs.edit().putBoolean("ukljuceno", isChecked).apply();

    // citanje (pri pokretanju, vrati stanje):
    boolean stanje = prefs.getBoolean("ukljuceno", false);
    cb.setChecked(stanje);

Objasnjenje: zapamti da li je bilo cekirano, pa pri sledecem pokretanju vrati isto stanje.

=============================================
POVEZIVANJE SA OKIDACIMA (cesto)
=============================================

---------------------------------------------
SP5 - Switch OFF sacuvaj TextView u prefs  [tvoja vezba, prvi deo]
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (!isChecked) {                                   // OFF
            String sadrzaj = tvPrvi.getText().toString();
            prefs.edit().putString("tekst", sadrzaj).apply();
        }
    });

Objasnjenje: kad se switch iskljuci, sadrzaj TextView-a se sacuva u prefs pod "tekst".
    (Drugi deo tog zadatka, ime prvog kontakta, je u sekciji CONTACTS dole.)

---------------------------------------------
SP6 - Dugme sacuvaj / dugme ucitaj
---------------------------------------------
    dugmeSacuvaj.setOnClickListener(v -> {
        prefs.edit().putString("tekst", etTekst.getText().toString()).apply();
    });

    dugmeUcitaj.setOnClickListener(v -> {
        tvPrvi.setText(prefs.getString("tekst", ""));
    });

---------------------------------------------
SP7 - Checkbox cekiran upisi true, odcekiran false
---------------------------------------------
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        prefs.edit().putBoolean("cekiran", isChecked).apply();
    });

=============================================
ULOGOVAN KORISNIK I ULOGA  [tvoja vezba]
=============================================
Zadatak: u prefs cuvaj ulogovanog korisnika i ulogu (vozac/putnik/administrator),
pa prema ulozi prikazi odredjen sadrzaj.

---------------------------------------------
SP8 - Sacuvaj ulogovanog korisnika i ulogu (npr. na login dugme)
---------------------------------------------
    private void uloguj(String korisnik, String uloga) {
        SharedPreferences.Editor editor = prefs.edit();
        editor.putString("korisnik", korisnik);
        editor.putString("uloga", uloga);
        editor.putBoolean("ulogovan", true);
        editor.apply();
    }

POZIV:  dugme.setOnClickListener(v -> uloguj("Pera", "vozac"));
MENJAS: vrednosti korisnik/uloga po zadatku (vozac/putnik/administrator).

---------------------------------------------
SP9 - Prikazi ekran prema ulozi (pri pokretanju)
---------------------------------------------
    // u onCreate:
    String uloga = prefs.getString("uloga", "");
    if (uloga.equals("vozac")) {
        tvPrvi.setText("Ekran za vozaca");
    } else if (uloga.equals("putnik")) {
        tvPrvi.setText("Ekran za putnika");
    } else if (uloga.equals("administrator")) {
        tvPrvi.setText("Ekran za administratora");
    } else {
        tvPrvi.setText("Niste ulogovani");
    }

Objasnjenje: procita ulogu iz prefs i prema njoj prikaze odgovarajuci sadrzaj.
    Za tekst koristi .equals (NE ==). Umesto setText moze i prikaz/skrivanje delova ekrana.
MENJAS: sta radis za koju ulogu (tekst, koji widgeti se vide).

---------------------------------------------
SP10 - Odjava (obrisi ulogovanog)
---------------------------------------------
    private void odjavi() {
        prefs.edit().clear().apply();     // obrisi sve iz prefs
        tvPrvi.setText("Odjavljeni ste");
    }

POZIV:  dugmeOdjava.setOnClickListener(v -> odjavi());

---------------------------------------------
SP11 - Proveri da li je ulogovan (pri pokretanju)
---------------------------------------------
    boolean ulogovan = prefs.getBoolean("ulogovan", false);
    if (ulogovan) {
        tvPrvi.setText("Dobrodosao, " + prefs.getString("korisnik", ""));
    } else {
        tvPrvi.setText("Prijavite se");
    }

=============================================
PODESAVANJA SINHRONIZACIJE  [tvoja vezba]
=============================================
Zadatak: u prefs sacuvaj izbor sinhronizacije (nikad, 1 min, 15 min, 30 min).
Obicno preko RadioGroup ili Spinner-a; ovde jednostavno cuvamo broj minuta (0 = nikad).

---------------------------------------------
SP12 - Sacuvaj izbor sinhronizacije (broj minuta)
---------------------------------------------
    private void sacuvajSinhronizaciju(int minuta) {
        prefs.edit().putInt("sync_min", minuta).apply();
    }

POZIV (npr. dugmici ili radio):
    // nikad:  sacuvajSinhronizaciju(0);
    // 1 min:  sacuvajSinhronizaciju(1);
    // 15 min: sacuvajSinhronizaciju(15);
    // 30 min: sacuvajSinhronizaciju(30);

Objasnjenje: cuvamo broj minuta pod "sync_min". 0 znaci nikad. Servis kasnije cita ovu vrednost.

---------------------------------------------
SP13 - RadioGroup za izbor sinhronizacije
---------------------------------------------
xml (RadioGroup sa 4 opcije):

    <RadioGroup
        android:id="@+id/grupa"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
        <RadioButton android:id="@+id/rNikad"  android:text="Nikad" .../>
        <RadioButton android:id="@+id/r1"      android:text="1 min" .../>
        <RadioButton android:id="@+id/r15"     android:text="15 min" .../>
        <RadioButton android:id="@+id/r30"     android:text="30 min" .../>
    </RadioGroup>

    // u onCreate:
    RadioGroup grupa = findViewById(R.id.grupa);
    grupa.setOnCheckedChangeListener((group, checkedId) -> {
        int minuta = 0;
        if (checkedId == R.id.r1) minuta = 1;
        else if (checkedId == R.id.r15) minuta = 15;
        else if (checkedId == R.id.r30) minuta = 30;
        prefs.edit().putInt("sync_min", minuta).apply();
    });

Objasnjenje: RadioGroup dozvoli izbor jedne opcije; checkedId je koji je izabran.
    Prema izboru upisemo minute u prefs.

---------------------------------------------
SP14 - Servis cita podesavanje sinhronizacije iz prefs
---------------------------------------------
    // unutar servisa (ili gde treba), procitaj izbor:
    SharedPreferences prefs = getSharedPreferences("moji_podaci", MODE_PRIVATE);
    int minuta = prefs.getInt("sync_min", 0);
    if (minuta == 0) {
        // nikad ne sinhronizuj
    } else {
        // sinhronizuj na svakih "minuta" minuta
    }

Objasnjenje: servis (vidi MULTIMEDIJA, Fiksni deo 3 za servis) cita izbor iz prefs i prema
    njemu radi. prefs se cita isto i u servisu (getSharedPreferences sa istim imenom).

=============================================
CONTACTS (ime prvog kontakta)  [tvoja vezba, drugi deo]
=============================================
Zadatak: zameni sadrzaj TextView-a imenom prvog kontakta iz Contacts aplikacije.
Contacts se cita preko ContentProvider-a (ContentResolver + query).

---------------------------------------------
Dozvola (AndroidManifest, iznad <application>)
---------------------------------------------
    <uses-permission android:name="android.permission.READ_CONTACTS" />

    // runtime zahtev u onCreate:
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.READ_CONTACTS)
            != PackageManager.PERMISSION_GRANTED) {
        ActivityCompat.requestPermissions(this,
                new String[]{Manifest.permission.READ_CONTACTS}, 100);
    }

---------------------------------------------
SP15 - Procitaj ime PRVOG kontakta
---------------------------------------------
    import android.database.Cursor;
    import android.provider.ContactsContract;

    private String prviKontakt() {
        Cursor c = getContentResolver().query(
                ContactsContract.Contacts.CONTENT_URI,
                null, null, null, null);
        String ime = "";
        if (c != null && c.moveToFirst()) {
            int idx = c.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME);
            ime = c.getString(idx);
        }
        if (c != null) c.close();
        return ime;
    }

Objasnjenje: getContentResolver().query(...) cita kontakte (kao Cursor, slicno bazi).
    moveToFirst() ide na prvi, DISPLAY_NAME je ime. Vraca ime prvog kontakta.
Napomena: emulator obicno nema kontakte; dodaj jedan u Contacts app pre testiranja.

---------------------------------------------
SP16 - Ceo tvoj zadatak: switch off -> sacuvaj TextView u prefs + prikazi prvi kontakt
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (!isChecked) {                                        // OFF
            // 1) sacuvaj trenutni sadrzaj TextView-a u prefs
            prefs.edit().putString("tekst", tvPrvi.getText().toString()).apply();
            // 2) zameni sadrzaj imenom prvog kontakta
            tvPrvi.setText(prviKontakt());
        }
    });

Objasnjenje: spoj SP5 (sacuvaj u prefs) i SP15 (prvi kontakt). Kad switch ode na off:
    zapamti stari tekst u prefs, pa u TextView stavi ime prvog kontakta.

=============================================
CONTENTPROVIDER (proizvoljni podaci)  [tvoja vezba]
=============================================
ContentProvider daje pristup podacima druge aplikacije (kontakti, kalendar, slike...).
Contacts (SP15) je najcesci primer. Isti obrazac vazi i za druge:

    Cursor c = getContentResolver().query(URI, null, null, null, null);
    if (c != null && c.moveToFirst()) {
        // citaj kolone kao iz baze: c.getString(c.getColumnIndex(KOLONA))
    }
    if (c != null) c.close();

Primeri URI-ja:
    kontakti:  ContactsContract.Contacts.CONTENT_URI
    slike:     MediaStore.Images.Media.EXTERNAL_CONTENT_URI

Napomena: svaki ContentProvider trazi odgovarajucu dozvolu (npr. READ_CONTACTS za kontakte).

=============================================
CESTE GRESKE (SharedPreferences)
=============================================

1. Zaboravis apply() -> podatak se NE sacuva. Posle put... uvek apply().
2. Tip citanja != tip upisa -> upisao putString, citas getInt (greska). Isti tip.
3. Ime prefs fajla razlicito na upisu i citanju -> koristi isto ime ("moji_podaci") svuda.
4. Poredis ulogu sa == -> za tekst koristi .equals.
5. Contacts prazan / pukne -> fali READ_CONTACTS dozvola, ili emulator nema kontakte.
6. Cursor ne zatvoren -> uvek c.close() posle citanja.

=============================================
KAKO DA PROCITAS ZADATAK -> STA RADIS
=============================================

   "sacuvaj tekst/podatak trajno"           -> prefs.edit().putString(...).apply() (SP1)
   "ucitaj zapamceno pri pokretanju"        -> prefs.getString(...) u onCreate (SP2)
   "zapamti ulogovanog korisnika/ulogu"     -> putString korisnik/uloga (SP8, SP9)
   "prikazi ekran prema ulozi"              -> getString("uloga") + if (SP9)
   "podesavanje sinhronizacije"             -> putInt minuta (SP12, SP13)
   "zapamti stanje checkboxa"               -> putBoolean (SP4)
   "ime prvog kontakta"                     -> ContentResolver query kontakti (SP15)
   "podaci iz druge aplikacije"             -> ContentProvider query (SP15/ContentProvider)

Pravilo: upis preko edit().put...().apply(); citanje getString/getInt/getBoolean sa podrazumevanom
    vrednoscu. Okidac (switch/dugme/checkbox) odredjuje KADA se cuva/cita.
