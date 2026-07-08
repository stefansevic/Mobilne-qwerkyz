=============================================
SENZORI (proximity, akcelerometar, svetlost...)
=============================================

Za zadatke sa senzorima. Svi senzori rade po ISTOM obrascu:
   1. uzmi SensorManager i senzor
   2. napravi SensorEventListener (onSensorChanged)
   3. registruj listener (pocni slusanje), odjavi kad ne treba (prestani)
   4. u onSensorChanged citas vrednosti iz event.values[...]

Razlika izmedju senzora je samo: KOJI senzor uzmes (Sensor.TYPE_...) i STA znace values.

Kategorije (iz literature):
   Pozicije:  MAGNETIC_FIELD, PROXIMITY
   Pokreta:   ACCELEROMETER, GRAVITY, GYROSCOPE, LINEAR_ACCELERATION, ROTATION_VECTOR
   Okruzenja: AMBIENT_TEMPERATURE, LIGHT, PRESSURE, RELATIVE_HUMIDITY

Napomena za emulator: neki senzori ne postoje na svakom telefonu/emulatoru. Proximity i svetlost
   se mogu simulirati u emulatoru (Extended controls > Virtual sensors). Akcelerometar takodje.

=============================================
FIKSNI DEO (isti za SVAKI senzor)
=============================================

Postoje dva nacina da MainActivity bude listener. Koristi NACIN 1 (klasa implementira listener),
najcesci je i najkraci.
# KAKO OKINUTI SENZOR:

## STAVITI OVO U IF SEKCIJU NEKOG OKIDACA (sw,cb,btn,..)
'''


 sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);


 
'''
---------------------------------------------
NACIN 1 - MainActivity implementira SensorEventListener
---------------------------------------------
GDE: MainActivity. Dodaj "implements SensorEventListener" u deklaraciju klase.
    Android Studio ce traziti da dodas dve metode: onSensorChanged i onAccuracyChanged.

    package com.example.kolokvijum2;

    import android.hardware.Sensor;
    import android.hardware.SensorEvent;
    import android.hardware.SensorEventListener;
    import android.hardware.SensorManager;
    import android.os.Bundle;
    import android.widget.TextView;
    import android.widget.Toast;
    import androidx.appcompat.app.AppCompatActivity;

    public class MainActivity extends AppCompatActivity implements SensorEventListener {

        private SensorManager sensorManager;
        private Sensor senzor;
        private TextView tvPrvi;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            tvPrvi = findViewById(R.id.tvPrvi);

            // 1) uzmi SensorManager
            sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
            // 2) uzmi konkretan senzor (OVDE menjas tip senzora)
            senzor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }

        // 3) registracija: pocni slusanje kad je app u prvom planu
        @Override
        protected void onResume() {
            super.onResume();
            if (senzor != null) {
                sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
            }
        }

        // 4) odjava: prestani da slusas kad app ode u pozadinu (stedi bateriju)
        @Override
        protected void onPause() {
            super.onPause();
            sensorManager.unregisterListener(this);
        }

        // 5) OVDE stizu vrednosti senzora
        @Override
        public void onSensorChanged(SensorEvent event) {
            float vrednost = event.values[0];
            tvPrvi.setText("Vrednost: " + vrednost);
        }

        @Override
        public void onAccuracyChanged(Sensor sensor, int accuracy) {
            // obicno prazno, mora da postoji
        }
    }

STA MENJAS za drugi senzor:
    - u onCreate:  Sensor.TYPE_PROXIMITY  ->  tip koji treba (TYPE_ACCELEROMETER, TYPE_LIGHT...)
    - u onSensorChanged:  sta radis sa event.values[...]

Objasnjenje kljucnih delova:
    getSystemService(SENSOR_SERVICE) daje SensorManager (glavni za senzore).
    getDefaultSensor(TIP) daje konkretan senzor. Ako telefon nema taj senzor, vrati null (zato provera).
    registerListener pocinje slusanje; unregisterListener zaustavlja.
    onSensorChanged se poziva SVAKI put kad se vrednost promeni; tu su podaci u event.values.
    SENSOR_DELAY_NORMAL je brzina osvezavanja (ima i FASTEST, GAME, UI).

=============================================
SENSOR TIPOVI (sta stavis u getDefaultSensor)
=============================================

   PROXIMITY            Sensor.TYPE_PROXIMITY            values[0] = razdaljina (blizu/daleko)
   ACCELEROMETER        Sensor.TYPE_ACCELEROMETER        values[0,1,2] = x, y, z ubrzanje
   LIGHT                Sensor.TYPE_LIGHT                values[0] = osvetljenje (lux)
   GYROSCOPE            Sensor.TYPE_GYROSCOPE            values[0,1,2] = rotacija oko x, y, z
   MAGNETIC_FIELD       Sensor.TYPE_MAGNETIC_FIELD       values[0,1,2] = magnetno polje x, y, z
   GRAVITY              Sensor.TYPE_GRAVITY              values[0,1,2] = gravitacija x, y, z
   LINEAR_ACCELERATION  Sensor.TYPE_LINEAR_ACCELERATION  values[0,1,2] = ubrzanje bez gravitacije
   ROTATION_VECTOR      Sensor.TYPE_ROTATION_VECTOR      values[0,1,2] = vektor rotacije
   AMBIENT_TEMPERATURE  Sensor.TYPE_AMBIENT_TEMPERATURE  values[0] = temperatura (C)
   PRESSURE             Sensor.TYPE_PRESSURE             values[0] = pritisak (hPa)
   RELATIVE_HUMIDITY    Sensor.TYPE_RELATIVE_HUMIDITY    values[0] = vlaznost (%)

Pravilo: senzori sa JEDNOM vrednoscu (proximity, light, temp, pressure, humidity) -> values[0].
    Senzori sa TRI ose (accelerometer, gyroscope, magnetic, gravity...) -> values[0], [1], [2].

=============================================
OKIDANJE SENZORA (kako se "poziva") - VAZNO
=============================================

Senzor se NE poziva kao obicna metoda. onSensorChanged se pokrece SAM, stalno, DOK je senzor
registrovan. Zato "poziv" kod senzora znaci: KADA pocinjes da slusas (registerListener) i
KADA prestajes (unregisterListener). To stavljas na okidac (onCreate/checkbox/switch/dugme).

Kad slusa -> onSensorChanged se okida sam pri svakoj promeni. Kad ne slusa -> nista.

Pretpostavka za sve dole: u onCreate su vec uzeti sensorManager i senzor (fiksni deo):

    sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
    senzor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);   // ili drugi tip

---------------------------------------------
O-START - PRI POKRETANJU (slusaj sve vreme dok je app otvoren)
---------------------------------------------
Registruj u onResume, odjavi u onPause. Ovo je "samo prilikom pokretanja / stalno".

    @Override
    protected void onResume() {
        super.onResume();
        if (senzor != null) {
            sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
        }
    }
    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }

---------------------------------------------
O-CB - CHECKBOX (cekiran slusaj, odcekiran prestani)
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });

---------------------------------------------
O-CB2 - CHECKBOX DRUGI put cekiran (pocni slusanje tek tad)
---------------------------------------------
    private int brojCekiranja = 0;   // POLJE iznad onCreate

    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojCekiranja++;
            if (brojCekiranja == 2) {
                sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
            }
        }
    });

MENJAS: == 2 -> koji put.

---------------------------------------------
O-SW - SWITCH (on slusaj, off prestani)
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });

---------------------------------------------
O-SW2 - SWITCH DRUGI put on (pocni slusanje tek na drugi on)
---------------------------------------------
    private int brojOn = 0;   // POLJE iznad onCreate

    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojOn++;
            if (brojOn == 2) {
                sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
            }
        }
    });

---------------------------------------------
O-BTN - DUGME (pocni na klik) i toggle (jedan klik start, drugi stop)
---------------------------------------------
    // samo start na klik:
    dugme.setOnClickListener(v ->
        sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL));

    // toggle (jedan klik pocni, sledeci prestani):
    private boolean slusa = false;   // POLJE
    dugme.setOnClickListener(v -> {
        if (!slusa) {
            sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
            slusa = true;
        } else {
            sensorManager.unregisterListener(this);
            slusa = false;
        }
    });

VAZNO: sve gore vaze za SVAKI senzor i svaki scenario (PROX1-5, ACC1-4, LIGHT1-3, GYRO1-6...).
    Razlika je samo koji senzor uzmes (getDefaultSensor) i sta radis u onSensorChanged.
    Ispod svake senzor sekcije pise POZIV koji od ovih okidaca vazi.

=============================================
PROXIMITY (blizina) - primeri
=============================================
values[0] je razdaljina. Kod vecine telefona: 0 = nesto je BLIZU, veci broj (maxRange) = DALEKO.
Cesto se koristi kao "blizu/daleko" (near/far), ne kao tacna razdaljina.

POZIV (vazi za SVE PROX1-5; u onCreate uzmi TYPE_PROXIMITY, pa okidac iz OKIDANJE SENZORA):
    senzor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
    pri pokretanju / stalno:  registruj u onResume (O-START)
    checkbox cekiran/odcekiran:  O-CB;   checkbox drugi put:  O-CB2
    switch on/off:  O-SW;   switch drugi put on:  O-SW2
    dugme:  O-BTN
Kad je registrovan, onSensorChanged (dole) radi sam.

---------------------------------------------
PROX1 - Ispisi vrednost u TextView
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float razdaljina = event.values[0];
        tvPrvi.setText("Proximity: " + razdaljina);
    }

---------------------------------------------
PROX2 - Blizu / daleko (najcesce)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float razdaljina = event.values[0];
        if (razdaljina == 0) {
            tvPrvi.setText("BLIZU");
        } else {
            tvPrvi.setText("DALEKO");
        }
    }

Objasnjenje: 0 znaci da je nesto prekrilo senzor (blizu). Vece od 0 -> daleko.
    Sigurnija provera: if (razdaljina < senzor.getMaximumRange()) -> blizu.
MENJAS: sta radis u granama (Toast, promena boje, poziv metode).

---------------------------------------------
PROX3 - Kad je blizu, promeni pozadinu / uradi akciju
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.values[0] == 0) {
            getWindow().getDecorView().setBackgroundColor(android.graphics.Color.RED);
        } else {
            getWindow().getDecorView().setBackgroundColor(android.graphics.Color.WHITE);
        }
    }

MENJAS: akcija u granama (npr. dobavi podatke, upisi u bazu, Toast).

---------------------------------------------
PROX4 - Kad je blizu, pozovi metodu (npr. dobavi postove)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.values[0] == 0) {
            sviPostovi();   // bilo koja metoda iz entitet fajlova
        }
    }

Napomena: onSensorChanged se poziva cesto; ako zoves Retrofit, pazi da se ne poziva stalno.
    Resenje: zastavica (boolean) da se okine samo jednom dok je blizu (vidi PROX5).

---------------------------------------------
PROX5 - Okini SAMO jednom pri priblizavanju (zastavica)
---------------------------------------------
    private boolean biloBlizu = false;   // POLJE iznad onCreate

    @Override
    public void onSensorChanged(SensorEvent event) {
        boolean blizu = event.values[0] == 0;
        if (blizu && !biloBlizu) {
            // okini akciju JEDNOM (npr. dobavi i upisi)
            biloBlizu = true;
        } else if (!blizu) {
            biloBlizu = false;
        }
    }

Objasnjenje: akcija se desi tek kad predje iz "daleko" u "blizu", jednom, ne stalno.

=============================================
ACCELEROMETER (ubrzanje/pokret) - primeri
=============================================
values[0]=x, values[1]=y, values[2]=z. Meri ubrzanje po tri ose (ukljucuje gravitaciju).
Telefon miruje na stolu: z je oko 9.8 (gravitacija). Trese se -> vrednosti naglo skacu.

POZIV (vazi za SVE ACC1-4; u onCreate uzmi TYPE_ACCELEROMETER, pa okidac iz OKIDANJE SENZORA):
    senzor = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
    pri pokretanju / stalno:  O-START;   checkbox:  O-CB / O-CB2
    switch:  O-SW / O-SW2;   dugme:  O-BTN

---------------------------------------------
ACC1 - Ispisi x, y, z
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = event.values[0];
        float y = event.values[1];
        float z = event.values[2];
        tvPrvi.setText("x: " + x + "\ny: " + y + "\nz: " + z);
    }

---------------------------------------------
ACC2 - Detekcija TRESENJA (shake)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = event.values[0];
        float y = event.values[1];
        float z = event.values[2];
        double ukupno = Math.sqrt(x * x + y * y + z * z);
        if (ukupno > 25) {                    // prag za tresenje
            Toast.makeText(this, "Treslo se!", Toast.LENGTH_SHORT).show();
        }
    }

Objasnjenje: kad se telefon trese, ukupno ubrzanje naglo poraste. Prag ~25 hvata tresenje
    (miran telefon je oko 9.8). MENJAS: prag; akcija kad se protrese.

---------------------------------------------
ACC3 - Tresenje pozove metodu (dobavi/obrisi)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        double ukupno = Math.sqrt(
                event.values[0] * event.values[0] +
                event.values[1] * event.values[1] +
                event.values[2] * event.values[2]);
        if (ukupno > 25) {
            sviPostovi();   // ili helper.obrisiSve(), po zadatku
        }
    }

Napomena: kao proximity, moze da se okine vise puta brzo. Za jednom po tresenju koristi zastavicu
    ili proveri vreme od poslednjeg tresenja.

---------------------------------------------
ACC4 - Nagib (koja osa najveca)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = event.values[0];
        float y = event.values[1];
        if (x > 5) {
            tvPrvi.setText("Nagnut desno");
        } else if (x < -5) {
            tvPrvi.setText("Nagnut levo");
        } else {
            tvPrvi.setText("Ravno");
        }
    }

MENJAS: osa (x/y) i pragovi; tekst/akcija.

=============================================
LIGHT (osvetljenje) - primeri
=============================================
values[0] je osvetljenje u luks (lux). Mrak ~0, sobno ~100-500, jako svetlo/sunce -> hiljade.

POZIV (vazi za SVE LIGHT1-3; u onCreate uzmi TYPE_LIGHT, pa okidac iz OKIDANJE SENZORA):
    senzor = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT);
    pri pokretanju / stalno:  O-START;   checkbox:  O-CB / O-CB2
    switch:  O-SW / O-SW2;   dugme:  O-BTN

---------------------------------------------
LIGHT1 - Ispisi lux
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float lux = event.values[0];
        tvPrvi.setText("Svetlo: " + lux + " lx");
    }

---------------------------------------------
LIGHT2 - Mrak / svetlo (prag)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float lux = event.values[0];
        if (lux < 10) {
            tvPrvi.setText("MRAK");
        } else {
            tvPrvi.setText("SVETLO");
        }
    }

MENJAS: prag (10); tekst/akcija.

---------------------------------------------
LIGHT3 - Kad je mrak, promeni pozadinu na crno (dark)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.values[0] < 10) {
            getWindow().getDecorView().setBackgroundColor(android.graphics.Color.BLACK);
        } else {
            getWindow().getDecorView().setBackgroundColor(android.graphics.Color.WHITE);
        }
    }

=============================================
GYROSCOPE / MAGNETIC / GRAVITY (tri ose) - primeri
=============================================
Svi rade kao akcelerometar (values[0,1,2]), samo drugi tip senzora i znacenje.

POZIV (isto kao ostali; u onCreate uzmi odgovarajuci tip, pa okidac iz OKIDANJE SENZORA):
    magnetno:  senzor = sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD);
    ziroskop:  Sensor.TYPE_GYROSCOPE;   gravitacija:  Sensor.TYPE_GRAVITY
    pa okidac O-START / O-CB / O-SW / O-BTN (kao gore).

---------------------------------------------
GYRO1 - Ispisi rotaciju (ziroskop)
---------------------------------------------
    // senzor = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("Rotacija x: " + event.values[0] +
                "\ny: " + event.values[1] +
                "\nz: " + event.values[2]);
    }

---------------------------------------------
MAG1 - Magnetno polje (magnetometar)
---------------------------------------------
    // senzor = sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD);
    @Override
    public void onSensorChanged(SensorEvent event) {
        float ukupno = (float) Math.sqrt(
                event.values[0] * event.values[0] +
                event.values[1] * event.values[1] +
                event.values[2] * event.values[2]);
        tvPrvi.setText("Magnetno polje: " + ukupno);
    }

Napomena: ukupna jacina magnetnog polja je koren zbira kvadrata tri ose (kao vektor).

---------------------------------------------
TEMP1 - Temperatura / pritisak / vlaznost (jedna vrednost)
---------------------------------------------
    // senzor = sensorManager.getDefaultSensor(Sensor.TYPE_AMBIENT_TEMPERATURE);
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("Temperatura: " + event.values[0] + " C");
    }

Napomena: isto za PRESSURE (values[0] hPa) i RELATIVE_HUMIDITY (values[0] %). Samo tip i tekst.

=============================================
GYROSCOPE (ziroskop) - detaljno, po osama
=============================================
Ziroskop meri ugaonu brzinu (rotaciju) oko tri ose, u radijanima u sekundi.
values[0] = rotacija oko X ose, values[1] = oko Y ose, values[2] = oko Z ose.
Telefon miran -> sve tri oko 0. Okreces ga -> osa oko koje se okrece skoci.

POZIV (vazi za SVE GYRO1-6; u onCreate uzmi TYPE_GYROSCOPE, pa okidac iz OKIDANJE SENZORA):
    senzor = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
    pri pokretanju / stalno:  O-START;   checkbox:  O-CB / O-CB2
    switch:  O-SW / O-SW2;   dugme:  O-BTN

U onCreate uzmi ziroskop:

    senzor = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);

---------------------------------------------
GYRO2 - Ispisi X, Y, Z u tri reda (najcesce)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = event.values[0];
        float y = event.values[1];
        float z = event.values[2];
        tvPrvi.setText("X: " + x + "\nY: " + y + "\nZ: " + z);
    }

Objasnjenje: "\n" prelama u novi red, pa svaka osa ide u svoj red.
MENJAS: tekst oznaka (X/Y/Z); ako treba u tri odvojena TextView-a vidi GYRO3.

---------------------------------------------
GYRO3 - Svaka osa u SVOJ TextView
---------------------------------------------
    // u activity_main.xml tri TextView-a: tvX, tvY, tvZ.
    // polja u onCreate: tvX = findViewById(R.id.tvX); (isto tvY, tvZ)

    @Override
    public void onSensorChanged(SensorEvent event) {
        tvX.setText("X: " + event.values[0]);
        tvY.setText("Y: " + event.values[1]);
        tvZ.setText("Z: " + event.values[2]);
    }

MENJAS: id-jeve TextView-ova.

---------------------------------------------
GYRO4 - Zaokruzi vrednosti (lepsi ispis, 2 decimale)
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        String x = String.format("%.2f", event.values[0]);
        String y = String.format("%.2f", event.values[1]);
        String z = String.format("%.2f", event.values[2]);
        tvPrvi.setText("X: " + x + "\nY: " + y + "\nZ: " + z);
    }

Objasnjenje: String.format("%.2f", broj) daje broj sa 2 decimale (npr. 0.05 umesto 0.04998732).
    Cist ispis, cesto trazeno.

---------------------------------------------
GYRO5 - Detektuj oko KOJE ose se najvise okrece
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = Math.abs(event.values[0]);
        float y = Math.abs(event.values[1]);
        float z = Math.abs(event.values[2]);
        if (x > y && x > z) {
            tvPrvi.setText("Rotacija oko X");
        } else if (y > x && y > z) {
            tvPrvi.setText("Rotacija oko Y");
        } else {
            tvPrvi.setText("Rotacija oko Z");
        }
    }

Objasnjenje: Math.abs uzima apsolutnu vrednost (rotacija moze biti + ili -). Najveca osa = glavna rotacija.
MENJAS: tekst/akcija po osi.

---------------------------------------------
GYRO6 - Okretanje preko praga pozove akciju
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        if (Math.abs(event.values[2]) > 2) {     // brzo okretanje oko Z
            Toast.makeText(this, "Okrenuto!", Toast.LENGTH_SHORT).show();
        }
    }

MENJAS: osa (values[2]); prag (2); akcija.

=============================================
GRAVITY / LINEAR_ACCELERATION / ROTATION_VECTOR
=============================================
Sve tri ose (values[0,1,2]), rade kao akcelerometar/ziroskop, samo drugi tip i znacenje.

---------------------------------------------
GRAV1 - Gravitacija po osama
---------------------------------------------
    // senzor = sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY);
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("Gx: " + event.values[0] +
                "\nGy: " + event.values[1] +
                "\nGz: " + event.values[2]);
    }

Objasnjenje: gravitacija po osama. Telefon ravno na stolu -> Gz oko 9.8, ostalo oko 0.

---------------------------------------------
LINACC1 - Linearno ubrzanje (bez gravitacije)
---------------------------------------------
    // senzor = sensorManager.getDefaultSensor(Sensor.TYPE_LINEAR_ACCELERATION);
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("X: " + event.values[0] +
                "\nY: " + event.values[1] +
                "\nZ: " + event.values[2]);
    }

Objasnjenje: kao akcelerometar, ali BEZ gravitacije (miran telefon -> sve oko 0, lakse za pokret).

---------------------------------------------
ROTVEC1 - Rotacioni vektor
---------------------------------------------
    // senzor = sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR);
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("x: " + event.values[0] +
                "\ny: " + event.values[1] +
                "\nz: " + event.values[2]);
    }

Napomena: GRAVITY, LINEAR_ACCELERATION, ROTATION_VECTOR su softverski/hardverski senzori
    (iz literature). Kod je isti kao za tri ose, menjas samo tip senzora.

=============================================
POVEZIVANJE SA UI (checkbox, switch, button, tv)
=============================================

Ovde je caka: umesto da slusas senzor stalno (onResume/onPause), cesto zadatak trazi da slusanje
POCNE/STANE na widget (checkbox, switch), ili da se vrednost prikaze na klik/u TextView.

VAZNO: da bi ovo radilo, senzor i sensorManager su POLJA klase, a listener registrujes/odjavljujes
u telu widgeta. Ako koristis ovaj nacin, NE moras registrovati u onResume (ili kombinuj po zadatku).

---------------------------------------------
UI1 - Checkbox cekiran POCNI slusanje, odcekiran PRESTANI
---------------------------------------------
    // u onCreate (senzor i sensorManager vec uzeti):
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });

Objasnjenje: cekiran -> pocni slusanje (registruj); odcekiran -> prestani (odjavi).
    onSensorChanged radi samo dok je registrovan.

---------------------------------------------
UI2 - Switch on POCNI, off PRESTANI
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });

Napomena: identicno kao checkbox (isti listener). "kada je switch on slusaj senzor".

---------------------------------------------
UI3 - Dugme: prikazi TRENUTNU vrednost (jednokratno citanje)
---------------------------------------------
Senzor nema "procitaj sad" - vrednost stize kroz onSensorChanged. Trik: cuvaj poslednju vrednost
u polje, pa je dugme samo prikaze.

    private float poslednjaVrednost = 0;   // POLJE iznad onCreate

    @Override
    public void onSensorChanged(SensorEvent event) {
        poslednjaVrednost = event.values[0];   // stalno pamti poslednju
    }

    // u onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        tvPrvi.setText("Trenutno: " + poslednjaVrednost);   // dugme samo prikaze
    });

Objasnjenje: onSensorChanged stalno azurira poslednjaVrednost; klik je samo procita i prikaze.

---------------------------------------------
UI4 - TextView se stalno azurira vrednoscu senzora
---------------------------------------------
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("Vrednost: " + event.values[0]);
    }

Napomena: dok je listener registrovan, TextView se osvezava sam pri svakoj promeni.

---------------------------------------------
UI5 - Senzor okida Retrofit/bazu (npr. blizu -> dobavi i upisi)
---------------------------------------------
    private boolean biloBlizu = false;   // POLJE iznad onCreate

    @Override
    public void onSensorChanged(SensorEvent event) {
        boolean blizu = event.values[0] == 0;
        if (blizu && !biloBlizu) {
            dobaviPaSacuvajSve();   // metoda iz entitet fajla (DEO C)
            biloBlizu = true;
        } else if (!blizu) {
            biloBlizu = false;
        }
    }

Objasnjenje: spoj senzora i Retrofit/SQLite. Zastavica da se dobavljanje ne poziva stalno.
MENJAS: uslov senzora; metoda koja se okida.

---------------------------------------------
UI6 - Checkbox bira KOJI senzor da slusa
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        sensorManager.unregisterListener(this);   // prvo odjavi stari
        if (isChecked) {
            senzor = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT);
        } else {
            senzor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }
        sensorManager.registerListener(this, senzor, SensorManager.SENSOR_DELAY_NORMAL);
    });

Objasnjenje: menja koji senzor se slusa u zavisnosti od checkboxa.

=============================================
GOTOVI SCENARIJI: X,Y,Z NA OKIDAC (ZIROSKOP)
=============================================
Kompletni primeri: prikaz ocitavanja ziroskopa po X, Y, Z na razne okidace.
Za SVE vazi ista deklaracija i polja (menja se samo NACIN okidanja):

    // deklaracija klase:
    public class MainActivity extends AppCompatActivity implements SensorEventListener

    // POLJA (iznad onCreate):
    private SensorManager sensorManager;
    private Sensor ziroskop;
    private TextView tvPrvi;

    // U onCreate (uvek):
    sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
    ziroskop = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
    tvPrvi = findViewById(R.id.tvPrvi);

    // onAccuracyChanged (uvek, prazna):
    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) { }

---------------------------------------------
ZIRO-1 - PRILIKOM POKRETANJA (stalno u TextView)
---------------------------------------------
Sta menjas: dodaj onResume/onPause (registracija) i onSensorChanged (ispis). Nema widgeta.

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
        tvPrvi.setText("X: " + event.values[0] +
                "\nY: " + event.values[1] +
                "\nZ: " + event.values[2]);
    }

Kako radi: cim se app pokrene, ziroskop je registrovan, pa onSensorChanged stalno puni tvPrvi.

---------------------------------------------
ZIRO-2 - CHECKBOX cekiran POCNI prikaz, odcekiran STANI
---------------------------------------------
Sta menjas: u onCreate dodaj checkbox listener (registruj/odjavi); dodaj onSensorChanged (ispis).
    NEMA onResume/onPause (registraciju kontrolise checkbox).

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, ziroskop, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });

    // ISPOD onCreate:
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("X: " + event.values[0] +
                "\nY: " + event.values[1] +
                "\nZ: " + event.values[2]);
    }

Kako radi: cekiran -> pocinje slusanje, tvPrvi se puni. Odcekiran -> prestaje, prikaz staje.

---------------------------------------------
ZIRO-3 - CHECKBOX: prikazi X,Y,Z bas U TRENUTKU (cekiranja i odcekiranja)
---------------------------------------------
Sta menjas: ziroskop stalno registrovan (onResume/onPause), onSensorChanged PAMTI u gx,gy,gz,
    a checkbox samo prikaze te vrednosti u trenutku. Dodaj polja gx,gy,gz.

    // POLJA (iznad onCreate): private float gx, gy, gz;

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

    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            tvPrvi.setText("Cekiran -> X: " + gx + " Y: " + gy + " Z: " + gz);
        } else {
            tvPrvi.setText("Odcekiran -> X: " + gx + " Y: " + gy + " Z: " + gz);
        }
    });

Kako radi: onSensorChanged stalno azurira gx,gy,gz. Klik na checkbox samo procita trenutne
    vrednosti i prikaze. Ovo je "kad odcekiram prikazi X,Y,Z" (grana else).

---------------------------------------------
ZIRO-4 - SWITCH on POCNI prikaz, off STANI
---------------------------------------------
Sta menjas: isto kao ZIRO-2, samo Switch umesto CheckBox (isti listener).

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, ziroskop, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });

    // ISPOD onCreate onSensorChanged (ispis X,Y,Z) - isto kao ZIRO-2.

Kako radi: on -> slusa i prikazuje; off -> staje.

---------------------------------------------
ZIRO-5 - DUGME prikazi trenutne X,Y,Z (snapshot na klik)
---------------------------------------------
Sta menjas: ziroskop stalno registrovan (onResume/onPause), pamti gx,gy,gz (kao ZIRO-3),
    a dugme prikaze u tvPrvi na klik.

    // POLJA: private float gx, gy, gz;  (+ onResume/onPause/onSensorChanged kao ZIRO-3)

    // u onCreate:
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        tvPrvi.setText("X: " + gx + "\nY: " + gy + "\nZ: " + gz);
    });

Kako radi: onSensorChanged pamti; klik prikaze poslednje vrednosti.

=============================================
GOTOVI SCENARIJI: X,Y,Z NA OKIDAC (AKCELEROMETAR)
=============================================
Identicno kao ziroskop, SAMO promeniS tip senzora u onCreate:

    private Sensor akcelerometar;
    akcelerometar = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

Svuda dole gde je pisalo ziroskop -> koristi akcelerometar. values[0,1,2] su x,y,z ubrzanje.

---------------------------------------------
ACC-1 - PRILIKOM POKRETANJA (stalno u TextView)
---------------------------------------------
    @Override
    protected void onResume() {
        super.onResume();
        if (akcelerometar != null) {
            sensorManager.registerListener(this, akcelerometar, SensorManager.SENSOR_DELAY_NORMAL);
        }
    }
    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }
    @Override
    public void onSensorChanged(SensorEvent event) {
        tvPrvi.setText("X: " + event.values[0] +
                "\nY: " + event.values[1] +
                "\nZ: " + event.values[2]);
    }

---------------------------------------------
ACC-2 - CHECKBOX cekiran POCNI, odcekiran STANI
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, akcelerometar, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });
    // onSensorChanged (ispis X,Y,Z) isto kao ACC-1.

---------------------------------------------
ACC-3 - CHECKBOX: prikazi X,Y,Z u trenutku (cekiranja/odcekiranja)
---------------------------------------------
    // POLJA: private float ax, ay, az;
    // onResume/onPause registruju akcelerometar (kao ACC-1)
    @Override
    public void onSensorChanged(SensorEvent event) {
        ax = event.values[0];
        ay = event.values[1];
        az = event.values[2];
    }
    // u onCreate:
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            tvPrvi.setText("Cekiran -> X: " + ax + " Y: " + ay + " Z: " + az);
        } else {
            tvPrvi.setText("Odcekiran -> X: " + ax + " Y: " + ay + " Z: " + az);
        }
    });

---------------------------------------------
ACC-4 - SWITCH on POCNI, off STANI
---------------------------------------------
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            sensorManager.registerListener(this, akcelerometar, SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            sensorManager.unregisterListener(this);
        }
    });
    // onSensorChanged (ispis X,Y,Z) isto kao ACC-1.

---------------------------------------------
ACC-5 - DUGME prikazi trenutne X,Y,Z (snapshot)
---------------------------------------------
    // POLJA: private float ax, ay, az;  (+ onResume/onPause/onSensorChanged kao ACC-3)
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        tvPrvi.setText("X: " + ax + "\nY: " + ay + "\nZ: " + az);
    });

=============================================
KRATKO: KOJI SCENARIO ZA STA
=============================================
   "prikazi stalno / pri pokretanju"        -> ZIRO-1 / ACC-1 (onResume + onSensorChanged setText)
   "cekiran pocni, odcekiran stani"         -> ZIRO-2 / ACC-2 (register/unregister na checkbox)
   "kad odcekiram prikazi X,Y,Z"            -> ZIRO-3 / ACC-3 (pamti gx,gy,gz; prikazi u grani else)
   "switch on prikaz, off stani"            -> ZIRO-4 / ACC-4
   "na dugme prikazi trenutne X,Y,Z"        -> ZIRO-5 / ACC-5 (snapshot)

Razlika dva pristupa:
   STALNO (ZIRO-2/4): register na okidac, onSensorChanged setText -> prikaz se azurira dok slusa.
   SNAPSHOT (ZIRO-3/5): stalno registrovan, pamti u polja, okidac prikaze trenutne -> jednom, u tom casu.
Za "kad odcekiram" najprirodniji je SNAPSHOT (ZIRO-3): vrednosti se pamte, a odcekiranje ih prikaze.

=============================================
NOTIFIKACIJE (za zadatak shake -> notifikacija)
=============================================
Notifikacija je poruka u statusnoj traci. Cest zadatak: shake -> posalji notifikaciju.

VAZNO (API 30): na API 30 NE postoji dozvola POST_NOTIFICATIONS (ona je tek od API 33).
   Zato na API 30 NE trazis runtime dozvolu za notifikacije. Samo napravis kanal i posaljes.
   (Ako bi bio API 33+, trebalo bi zatraziti POST_NOTIFICATIONS, ali kod tebe je API 30 pa NE.)

---------------------------------------------
Fiksni deo: napravi kanal (u onCreate) i metodu za slanje
---------------------------------------------
    import android.app.NotificationChannel;
    import android.app.NotificationManager;
    import androidx.core.app.NotificationCompat;

    // u onCreate: napravi kanal jednom
    NotificationChannel kanal = new NotificationChannel(
            "kanal1", "Moj kanal", NotificationManager.IMPORTANCE_DEFAULT);
    NotificationManager nm = getSystemService(NotificationManager.class);
    nm.createNotificationChannel(kanal);

    // metoda ISPOD onCreate: posalji notifikaciju
    private void posaljiNotifikaciju(String tekst) {
        NotificationCompat.Builder b = new NotificationCompat.Builder(this, "kanal1")
                .setSmallIcon(android.R.drawable.ic_dialog_info)
                .setContentTitle("Obavestenje")
                .setContentText(tekst)
                .setAutoCancel(true);
        NotificationManager nm = getSystemService(NotificationManager.class);
        nm.notify(1, b.build());
    }

Objasnjenje:
    NotificationChannel je "grupa" notifikacija; pravi se jednom (u onCreate). "kanal1" je id.
    NotificationCompat.Builder gradi notifikaciju: ikonica, naslov, tekst. setAutoCancel(true)
    znaci da nestane kad je korisnik dodirne. nm.notify(1, ...) je prikaze; 1 je id notifikacije.
    setSmallIcon MORA da postoji, inace se ne prikaze; android.R.drawable.ic_dialog_info je ugradjena.
MENJAS: tekst, naslov; "kanal1" ostaje isti gde god koristis.

=============================================
ZADATAK: ACCELEROMETER + SHAKE -> NOTIFIKACIJA
=============================================

---------------------------------------------
SHAKE1 - Dobavi akcelerometar i registruj obradjivac (tacka 1)
---------------------------------------------
    // deklaracija: public class MainActivity ... implements SensorEventListener
    private SensorManager sensorManager;
    private Sensor akcelerometar;

    // u onCreate:
    sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
    akcelerometar = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

    // registracija (obradjivac dogadjaja):
    @Override
    protected void onResume() {
        super.onResume();
        if (akcelerometar != null) {
            sensorManager.registerListener(this, akcelerometar, SensorManager.SENSOR_DELAY_NORMAL);
        }
    }
    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }

Napomena: u literaturi pise TYPE_ACCELERATION, ali u kodu je Sensor.TYPE_ACCELEROMETER (tacan naziv).

---------------------------------------------
SHAKE2 - Detekcija shake -> notifikacija "Shake detektovan!" (tacka 2)
---------------------------------------------
    private boolean vecPoslato = false;   // POLJE, da ne salje 100 notifikacija odjednom

    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = event.values[0];
        float y = event.values[1];
        float z = event.values[2];
        double ukupno = Math.sqrt(x * x + y * y + z * z);
        if (ukupno > 25) {
            if (!vecPoslato) {
                posaljiNotifikaciju("Shake detektovan!");
                vecPoslato = true;
            }
        } else {
            vecPoslato = false;   // reset kad se smiri
        }
    }
    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) { }

Objasnjenje: kad ukupno ubrzanje predje prag (25) -> shake. posaljiNotifikaciju iz fiksnog dela.
    vecPoslato sprecava da se posalje gomila notifikacija dok traje jedno tresenje.
MENJAS: prag (25); tekst notifikacije.

---------------------------------------------
SHAKE3 - Jos jedan senzor po izboru u TextView (tacka 3)
---------------------------------------------
Dodaj drugi senzor (npr. svetlost) uz akcelerometar. Registruj OBA.

    private Sensor svetlost;

    // u onCreate:
    svetlost = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT);

    // u onResume, registruj i njega:
    if (svetlost != null) {
        sensorManager.registerListener(this, svetlost, SensorManager.SENSOR_DELAY_NORMAL);
    }

    // u onSensorChanged razlikuj koji senzor je javio (event.sensor.getType()):
    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.sensor.getType() == Sensor.TYPE_ACCELEROMETER) {
            double ukupno = Math.sqrt(
                    event.values[0] * event.values[0] +
                    event.values[1] * event.values[1] +
                    event.values[2] * event.values[2]);
            if (ukupno > 25) {
                posaljiNotifikaciju("Shake detektovan!");
            }
        } else if (event.sensor.getType() == Sensor.TYPE_LIGHT) {
            tvPrvi.setText("Svetlo: " + event.values[0] + " lx");
        }
    }

Objasnjenje: kad slusas VISE senzora istim listenerom, u onSensorChanged proveris
    event.sensor.getType() da znas koji je javio, pa razdvojis logiku.
MENJAS: TYPE_LIGHT -> drugi senzor po izboru; sta prikazujes u TextView.

---------------------------------------------
SHAKE4 - Shake -> Toast umesto notifikacije (varijanta)
---------------------------------------------
    // u onSensorChanged, umesto posaljiNotifikaciju:
    if (ukupno > 25) {
        Toast.makeText(this, "Shake detektovan!", Toast.LENGTH_SHORT).show();
    }

Napomena: ako zadatak trazi Toast (ne notifikaciju), samo zameni poziv. Sve ostalo isto.

---------------------------------------------
SHAKE5 - Shake -> pozovi Retrofit/bazu
---------------------------------------------
    if (ukupno > 25 && !vecPoslato) {
        dobaviPaSacuvajSve();   // metoda iz entitet fajla
        vecPoslato = true;
    }

Napomena: shake moze da okine bilo sta (dobavljanje, brisanje...), ne samo notifikaciju.

=============================================
CESTE GRESKE (senzori)
=============================================

1. Zaboravis implements SensorEventListener -> onSensorChanged nema gde; klasa mora ga implementirati.
2. Zaboravis registerListener -> onSensorChanged se nikad ne pozove (nista se ne desava).
3. Ne odjavis (unregister) -> senzor radi u pozadini, trosi bateriju (na kolokvijumu manje bitno,
   ali profesor voli onPause unregister).
4. getDefaultSensor vrati null (telefon/emulator nema senzor) -> proveri if (senzor != null).
5. Mesas values: senzor sa jednom vrednoscu koristi samo values[0]; tri ose values[0,1,2].
6. onSensorChanged se poziva jako cesto -> ako zoves Retrofit, koristi zastavicu (PROX5/UI5).
7. onAccuracyChanged mora da postoji (prazna metoda) iako je ne koristis.
8. Notifikacija se ne prikaze -> fali setSmallIcon (obavezna) ili nije napravljen kanal.
9. Na API 30 NE trazis POST_NOTIFICATIONS (ne postoji do API 33); samo kanal + notify.
10. Shake salje gomilu notifikacija -> koristi zastavicu (vecPoslato) da okine jednom po tresenju.
11. Vise senzora, jedan listener -> u onSensorChanged proveri event.sensor.getType().

=============================================
KAKO DA PROCITAS ZADATAK -> KOJI SENZOR
=============================================

   "blizina", "priblizi ruku", "prekrij senzor"    -> PROXIMITY (values[0], 0=blizu)
   "protresi", "tresenje", "pokret", "ubrzanje"     -> ACCELEROMETER (shake, ACC2)
   "svetlo", "mrak", "osvetljenje"                  -> LIGHT (values[0] lux)
   "rotacija", "okretanje"                          -> GYROSCOPE (values[0,1,2])
   "magnetno polje", "kompas"                       -> MAGNETIC_FIELD (values[0,1,2])
   "temperatura"                                    -> AMBIENT_TEMPERATURE (values[0])
   "pritisak"                                       -> PRESSURE (values[0])
   "vlaznost"                                       -> RELATIVE_HUMIDITY (values[0])

Pravilo: senzor je OKIDAC (kada/koliko), a sta radis (TextView, Toast, Retrofit, baza) je AKCIJA
    u onSensorChanged. Povezivanje sa checkbox/switch: registruj/odjavi listener u listeneru widgeta.
