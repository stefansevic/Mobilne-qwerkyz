=============================================
WIDGETI (checkbox, switch, button, edittext,
textview, imageview) - scenariji poziva
=============================================

Za svaki widget vise varijanti kako se okida. Metoda koju zoves (npr. sviPostovi(), helper.necem())
je iz entitet fajlova; ovde je fokus KAKO i KADA se poziva.

Pravilo mesta: widget se nadje (findViewById) i listener se PRAVI u onCreate.
    Poziv/akcija ide u TELO listenera. Zastavice i brojaci su POLJA klase (IZNAD onCreate).
U primerima je "// akcija" mesto gde stavis svoj poziv (npr. sviPostovi(); ili helper.obrisiPrvi();).

=============================================
STA MORA U MAINACTIVITY ZA SVAKI WIDGET
=============================================
Za svaki widget idu TRI stvari, na TRI mesta:
   (1) POLJE klase          -> IZNAD onCreate (private Tip ime;)
   (2) findViewById         -> U onCreate, posle setContentView
   (3) listener / koriscenje -> U onCreate (ili poziv u metodi)

Sablon rasporeda u MainActivity:

    public class MainActivity extends AppCompatActivity {

        // (1) POLJA - ovde, iznad onCreate:
        private TextView tvPrvi;
        private EditText etBroj;
        private Button dugme;
        private CheckBox cb;
        private Switch sw;
        private ImageView slika;
        private SQLiteHelper helper;
        private int brojCekiranja = 0;      // brojaci/zastavice takodje ovde

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            // (2) findViewById - ovde, posle setContentView:
            tvPrvi = findViewById(R.id.tvPrvi);
            etBroj = findViewById(R.id.etBroj);
            dugme = findViewById(R.id.dugme);
            cb = findViewById(R.id.cb);
            sw = findViewById(R.id.sw);
            slika = findViewById(R.id.slika);
            helper = new SQLiteHelper(this);

            // (3) listeneri - ovde, posle findViewById:
            dugme.setOnClickListener(v -> { /* akcija */ });

        }
    }

---------------------------------------------
TEXTVIEW - sta mora
---------------------------------------------
    import android.widget.TextView;

    // POLJE (iznad onCreate):
    private TextView tvUkupanBrojPostova, tvTitlePostaIzBaze;

    // U onCreate (posle setContentView):
    tvUkupanBrojPostova = findViewById(R.id.tvUkupanBrojPostova);
    tvTitlePostaIzBaze = findViewById(R.id.tvTitlePostaIzBaze);

    // koriscenje (bilo gde posle findViewById):
    tvUkupanBrojPostova.setText("Tekst");

---------------------------------------------
EDITTEXT - sta mora
---------------------------------------------
    import android.widget.EditText;

    // POLJE:
    private EditText etBroj, etTekst;

    // U onCreate:
    etBroj = findViewById(R.id.etBroj);
    etTekst = findViewById(R.id.etTekst);

    // citanje vrednosti:
    String s = etBroj.getText().toString();

---------------------------------------------
BUTTON - sta mora
---------------------------------------------
    import android.widget.Button;

    // POLJE (moze i lokalno u onCreate, ali polje je sigurnije ako menjas tekst kasnije):
    private Button dugme;

    // U onCreate:
    dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        // akcija
    });

---------------------------------------------
CHECKBOX - sta mora
---------------------------------------------
    import android.widget.CheckBox;

    // POLJE:
    private CheckBox cb;

    // U onCreate:
    cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) { /* cekiran */ } else { /* odcekiran */ }
    });

---------------------------------------------
SWITCH - sta mora
---------------------------------------------
    import android.widget.Switch;

    // POLJE:
    private Switch sw;

    // U onCreate:
    sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) { /* on */ } else { /* off */ }
    });

---------------------------------------------
IMAGEVIEW - sta mora
---------------------------------------------
    import android.widget.ImageView;

    // POLJE:
    private ImageView slika;

    // U onCreate:
    slika = findViewById(R.id.slika);

    // koriscenje:
    slika.setImageResource(R.drawable.ime);      // iz resursa
    slika.setImageBitmap(bitmap);                // iz Bitmap-a (kamera)

---------------------------------------------
IMAGEBUTTON - sta mora
---------------------------------------------
    import android.widget.ImageButton;

    // POLJE:
    private ImageButton ib;

    // U onCreate:
    ib = findViewById(R.id.imageButton);
    ib.setOnClickListener(v -> {
        // akcija (npr. pokreni kameru)
    });

---------------------------------------------
BROJACI I ZASTAVICE - sta mora
---------------------------------------------
    // POLJE (iznad onCreate), sa pocetnom vrednoscu:
    private int brojCekiranja = 0;
    private boolean prviPut = true;

    // koriste se u listeneru (brojCekiranja++, provera prviPut).
Napomena: brojaci/zastavice MORAJU biti polja klase (iznad onCreate). Ako ih staviS unutar
    onCreate ili listenera, resetovali bi se svaki put i ne bi brojali. Zato gore, kao polje.

=============================================
CHECKBOX
=============================================
xml (u activity_main.xml):

    <CheckBox
        android:id="@+id/cb"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Checkbox" />

Import: import android.widget.CheckBox;

---------------------------------------------
CB1 - Cekiran / odcekiran (dve akcije)
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            // akcija KAD JE CEKIRAN
        } else {
            // akcija KAD JE ODCEKIRAN
        }
    });

MENJAS: telo if grane (cekiran) i else grane (odcekiran).

---------------------------------------------
CB2 - Samo kad je cekiran (bez akcije na odcekiranje)
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            // akcija
        }
    });

---------------------------------------------
CB3 - Prvi put / drugi put / treci put (tacno odredjeno)
---------------------------------------------
    private int brojCekiranja = 0;   // POLJE iznad onCreate

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojCekiranja++;
            if (brojCekiranja == 1) {
                // akcija za PRVI put
            } else if (brojCekiranja == 2) {
                // akcija za DRUGI put
            } else if (brojCekiranja == 3) {
                // akcija za TRECI put
            }
        }
    });

Objasnjenje: brojCekiranja broji koliko je puta cekiran. Grane po broju.
MENJAS: brojevi (1,2,3) i akcije.

---------------------------------------------
CB4 - Prvi put jedno, SVAKI SLEDECI drugo
---------------------------------------------
    private int brojCekiranja = 0;   // POLJE iznad onCreate

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojCekiranja++;
            if (brojCekiranja == 1) {
                // akcija za PRVI put (npr. dobavi i upisi u bazu)
            } else {
                // akcija za SVAKI SLEDECI put (npr. obrisi poslednji + Toast)
            }
        }
    });

Objasnjenje: == 1 je prvi put; else pokriva drugi, treci, cetvrti... ("svaki sledeci").
Ovo je 2b obrazac (countries C2).

---------------------------------------------
CB5 - Prvi put jedno, svaki sledeci sa zastavicom (boolean)
---------------------------------------------
    private boolean prviPut = true;   // POLJE iznad onCreate

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            if (prviPut) {
                // PRVI put
                prviPut = false;
            } else {
                // SVAKI SLEDECI put
            }
        }
    });

Napomena: zastavica (boolean) i brojac (int) rade isto za "prvi put / svaki sledeci".
    Brojac koristi kad ti treba i redni broj; zastavicu kad je samo prvi vs ostali.

=============================================
SWITCH
=============================================
xml:

    <Switch
        android:id="@+id/sw"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Switch" />

Import: import android.widget.Switch;
Napomena: Switch koristi ISTI listener kao CheckBox (setOnCheckedChangeListener).

---------------------------------------------
SW1 - On / off (dve akcije)
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            // akcija kad je ON
        } else {
            // akcija kad je OFF
        }
    });

---------------------------------------------
SW2 - Samo kad je on
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            // akcija
        }
    });

---------------------------------------------
SW3 - Prvi put on / drugi put on / treci put on
---------------------------------------------
    private int brojOn = 0;   // POLJE iznad onCreate

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojOn++;
            if (brojOn == 1) {
                // PRVI put on
            } else if (brojOn == 2) {
                // DRUGI put on
            }
        }
    });

Objasnjenje: svaki prelazak na ON uveca brojOn. isChecked=true je "on".
    "kada se DRUGI put postavi na on" = brojOn == 2.
MENJAS: broj i akcije.

---------------------------------------------
SW4 - Prvi put on jedno, SVAKI SLEDECI on drugo  [tvoj zadatak: prvih 10 pa prvi iz baze]
---------------------------------------------
Zadatak: prvi put on -> dobavi i upisi prvih 10 postova. Svaki sledeci on -> Toast title prvog
iz baze (prvi u tabeli, ne id=1).

    private boolean prviPut = true;   // POLJE iznad onCreate

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            if (prviPut) {
                prvih10PaUpisi();               // prvi put: dobavi+upisi prvih 10
                prviPut = false;
            } else {
                Post prvi = helper.vratiPrvi();  // svaki sledeci: prvi iz baze
                if (prvi != null) {
                    Toast.makeText(MainActivity.this, prvi.title, Toast.LENGTH_SHORT).show();
                }
            }
        }
    });

    // metoda ISPOD onCreate (ENTITET_POSTS C3, bez prikaza):
    private void prvih10PaUpisi() {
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
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

Objasnjenje: prvi on puni bazu (spoj, u onResponse). Svaki sledeci on cita prvi iz baze (cist SQLite).
    vratiPrvi vraca prvi po _id (ne id=1). "svaki sledeci put" = drugi, treci... on.
Sastavljeno iz: ENTITET_POSTS C3 (prvih 10 u bazu) + C6 (prvi put/svaki sledeci) + B4 (vratiPrvi).

---------------------------------------------
SW5 - Drugi put on -> title DRUGOG posta (brojac)  [pravi kolokvijum]
---------------------------------------------
    private int brojOn = 0;   // POLJE iznad onCreate

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojOn++;
            if (brojOn == 2) {
                drugiPost();
            }
        }
    });

    // metoda ISPOD onCreate:
    private void drugiPost() {
        Call<ArrayList<Post>> call = ClientUtils.apiService.getPosts();
        call.enqueue(new Callback<ArrayList<Post>>() {
            @Override
            public void onResponse(Call<ArrayList<Post>> call, Response<ArrayList<Post>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Post> lista = response.body();
                    if (lista.size() >= 2) {
                        tvPrvi.setText(lista.get(1).title);   // drugi post = get(1)
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Post>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: == 2 -> koji put; get(1) -> koji po redu (drugi); .title -> polje.

=============================================
BUTTON
=============================================
xml:

    <Button
        android:id="@+id/dugme"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Klikni" />

Import: import android.widget.Button;

---------------------------------------------
BTN1 - Klik (osnovno)
---------------------------------------------
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        // akcija
    });

---------------------------------------------
BTN2 - Prvi klik / drugi klik / svaki sledeci
---------------------------------------------
    private int brojKlikova = 0;   // POLJE iznad onCreate

    // u onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        brojKlikova++;
        if (brojKlikova == 1) {
            // PRVI klik
        } else {
            // SVAKI SLEDECI klik
        }
    });

MENJAS: uslovi i akcije.

---------------------------------------------
BTN3 - Dva razlicita dugmeta
---------------------------------------------
    Button dugmeA = findViewById(R.id.dugmeA);
    dugmeA.setOnClickListener(v -> {
        // akcija A (npr. dobavi i upisi)
    });

    Button dugmeB = findViewById(R.id.dugmeB);
    dugmeB.setOnClickListener(v -> {
        // akcija B (npr. obrisi poslednji)
    });

---------------------------------------------
BTN4 - Klik koji cita EditText pa zove metodu sa tim brojem
---------------------------------------------
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        String t = etBroj.getText().toString();
        if (!t.isEmpty()) {
            int broj = Integer.parseInt(t);
            // akcija(broj);  npr. jedanPost(broj);
        }
    });

MENJAS: etBroj -> tvoj EditText; akcija(broj) -> metoda koja prima broj.

=============================================
EDITTEXT
=============================================
xml (broj):

    <EditText
        android:id="@+id/etBroj"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Unesi broj"
        android:inputType="number" />

Importi: import android.text.Editable; import android.text.TextWatcher;

---------------------------------------------
ET1 - Reaguj dok korisnik kuca (TextWatcher) - broj
---------------------------------------------
    etBroj.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            String t = s.toString();
            if (!t.isEmpty()) {
                try {
                    int broj = Integer.parseInt(t);
                    // akcija(broj);  npr. komentarPoBroju(broj);
                } catch (NumberFormatException e) { }
            }
        }
        @Override public void afterTextChanged(Editable s) { }
    });

Napomena: poziva se SAM dok korisnik kuca. Za "unese broj -> prikazi po tom broju" (kolokvijum).

---------------------------------------------
ET2 - Reaguj na tekst (bez parseInt)
---------------------------------------------
    etIme.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            // akcija(s.toString());  npr. trazi(s.toString());
        }
        @Override public void afterTextChanged(Editable s) { }
    });

---------------------------------------------
ET3 - Procitaj vrednost tek na klik dugmeta (ne dok kuca)
---------------------------------------------
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        String tekst = etIme.getText().toString();
        // akcija(tekst);
    });

Napomena: ET1/ET2 reaguju dok kucas; ET3 tek kad klikneS dugme. Biraj po zadatku.

=============================================
TEXTVIEW (prikaz izlaza)
=============================================
xml:

    <TextView
        android:id="@+id/tvPrvi"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Tekst" />

Import: import android.widget.TextView;

---------------------------------------------
TV1 - Postavi tekst
---------------------------------------------
    tvPrvi.setText("Neki tekst");

---------------------------------------------
TV2 - Postavi broj (mora u String)
---------------------------------------------
    int n = 5;
    tvPrvi.setText(String.valueOf(n));      // ili "" + n

Napomena: setText trazi tekst. Broj pretvori sa String.valueOf(n) ili "" + n.
    Ako das setText(n) sa golim brojem, app moze da pukne (trazi resource id).

---------------------------------------------
TV3 - Spoji tekst i vrednost
---------------------------------------------
    tvPrvi.setText("U bazi: " + n);
    tvPrvi.setText("Naslov: " + post.title);

---------------------------------------------
TV4 - Ispisi listu (vise redova)
---------------------------------------------
    StringBuilder sb = new StringBuilder();
    for (Post p : lista) {
        sb.append(p.title).append("\n");
    }
    tvPrvi.setText(sb.toString());

Napomena: "\n" je novi red. StringBuilder spaja sve pa jednom setText.

=============================================
IMAGEVIEW (slika iz URL-a)
=============================================
xml:

    <ImageView
        android:id="@+id/slika"
        android:layout_width="200dp"
        android:layout_height="200dp" />

Napomena: Android ne ume sam da ucita sliku iz URL-a bez biblioteke. Koristi se Glide ili Picasso.
    build.gradle (dependencies), pa Sync:

    implementation 'com.github.bumptech.glide:glide:4.12.0'

Import: import com.bumptech.glide.Glide;

---------------------------------------------
IV1 - Ucitaj sliku iz URL-a (Glide)
---------------------------------------------
    ImageView slika = findViewById(R.id.slika);
    String url = "https://example.com/slika.jpg";
    Glide.with(this).load(url).into(slika);

MENJAS: url -> adresa slike (npr. iz objekta: user.photo, quote.authorImage, company.logo).

---------------------------------------------
IV2 - Ucitaj sliku iz polja objekta (posle Retrofit-a)
---------------------------------------------
    // u onResponse, kad imas objekat:
    String url = response.body().photo;
    Glide.with(MainActivity.this).load(url).into(slika);

MENJAS: response.body().photo -> polje sa URL-om slike.
Napomena: u callback-u koristi MainActivity.this (ne this) u Glide.with(...).

---------------------------------------------
IV3 - Slika iz resursa (ako nije iz neta)
---------------------------------------------
    ImageView slika = findViewById(R.id.slika);
    slika.setImageResource(R.drawable.ime_slike);

Napomena: ime_slike je fajl u res/drawable. Ovo NE treba Glide (slika je u aplikaciji).

=============================================
TOAST (kratka poruka na ekranu)
=============================================
Import: import android.widget.Toast;
Pravilo: u callback-u (onResponse/onFailure) koristi MainActivity.this; van callback-a moze this.

---------------------------------------------
T1 - Samo tekst
---------------------------------------------
    Toast.makeText(this, "Neki tekst", Toast.LENGTH_SHORT).show();

Napomena: ne zaboravi .show() na kraju, inace se ne prikaze. LENGTH_SHORT kratko, LENGTH_LONG duze.

---------------------------------------------
T2 - Tekst + broj (spojeno)
---------------------------------------------
    int n = 5;
    Toast.makeText(this, "U bazi: " + n, Toast.LENGTH_SHORT).show();

Napomena: broj se spaja sa + na tekst (automatski pretvori u tekst unutar Toast-a).

---------------------------------------------
T3 - Polje iz objekta (sa objektom)
---------------------------------------------
    Toast.makeText(this, post.title, Toast.LENGTH_LONG).show();
    Toast.makeText(this, "Naslov: " + post.title, Toast.LENGTH_LONG).show();

MENJAS: post.title -> polje objekta koje prikazujes.

---------------------------------------------
T4 - Iz callback-a (MainActivity.this, ne this)
---------------------------------------------
    // unutar onResponse:
    Toast.makeText(MainActivity.this, response.body().email, Toast.LENGTH_LONG).show();

Napomena: unutar new Callback (onResponse/onFailure) this znaci Callback, ne aktivnost.
    Zato MainActivity.this. Ovo je cesta greska "makeText(Callback, String, int)".

---------------------------------------------
T5 - Broj koji nije direktno tekst (String.valueOf)
---------------------------------------------
    Toast.makeText(this, String.valueOf(broj), Toast.LENGTH_SHORT).show();

Napomena: kad prikazujes goli broj (ne spojen sa tekstom), String.valueOf(broj) je najsigurnije.

---------------------------------------------
T6 - U promenljivu pa show (duza varijanta)
---------------------------------------------
    Toast t = Toast.makeText(this, "Tekst", Toast.LENGTH_SHORT);
    t.show();

Napomena: isto kao T1, samo razbijeno u dva reda. Cesce se pise skraceno (T1).

---------------------------------------------
T7 - Sveza vrednost u trenutku (racunaj TU, ne unapred)
---------------------------------------------
    // posle brisanja, racunaj broj TU pa prikazi:
    helper.obrisiPrvi();
    int ostalo = helper.prebroj();
    Toast.makeText(MainActivity.this, "Ostalo: " + ostalo, Toast.LENGTH_SHORT).show();

Napomena: ne racunaj broj u onCreate pa prikazuj kasnije (bio bi star). Racunaj bas pre Toast-a.

=============================================
GOTOV activity_main.xml (svi widgeti, uzmi sta treba)
=============================================
Kopiraj ceo, pa OBRISI widgete koji ti ne trebaju za zadatak. Svaki ima svoj id.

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
            android:text="Prvi TextView"
            android:textSize="18sp" />

        <TextView
            android:id="@+id/tvDrugi"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Drugi TextView"
            android:textSize="18sp" />

        <EditText
            android:id="@+id/etBroj"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Unesi broj"
            android:inputType="number" />

        <EditText
            android:id="@+id/etTekst"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Unesi tekst" />

        <Button
            android:id="@+id/dugme"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Dugme" />

        <Button
            android:id="@+id/dugmeB"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Dugme B" />

        <CheckBox
            android:id="@+id/cb"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Checkbox" />

        <CheckBox
            android:id="@+id/cb2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Checkbox 2" />

        <Switch
            android:id="@+id/sw"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Switch" />

        <ImageView
            android:id="@+id/slika"
            android:layout_width="200dp"
            android:layout_height="200dp" />

    </LinearLayout>

Napomena: id-jevi ovde (tvPrvi, tvDrugi, etBroj, etTekst, dugme, dugmeB, cb, cb2, sw, slika)
    poklapaju se sa primerima u ovom fajlu i u entitet fajlovima. Ako menjas id, promeni i u findViewById.

=============================================
KAKO DA PROCITAS ZADATAK -> KOJI WIDGET
=============================================

   "klikom na dugme"                 -> BUTTON (BTN1)
   "kada je cekiran / odcekiran"      -> CHECKBOX (CB1)
   "prvi put / drugi put cekiran"     -> CHECKBOX brojac (CB3)
   "prvi put, svaki sledeci"          -> CB4/CB5 ili SW4 (brojac ili zastavica)
   "switch on / off"                  -> SWITCH (SW1)
   "drugi put na on"                  -> SWITCH brojac == 2 (SW3/SW5)
   "kada se unese broj"               -> EDITTEXT TextWatcher (ET1)
   "prikazati u TextView / Toast"     -> TV / Toast (izlaz; Toast T1-T7)
   "prikazati poruku"                 -> TOAST (T1 tekst, T3 sa objektom, T4 iz callback-a)
   "prikazati sliku"                  -> IMAGEVIEW + Glide (IV1)

Pravilo: widget je OKIDAC (kada), metoda je AKCIJA (sta). Spoji ih: u telo listenera stavi poziv.
