=============================================
LOKACIJA (geografska sirina i duzina)
=============================================

Za zadatke "prikazi lokaciju uredjaja (lat/long)". Skoro uvek: uzmi poslednju lokaciju i
prikazi latitude (sirina) i longitude (duzina) u TextView ili EditText, na neki okidac.

Koristimo FusedLocationProviderClient (Google, najlaksi nacin). Trazi dozvolu za lokaciju.

VAZNO (dozvole): lokacija je "opasna" dozvola -> mora u manifestu I runtime zahtev.
   Na API 30 postoje ACCESS_FINE_LOCATION i ACCESS_COARSE_LOCATION (nema promene kao notifikacije).

=============================================
FIKSNI DEO 1 - DODAVANJE BIBLIOTEKE
=============================================
build.gradle (Module: app), u dependencies, pa Sync:

    implementation 'com.google.android.gms:play-services-location:21.0.1'

Napomena: bez ove biblioteke FusedLocationProviderClient ne postoji.

=============================================
FIKSNI DEO 2 - DOZVOLE
=============================================

---------------------------------------------
AndroidManifest.xml (iznad <application>)
---------------------------------------------
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

---------------------------------------------
Runtime zahtev za dozvolu (u onCreate)
---------------------------------------------
    import android.Manifest;
    import android.content.pm.PackageManager;
    import androidx.core.app.ActivityCompat;
    import androidx.core.content.ContextCompat;

    // u onCreate:
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
            != PackageManager.PERMISSION_GRANTED) {
        ActivityCompat.requestPermissions(this,
                new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 100);
    }

Objasnjenje: proveri dozvolu; ako je nema, zatrazi. 100 je proizvoljan request code.
    Za kolokvijum dovoljno je zatraziti na pocetku (ne moras cekati odgovor pre citanja).

=============================================
FIKSNI DEO 3 - CLIENT I METODA ZA LOKACIJU
=============================================
Import: import com.google.android.gms.location.FusedLocationProviderClient;
        import com.google.android.gms.location.LocationServices;
        import android.location.Location;
        import android.annotation.SuppressLint;

Polje klase (IZNAD onCreate):

    private FusedLocationProviderClient klijent;

U onCreate (napravi klijenta):

    klijent = LocationServices.getFusedLocationProviderClient(this);

Metoda ISPOD onCreate (uzmi poslednju lokaciju i prikazi):

    @SuppressLint("MissingPermission")
    private void prikaziLokaciju() {
        klijent.getLastLocation().addOnSuccessListener(location -> {
            if (location != null) {
                double lat = location.getLatitude();
                double lon = location.getLongitude();
                tvPrvi.setText("Lat: " + lat + "\nLon: " + lon);
            } else {
                tvPrvi.setText("Lokacija nije dostupna");
            }
        });
    }

Objasnjenje:
    getLastLocation() vrati poslednju poznatu lokaciju (asinhrono, preko addOnSuccessListener).
    location.getLatitude() je sirina, getLongitude() je duzina. Oba su double.
    location moze biti null (ako uredjaj jos nema lokaciju) -> zato provera.
    @SuppressLint("MissingPermission") sklanja upozorenje (dozvolu smo trazili u onCreate).
MENJAS: tvPrvi -> gde prikazujes (TextView ili EditText); format teksta.

NAPOMENA za emulator: lokacija cesto vrati null dok je ne postavis.
    Extended controls (tri tacke pored emulatora) > Location > postavi tacku > Send. Pa proradi.

=============================================
SCENARIJI - PRIKAZ LAT/LONG
=============================================

---------------------------------------------
LOC1 - Prilikom pokretanja aplikacije (u TextView)
---------------------------------------------
    // u onCreate, na kraju:
    prikaziLokaciju();

Objasnjenje: cim se app pokrene, prikaze lat/long u TextView (metoda iz fiksnog dela).

---------------------------------------------
LOC2 - Na klik dugmeta
---------------------------------------------
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> prikaziLokaciju());

---------------------------------------------
LOC3 - Kada je checkbox cekiran
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            prikaziLokaciju();
        }
    });

---------------------------------------------
LOC4 - Switch on prikazi, off obrisi
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            prikaziLokaciju();
        } else {
            tvPrvi.setText("");
        }
    });

---------------------------------------------
LOC5 - Prikaz u EditText (umesto TextView)
---------------------------------------------
    @SuppressLint("MissingPermission")
    private void prikaziLokacijuUEditText() {
        klijent.getLastLocation().addOnSuccessListener(location -> {
            if (location != null) {
                etPolje.setText("Lat: " + location.getLatitude()
                        + ", Lon: " + location.getLongitude());
            }
        });
    }

Napomena: EditText se puni isto kao TextView, setText. etPolje -> tvoj EditText.

---------------------------------------------
LOC6 - Lat i Lon u DVA odvojena polja
---------------------------------------------
    klijent.getLastLocation().addOnSuccessListener(location -> {
        if (location != null) {
            tvLat.setText("Lat: " + location.getLatitude());
            tvLon.setText("Lon: " + location.getLongitude());
        }
    });

MENJAS: tvLat/tvLon -> tvoja dva polja.

---------------------------------------------
LOC7 - Zaokruzeno na 5 decimala (lepsi ispis)
---------------------------------------------
    klijent.getLastLocation().addOnSuccessListener(location -> {
        if (location != null) {
            String lat = String.format("%.5f", location.getLatitude());
            String lon = String.format("%.5f", location.getLongitude());
            tvPrvi.setText("Lat: " + lat + "\nLon: " + lon);
        }
    });

Objasnjenje: String.format("%.5f", broj) daje 5 decimala (koordinate su dugacke po defaultu).

=============================================
REALNI KOLOKVIJUM ZADACI (resenja)
=============================================

---------------------------------------------
LK1 - Prikazi lokaciju (lat/long) u TextView pri pokretanju
---------------------------------------------
    // u onCreate:
    prikaziLokaciju();   // (fiksni deo, puni tvPrvi sa Lat i Lon)

Napomena: to je tacno "unutar prvog TextView-a prikazati lat/long". Metoda iz fiksnog dela.

---------------------------------------------
LK2 - Drugo EditText onemoguceno; pri pokretanju u njemu lokacija
---------------------------------------------
xml (drugo EditText polje onemoguceno):

    <EditText
        android:id="@+id/etLokacija"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:enabled="false" />

    // u onCreate:
    prikaziLokacijuUEditText2();

    @SuppressLint("MissingPermission")
    private void prikaziLokacijuUEditText2() {
        klijent.getLastLocation().addOnSuccessListener(location -> {
            if (location != null) {
                etLokacija.setText("Lat: " + location.getLatitude()
                        + ", Lon: " + location.getLongitude());
            }
        });
    }

Objasnjenje: android:enabled="false" onemoguci polje (korisnik ne moze da kuca, samo prikaz).
    Pri pokretanju metoda upise lokaciju u to polje.
MENJAS: etLokacija -> tvoj EditText.

---------------------------------------------
LK3 - Kada se checkbox cekira DRUGI put, u drugom EditText-u lokacija
---------------------------------------------
    private int brojCekiranja = 0;   // POLJE iznad onCreate

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojCekiranja++;
            if (brojCekiranja == 2) {
                prikaziLokacijuUEditText2();   // upise lat/long u etLokacija
            }
        }
    });

Objasnjenje: brojCekiranja broji cekiranja; tek na drugi put (== 2) prikaze lokaciju.
    Metoda prikaziLokacijuUEditText2 je iz LK2.
MENJAS: == 2 -> koji put; etLokacija -> tvoje polje.

---------------------------------------------
LK4 - Lokacija na okidac pa i u Toast
---------------------------------------------
    @SuppressLint("MissingPermission")
    private void lokacijaToast() {
        klijent.getLastLocation().addOnSuccessListener(location -> {
            if (location != null) {
                Toast.makeText(MainActivity.this,
                        "Lat: " + location.getLatitude() + " Lon: " + location.getLongitude(),
                        Toast.LENGTH_LONG).show();
            }
        });
    }

Napomena: isto kao TextView, samo Toast. Unutar addOnSuccessListener koristi MainActivity.this.

=============================================
CESTE GRESKE (lokacija)
=============================================

1. FusedLocationProviderClient ne postoji -> fali biblioteka play-services-location (Fiksni deo 1).
2. App pukne pri citanju -> fali dozvola (manifest + runtime zahtev).
3. location je null -> uredjaj nema poslednju lokaciju. Na emulatoru postavi lokaciju
   (Extended controls > Location > Send). Uvek proveri if (location != null).
4. getLastLocation je asinhron -> vrednost citas UNUTAR addOnSuccessListener, ne odmah posle poziva.
5. Upozorenje "Missing permission" -> dodaj @SuppressLint("MissingPermission") na metodu (dozvolu imas).
6. Toast u addOnSuccessListener sa this -> koristi MainActivity.this.
7. Koordinate predugacke -> String.format("%.5f", ...) za par decimala (LOC7).

=============================================
KAKO DA PROCITAS ZADATAK -> STA RADIS
=============================================

   "prikazi lokaciju", "lat/long", "sirina i duzina"  -> prikaziLokaciju() (getLastLocation)
   "prilikom pokretanja"                              -> poziv u onCreate (LOC1/LK1)
   "na dugme / checkbox / switch"                     -> poziv u listeneru (LOC2/3/4)
   "u EditText"                                        -> setText na EditText (LOC5/LK2)
   "polje onemoguceno"                                -> android:enabled="false" (LK2)
   "drugi put cekiran"                                -> brojac == 2 (LK3)

Pravilo: uzmi lokaciju sa getLastLocation, procitaj getLatitude()/getLongitude() UNUTAR
    addOnSuccessListener, i prikazi (setText/Toast). Okidac odredjuje KADA se poziva metoda.
