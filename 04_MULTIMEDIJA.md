=============================================
MULTIMEDIJA (zvuk, foto, video)
=============================================

Pokriva: snimanje zvuka (MediaRecorder), reprodukciju zvuka (MediaPlayer),
snimanje fotografije i videa (kamera preko Intent-a). Fiksni deo (dozvole, lokacije) je zajednicki.

VAZNO (API 30): snimanje zvuka trazi RUNTIME dozvolu (RECORD_AUDIO). Kamera preko Intent-a
   (ACTION_IMAGE_CAPTURE) NE trazi CAMERA dozvolu (druga aplikacija slika). Detalji u fiksnom delu.

=============================================
FIKSNI DEO 1 - DOZVOLE
=============================================

---------------------------------------------
AndroidManifest.xml (iznad <application>)
---------------------------------------------
    <uses-permission android:name="android.permission.RECORD_AUDIO" />

Napomena: za kameru preko Intent-a NE mora CAMERA dozvola. Ako je ipak deklarisi:
    <uses-permission android:name="android.permission.CAMERA" />
   onda MORAS i runtime da je trazis (kao RECORD_AUDIO dole). Bez deklaracije u manifestu,
   kamera preko ACTION_IMAGE_CAPTURE radi bez dozvole.

---------------------------------------------
Runtime dozvola za mikrofon (RECORD_AUDIO) - u onCreate
---------------------------------------------
    import android.Manifest;
    import android.content.pm.PackageManager;
    import androidx.core.app.ActivityCompat;
    import androidx.core.content.ContextCompat;

    // u onCreate:
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.RECORD_AUDIO)
            != PackageManager.PERMISSION_GRANTED) {
        ActivityCompat.requestPermissions(this,
                new String[]{Manifest.permission.RECORD_AUDIO}, 100);
    }

Objasnjenje: proveri da li imas dozvolu; ako nemas, zatrazi je (iskoci prozor korisniku).
    100 je proizvoljan broj (request code). Za snimanje zvuka OBAVEZNO, inace app pukne.
Napomena API 30: RECORD_AUDIO je "opasna" dozvola pa mora runtime (ovaj kod). Ovo je dovoljno
    za kolokvijum (ne moras cekati odgovor, samo zatrazi na pocetku).

=============================================
FIKSNI DEO 2 - GDE SE CUVA FAJL (lokacije)
=============================================

Cesto zadatak kaze "sacuvaj u cache" ili "u internu memoriju". Evo svih lokacija:

   getCacheDir()                 interni cache (privremeno)     /data/data/paket/cache
   getFilesDir()                 interna trajna memorija        /data/data/paket/files
   getExternalCacheDir()         eksterni cache                 na "SD" (deljeni) prostor app
   getExternalFilesDir(null)     eksterna trajna memorija       na "SD" prostor app

Putanja do fajla (primer za cache):

    String putanja = getCacheDir().getAbsolutePath() + "/snimak.3gp";

MENJAS: getCacheDir() -> getFilesDir() / getExternalCacheDir() / getExternalFilesDir(null) po zadatku.
    "snimak.3gp" -> ime fajla. Za sliku .jpg, za video .mp4, za zvuk .3gp.

Napomena: sve ove lokacije rade BEZ dodatnih dozvola (privatne su za app). Zato su najsigurnije
    za kolokvijum. "Sacuvaj u cache" -> getCacheDir(). "Sacuvaj u internu memoriju" -> getFilesDir().

=============================================
SNIMANJE ZVUKA (MediaRecorder)
=============================================
Import: import android.media.MediaRecorder;
Polja klase (IZNAD onCreate): MediaRecorder i putanja.

    private MediaRecorder recorder;
    private String putanja;

---------------------------------------------
REC1 - Pocni snimanje (u cache)
---------------------------------------------
    private void pocniSnimanje() {
        putanja = getCacheDir().getAbsolutePath() + "/snimak.3gp";
        recorder = new MediaRecorder();
        recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
        recorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
        recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
        recorder.setOutputFile(putanja);
        try {
            recorder.prepare();
            recorder.start();
            Toast.makeText(this, "Snimanje poceto", Toast.LENGTH_SHORT).show();
        } catch (Exception e) {
            Log.e("SNIMANJE", "Greska: " + e.getMessage());
        }
    }

Objasnjenje redom: izvor je mikrofon (MIC), format 3GP, enkoder AMR_NB, izlazni fajl je putanja.
    prepare() pripremi, start() pocne. Sve u try-catch jer prepare moze baciti gresku.
MENJAS: getCacheDir() -> druga lokacija; "snimak.3gp" -> ime fajla.

---------------------------------------------
REC2 - Zaustavi snimanje
---------------------------------------------
    private void zaustaviSnimanje() {
        if (recorder != null) {
            recorder.stop();
            recorder.release();
            recorder = null;
            Toast.makeText(this, "Snimanje zavrseno", Toast.LENGTH_SHORT).show();
        }
    }

Objasnjenje: stop() zaustavi, release() oslobodi resurse, postavi na null da znas da ne snima.
    Provera != null da ne pukne ako nije ni poceo.

---------------------------------------------
REC3 - Snimanje na DUGME (jedno pocni, drugo zaustavi)
---------------------------------------------
    // u onCreate:
    Button dugmePocni = findViewById(R.id.dugmePocni);
    dugmePocni.setOnClickListener(v -> pocniSnimanje());

    Button dugmeStop = findViewById(R.id.dugmeStop);
    dugmeStop.setOnClickListener(v -> zaustaviSnimanje());

---------------------------------------------
REC4 - Snimanje na CHECKBOX (cekiran snima, odcekiran staje)
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            pocniSnimanje();
        } else {
            zaustaviSnimanje();
        }
    });

Objasnjenje: cekiran -> pocni; odcekiran -> zaustavi. Cest obrazac.

---------------------------------------------
REC5 - Snimanje na SWITCH (on snima, off staje)
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            pocniSnimanje();
        } else {
            zaustaviSnimanje();
        }
    });

---------------------------------------------
REC6 - Snimi u INTERNU trajnu memoriju (files, ne cache)
---------------------------------------------
    // u pocniSnimanje, samo promeni liniju putanje:
    putanja = getFilesDir().getAbsolutePath() + "/snimak.3gp";

MENJAS: getFilesDir() za trajno; getExternalFilesDir(null) za eksterno.

---------------------------------------------
REC7 - Snimanje jedno dugme (toggle: prvi klik pocni, drugi zaustavi)
---------------------------------------------
    private boolean snima = false;   // POLJE iznad onCreate

    // u onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        if (!snima) {
            pocniSnimanje();
            snima = true;
            dugme.setText("Zaustavi");
        } else {
            zaustaviSnimanje();
            snima = false;
            dugme.setText("Snimaj");
        }
    });

Objasnjenje: jedno dugme menja funkciju. snima pamti da li je u toku. Menja i tekst dugmeta.

=============================================
REPRODUKCIJA ZVUKA (MediaPlayer)
=============================================
Import: import android.media.MediaPlayer;
Polje klase: private MediaPlayer player;

---------------------------------------------
PLAY1 - Pusti snimljeni fajl (sa putanje)
---------------------------------------------
    private void pustiSnimak() {
        try {
            player = new MediaPlayer();
            player.setDataSource(putanja);     // putanja gde je snimljeno (REC1)
            player.prepare();
            player.start();
        } catch (Exception e) {
            Log.e("PLAY", "Greska: " + e.getMessage());
        }
    }

Objasnjenje: setDataSource(putanja) kaze koji fajl; prepare() pripremi; start() pusti.
MENJAS: putanja -> gde je fajl. Ista putanja kao pri snimanju.

---------------------------------------------
PLAY2 - Pusti zvuk iz RESURSA (res/raw)
---------------------------------------------
Prvo: napravi folder res/raw i ubaci fajl (npr. zvuk.mp3).

    private void pustiIzResursa() {
        player = MediaPlayer.create(this, R.raw.zvuk);
        player.start();
    }

Objasnjenje: MediaPlayer.create(this, R.raw.zvuk) odmah ucita fajl iz res/raw (ne treba prepare).
MENJAS: R.raw.zvuk -> ime tvog fajla u res/raw.

---------------------------------------------
PLAY3 - Pauza / nastavak / stop
---------------------------------------------
    // pauza:
    if (player != null && player.isPlaying()) {
        player.pause();
    }

    // nastavak (posle pauze):
    if (player != null) {
        player.start();
    }

    // stop (kraj):
    if (player != null) {
        player.stop();
        player.release();
        player = null;
    }

Objasnjenje: pause() zaustavi privremeno; start() nastavi; stop()+release() potpuno zavrsi.

---------------------------------------------
PLAY4 - Ponavljanje (loop)
---------------------------------------------
    player = MediaPlayer.create(this, R.raw.zvuk);
    player.setLooping(true);      // vrti u krug
    player.start();

Objasnjenje: setLooping(true) vrti zvuk u beskonacno dok ga ne zaustavis.

---------------------------------------------
PLAY5 - Reprodukcija na DUGME
---------------------------------------------
    Button dugmePlay = findViewById(R.id.dugmePlay);
    dugmePlay.setOnClickListener(v -> pustiSnimak());

---------------------------------------------
PLAY6 - CHECKBOX: cekiran pusti, odcekiran zaustavi
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            pustiIzResursa();
        } else {
            if (player != null) {
                player.stop();
                player.release();
                player = null;
            }
        }
    });

---------------------------------------------
PLAY7 - SWITCH: on pusti (loop), off zaustavi
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            player = MediaPlayer.create(this, R.raw.zvuk);
            player.setLooping(true);
            player.start();
        } else {
            if (player != null) {
                player.stop();
                player.release();
                player = null;
            }
        }
    });

Objasnjenje: on pusti u petlji, off zaustavi. Cest zadatak ("dok je switch on svira muzika").

---------------------------------------------
PLAY8 - Snimi pa odmah pusti (spoj REC + PLAY)
---------------------------------------------
    // dugme1: pocniSnimanje();  dugme2: zaustaviSnimanje() pa pustiSnimak();
    Button dugmeStop = findViewById(R.id.dugmeStop);
    dugmeStop.setOnClickListener(v -> {
        zaustaviSnimanje();
        pustiSnimak();
    });

Objasnjenje: zaustavi snimanje pa odmah pusti isti fajl (ista putanja).

=============================================
FOTOGRAFIJA (kamera preko Intent-a)
=============================================
Import: import android.content.Intent; import android.provider.MediaStore; import android.graphics.Bitmap;
Ideja: pokreneS kameru (drugu app), ona slika, vrati ti sliku u onActivityResult.

---------------------------------------------
FOTO1 - Slikaj i prikazi u ImageView (thumbnail)
---------------------------------------------
    private static final int SLIKAJ = 1;   // POLJE iznad onCreate (request code)

    // pokreni kameru (npr. na dugme):
    private void slikaj() {
        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        startActivityForResult(intent, SLIKAJ);
    }

    // rezultat se vraca ovde (metoda u MainActivity):
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == SLIKAJ && resultCode == RESULT_OK && data != null) {
            Bitmap slika = (Bitmap) data.getExtras().get("data");
            imageView.setImageBitmap(slika);
        }
    }

Objasnjenje: ACTION_IMAGE_CAPTURE otvori kameru. Kad slikas, u onActivityResult stize mala slika
    (thumbnail) u data. get("data") je Bitmap koji stavis u ImageView.
POZIV: na dugme:  dugme.setOnClickListener(v -> slikaj());
MENJAS: imageView -> id tvog ImageView-a.
Napomena: onActivityResult je zastareo ali radi i najcesce se uci. RESULT_OK znaci da je slikano.

---------------------------------------------
FOTO2 - Slikaj na CHECKBOX
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            slikaj();
        }
    });

---------------------------------------------
FOTO3 - Slikaj na SWITCH on
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            slikaj();
        }
    });

---------------------------------------------
FOTO4 - Sacuvaj sliku (thumbnail) u CACHE kao fajl
---------------------------------------------
    import java.io.FileOutputStream;

    // u onActivityResult, posle uzimanja Bitmap slika:
    Bitmap slika = (Bitmap) data.getExtras().get("data");
    imageView.setImageBitmap(slika);
    try {
        String putanjaSlike = getCacheDir().getAbsolutePath() + "/slika.jpg";
        FileOutputStream fos = new FileOutputStream(putanjaSlike);
        slika.compress(Bitmap.CompressFormat.JPEG, 100, fos);
        fos.close();
        Toast.makeText(this, "Slika sacuvana", Toast.LENGTH_SHORT).show();
    } catch (Exception e) {
        Log.e("FOTO", "Greska: " + e.getMessage());
    }

Objasnjenje: Bitmap se snima u fajl preko compress (JPEG, kvalitet 100). getCacheDir za cache.
MENJAS: getCacheDir() -> getFilesDir() za trajno; "slika.jpg" -> ime; JPEG -> PNG ako treba.

---------------------------------------------
FOTO5 - Slikaj, sacuvaj u cache, pa prikazi iz fajla
---------------------------------------------
    import android.graphics.BitmapFactory;

    // ucitaj nazad iz sacuvanog fajla (npr. na drugo dugme):
    String putanjaSlike = getCacheDir().getAbsolutePath() + "/slika.jpg";
    Bitmap ucitana = BitmapFactory.decodeFile(putanjaSlike);
    imageView.setImageBitmap(ucitana);

Objasnjenje: BitmapFactory.decodeFile ucita sliku iz fajla nazad u Bitmap za prikaz.

=============================================
VIDEO (kamera preko Intent-a)
=============================================
Import: import android.net.Uri; import android.widget.VideoView;

---------------------------------------------
VID1 - Snimi video i pusti u VideoView
---------------------------------------------
    private static final int SNIMI_VIDEO = 2;   // POLJE iznad onCreate

    private void snimiVideo() {
        Intent intent = new Intent(MediaStore.ACTION_VIDEO_CAPTURE);
        startActivityForResult(intent, SNIMI_VIDEO);
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == SNIMI_VIDEO && resultCode == RESULT_OK && data != null) {
            Uri videoUri = data.getData();
            videoView.setVideoURI(videoUri);
            videoView.start();
        }
    }

Objasnjenje: ACTION_VIDEO_CAPTURE otvori kameru za video. Rezultat je Uri (adresa videa).
    setVideoURI + start() pusti ga u VideoView.
POZIV: na dugme:  dugme.setOnClickListener(v -> snimiVideo());
MENJAS: videoView -> id tvog VideoView-a.

xml za VideoView:

    <VideoView
        android:id="@+id/videoView"
        android:layout_width="match_parent"
        android:layout_height="300dp" />

---------------------------------------------
VID2 - Snimi video na CHECKBOX / SWITCH
---------------------------------------------
    // checkbox:
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            snimiVideo();
        }
    });

    // switch: isto, if (isChecked) snimiVideo();

---------------------------------------------
VID3 - Kontrole za video (play/pause dugme)
---------------------------------------------
    Button dugmePlay = findViewById(R.id.dugmePlay);
    dugmePlay.setOnClickListener(v -> {
        if (videoView.isPlaying()) {
            videoView.pause();
        } else {
            videoView.start();
        }
    });

Objasnjenje: jedno dugme pusti/pauzira video, po tome da li vec svira.

=============================================
KADA VISE OKIDACA (kombinacije za multimediju)
=============================================

---------------------------------------------
KOMB1 - Dugme snima, checkbox pusti (zvuk)
---------------------------------------------
    dugme.setOnClickListener(v -> {
        if (recorder == null) pocniSnimanje();
        else zaustaviSnimanje();
    });

    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) pustiSnimak();
    });

---------------------------------------------
KOMB2 - Switch on snima, off zaustavi pa pusti
---------------------------------------------
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            pocniSnimanje();
        } else {
            zaustaviSnimanje();
            pustiSnimak();
        }
    });

Objasnjenje: dok je switch on snima; kad se ugasi zaustavi i odmah pusti snimljeno.

---------------------------------------------
KOMB3 - Prvi klik slikaj, drugi klik snimi video
---------------------------------------------
    private int brojKlikova = 0;   // POLJE iznad onCreate

    dugme.setOnClickListener(v -> {
        brojKlikova++;
        if (brojKlikova == 1) {
            slikaj();
        } else {
            snimiVideo();
        }
    });

=============================================
FIKSNI DEO 3 - SERVIS ZA MUZIKU (Service)
=============================================
Servis je komponenta koja radi u pozadini (npr. svira muziku i kad promenis ekran).
Zadatak "checkbox pokrece servis koji svira melodiju" trazi bas ovo.

---------------------------------------------
Korak 1: napravi klasu MuzikaServis (novi fajl)
---------------------------------------------
    package com.example.kolokvijum2;

    import android.app.Service;
    import android.content.Intent;
    import android.media.MediaPlayer;
    import android.os.IBinder;
    import androidx.annotation.Nullable;

    public class MuzikaServis extends Service {

        private MediaPlayer player;

        @Override
        public int onStartCommand(Intent intent, int flags, int startId) {
            player = MediaPlayer.create(this, R.raw.zvuk);   // fajl iz res/raw
            player.setLooping(true);                          // repeat
            player.start();
            return START_STICKY;
        }

        @Override
        public void onDestroy() {
            super.onDestroy();
            if (player != null) {
                player.stop();
                player.release();
                player = null;
            }
        }

        @Nullable
        @Override
        public IBinder onBind(Intent intent) {
            return null;   // ne koristimo bind, vracamo null
        }
    }

Objasnjenje: onStartCommand se pozove kad pokrenes servis; tu pustas muziku u petlji.
    onDestroy se pozove kad zaustavis servis; tu zaustavis muziku. onBind vraca null (ne treba nam).
MENJAS: R.raw.zvuk -> tvoj fajl u res/raw.

---------------------------------------------
Korak 2: prijavi servis u AndroidManifest.xml
---------------------------------------------
GDE: UNUTAR <application> ... </application> (pored <activity>):

    <service android:name=".MuzikaServis" />

Napomena: bez ovoga servis se ne pokrece (app pukne ili nista). Obavezno.

---------------------------------------------
Korak 3: pokreni / zaustavi servis iz MainActivity
---------------------------------------------
    import android.content.Intent;

    // pokreni:
    Intent i = new Intent(this, MuzikaServis.class);
    startService(i);

    // zaustavi:
    stopService(new Intent(this, MuzikaServis.class));

=============================================
REALNI KOLOKVIJUM ZADACI (resenja)
=============================================

---------------------------------------------
RK1 - ImageButton slika, prikazi u ImageView, svaka zamena -> ziroskop X,Y,Z u Toast
---------------------------------------------
Trazi: kamera + ziroskop. Klasa implementira SensorEventListener, pamti poslednji X,Y,Z,
    a posle svake slike ih prikaze u Toast.

    // deklaracija: public class MainActivity extends AppCompatActivity implements SensorEventListener
    private SensorManager sensorManager;
    private Sensor ziroskop;
    private float gx, gy, gz;                 // poslednje vrednosti ziroskopa
    private static final int SLIKAJ = 1;

    // u onCreate:
    ImageButton ib = findViewById(R.id.imageButton);
    ib.setOnClickListener(v -> {
        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        startActivityForResult(intent, SLIKAJ);
    });

    sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
    ziroskop = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);

    // registracija ziroskopa:
    @Override
    protected void onResume() {
        super.onResume();
        if (ziroskop != null) {
            sensorManager.registerListener(this, ziroskop, SensorManager.SENSOR_DELAY_NORMAL);
        }
    }
    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }
    @Override
    public void onSensorChanged(SensorEvent event) {
        gx = event.values[0];
        gy = event.values[1];
        gz = event.values[2];
    }
    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) { }

    // rezultat slike:
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == SLIKAJ && resultCode == RESULT_OK && data != null) {
            Bitmap slika = (Bitmap) data.getExtras().get("data");
            imageView.setImageBitmap(slika);
            Toast.makeText(this, "X: " + gx + " Y: " + gy + " Z: " + gz,
                    Toast.LENGTH_LONG).show();
        }
    }

Objasnjenje: ziroskop stalno azurira gx/gy/gz. Kad slikas i zamenis sliku, prikazes te vrednosti.
    ImageButton u xml: <ImageButton android:id="@+id/imageButton" .../>

---------------------------------------------
RK2 - Play/Pause: dugme menja tekst (Pause dok svira, Play dok pauzirano)
---------------------------------------------
    private MediaPlayer player;

    // u onCreate:
    player = MediaPlayer.create(this, R.raw.zvuk);

    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        if (player.isPlaying()) {
            player.pause();
            dugme.setText("Play");
        } else {
            player.start();
            dugme.setText("Pause");
        }
    });

Objasnjenje: ako svira -> pauza + tekst "Play"; ako ne svira -> start + tekst "Pause".
    isPlaying() proverava da li trenutno svira.

---------------------------------------------
RK3 - Checkbox pokrece SERVIS koji svira melodiju na repeat
---------------------------------------------
Zahteva MuzikaServis (Fiksni deo 3) i <service> u manifestu.

    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        Intent i = new Intent(MainActivity.this, MuzikaServis.class);
        if (isChecked) {
            startService(i);        // pokreni servis (svira na repeat)
        } else {
            stopService(i);         // zaustavi servis
        }
    });

Objasnjenje: cekiran -> startService (muzika u pozadini na repeat); odcekiran -> stopService.
    Repeat je vec u servisu (setLooping(true)).

---------------------------------------------
RK4 - EditText: ukuca "kamera" -> pokreni kameru, sliku u ImageView
---------------------------------------------
    private static final int SLIKAJ = 1;

    // u onCreate (TextWatcher na etTekst):
    etTekst.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            if (s.toString().equals("kamera")) {
                Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
                startActivityForResult(intent, SLIKAJ);
            }
        }
        @Override public void afterTextChanged(Editable s) { }
    });

    // onActivityResult (prikazi sliku):
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == SLIKAJ && resultCode == RESULT_OK && data != null) {
            Bitmap slika = (Bitmap) data.getExtras().get("data");
            imageView.setImageBitmap(slika);
        }
    }

Objasnjenje: cim uneti tekst bude tacno "kamera", pokrece se kamera. equals za poredjenje teksta.
MENJAS: "kamera" -> rec koju zadatak trazi; etTekst -> tvoj EditText.

---------------------------------------------
RK5 - Checkbox cekiran svira zvuk: switch on repeat, switch off jednom
---------------------------------------------
    private MediaPlayer player;

    CheckBox cb = findViewById(R.id.cb);
    Switch sw = findViewById(R.id.sw);

    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            player = MediaPlayer.create(this, R.raw.zvuk);
            if (sw.isChecked()) {
                player.setLooping(true);      // switch on -> repeat
            } else {
                player.setLooping(false);     // switch off -> jednom
            }
            player.start();
        } else {
            if (player != null) {
                player.stop();
                player.release();
                player = null;
            }
        }
    });

Objasnjenje: checkbox pokrece zvuk; a switch odlucuje da li je repeat (on) ili jednom (off).
    sw.isChecked() cita trenutno stanje switcha u tom trenutku.

---------------------------------------------
RK6 - Broj karaktera == 5 cekiraj checkbox; > 5 default slika
---------------------------------------------
    // u onCreate (TextWatcher na etTekst):
    etTekst.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            int broj = s.length();               // broj ukucanih karaktera
            if (broj == 5) {
                cb.setChecked(true);             // cekiraj checkbox programski
            } else if (broj > 5) {
                imageView.setImageResource(R.drawable.default_slika);
            }
        }
        @Override public void afterTextChanged(Editable s) { }
    });

Objasnjenje: s.length() je broj karaktera. cb.setChecked(true) cekira checkbox iz koda.
    setImageResource(R.drawable.ime) stavlja sliku iz res/drawable.
MENJAS: default_slika -> ime tvoje slike u res/drawable (bez ekstenzije, mala slova).

---------------------------------------------
RK7 - Checkbox cekiran pokrene kameru; slika -> ImageView + odcekiraj cb + ziroskop u TextView
---------------------------------------------
    // deklaracija implements SensorEventListener; polja gx, gy, gz kao u RK1
    private static final int SLIKAJ = 1;

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
            startActivityForResult(intent, SLIKAJ);
        }
    });

    // onActivityResult:
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == SLIKAJ && resultCode == RESULT_OK && data != null) {
            Bitmap slika = (Bitmap) data.getExtras().get("data");
            imageView.setImageBitmap(slika);
            cb.setChecked(false);                                  // odcekiraj checkbox
            tvDrugi.setText("X: " + gx + " Y: " + gy + " Z: " + gz);   // ziroskop u TextView
        }
    }

Objasnjenje: checkbox cekiran -> kamera. Kad se slika prihvati: prikazi je, odcekiraj checkbox
    (setChecked(false)), i upisi ziroskop X,Y,Z u drugi TextView. Ziroskop se cita kao u RK1.
Napomena: gx,gy,gz dolaze iz onSensorChanged (registruj ziroskop kao u RK1).

---------------------------------------------
RK8 - Snimi pa sacuvaj u cache pa pusti (pun tok zvuka)
---------------------------------------------
    // dugme1 pocniSnimanje(); dugme2:
    dugmeStop.setOnClickListener(v -> {
        zaustaviSnimanje();     // stane i sacuva na putanju (cache)
        pustiSnimak();          // odmah pusti sa iste putanje
    });

Napomena: kombinacija REC + PLAY; snimak je vec u cache (putanja iz REC1).

=============================================
CESTE GRESKE (multimedija)
=============================================

1. Snimanje zvuka pukne odmah -> fali RECORD_AUDIO dozvola (manifest + runtime zahtev).
2. recorder.stop() pukne -> zvao si stop pre start, ili dva puta. Proveri recorder != null.
3. MediaPlayer ne svira fajl -> pogresna putanja (mora ista kao pri snimanju).
4. Zaboravis release() -> resursi ostanu zauzeti; posle stop uvek release + null.
5. onActivityResult ne reaguje -> pogresan requestCode ili resultCode nije RESULT_OK.
6. Slika je mala/mutna -> preko Intent-a stize thumbnail; puna slika trazi FileProvider (slozenije).
7. res/raw ne postoji -> napravi folder raw pod res, pa ubaci fajl (bez velikih slova u imenu).
8. Toast/UI u callback-u -> koristi this (u ovim metodama si u aktivnosti, this radi).
9. Servis se ne pokrece -> fali <service android:name=".MuzikaServis" /> u manifestu.
10. Servis muzika ne staje -> zaustavi u onDestroy (stop+release); stopService ga poziva.
11. cb.setChecked(...) opet okine listener -> normalno; ako smeta, proveri stanje pre akcije.
12. default slika ne radi -> slika mora u res/drawable, ime bez ekstenzije i bez velikih slova.

=============================================
KAKO DA PROCITAS ZADATAK -> STA KORISTIS
=============================================

   "snimi zvuk", "snimanje glasa"          -> MediaRecorder (REC1-REC7)
   "pusti zvuk", "reprodukuj", "sviraj"     -> MediaPlayer (PLAY1-PLAY8)
   "zvuk iz resursa/aplikacije"             -> MediaPlayer.create + R.raw (PLAY2)
   "ponavljaj", "u krug", "loop"            -> setLooping(true) (PLAY4)
   "slikaj", "fotografija", "kamera"        -> ACTION_IMAGE_CAPTURE (FOTO1)
   "prikazi sliku u ImageView"              -> setImageBitmap (FOTO1)
   "sacuvaj sliku u cache/memoriju"         -> compress + getCacheDir/getFilesDir (FOTO4)
   "snimi video"                            -> ACTION_VIDEO_CAPTURE (VID1)
   "pusti video"                            -> VideoView setVideoURI + start (VID1)
   "servis svira muziku", "u pozadini"      -> Service (Fiksni deo 3, RK3)
   "ImageButton pokrece kameru"             -> ImageButton + ACTION_IMAGE_CAPTURE (RK1)
   "Play/Pause menja tekst dugmeta"         -> isPlaying + setText (RK2)
   "ukuca kamera pokreni kameru"            -> TextWatcher equals + kamera (RK4)
   "default slika"                          -> setImageResource(R.drawable...) (RK6)
   "cekiraj/odcekiraj iz koda"              -> cb.setChecked(true/false) (RK6, RK7)

Pravilo: okidac (dugme/checkbox/switch) je KADA; MediaRecorder/MediaPlayer/kamera je STA.
    Lokacija (cache/files) se bira putanjom (getCacheDir/getFilesDir). Zvuk .3gp, slika .jpg, video .mp4.
