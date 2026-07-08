=============================================
ENTITET: COMPANIES / FIRME (Retrofit + SQLite)
=============================================

Za zadatke sa FIRMAMA (endpoint /companies). Specificno: ima brojcana polja za max/filter
(marketCap, employeeCount) i tekstualna za filter (industry, country).
Opsta pravila: 00 PRAVILA. Nacini poziva: ENTITET_POSTS, OKIDACI. ClientUtils je lenient.

=============================================
PRAVI JSON JEDNE FIRME
=============================================

    {
      "id": 1,
      "name": "ABC Corporation",
      "address": "123 Main St",
      "zip": "12345",
      "country": "USA",
      "employeeCount": 100,
      "industry": "Technology",
      "marketCap": 1000000000,
      "domain": "abccorp.com",
      "logo": "...",
      "ceoName": "John Smith"
    }

Polja: id, employeeCount (int); marketCap (long, veliki broj!); name, country, industry,
domain, ceoName, address, zip (tekst). Nema donje crte -> @SerializedName nije potreban.

=============================================
FIKSNI DEO
=============================================

build.gradle: gson + retrofit + converter-gson, pa Sync.
AndroidManifest (iznad <application>): <uses-permission android:name="android.permission.INTERNET" />

---------------------------------------------
Company.java (model) - CEO FAJL (oba konstruktora)
---------------------------------------------

    package com.example.kolokvijum2;

    public class Company {
        public int id;
        public String name;
        public String country;
        public String industry;
        public int employeeCount;
        public long marketCap;
        public String ceoName;

        public Company() {
        }

        public Company(String name, String industry, long marketCap) {
            this.name = name;
            this.industry = industry;
            this.marketCap = marketCap;
        }
    }

Napomena: marketCap je long (milijarde prelaze int opseg). Uzmi samo polja koja koristis.

---------------------------------------------
ApiService.java (INTERFEJS) - CEO FAJL
---------------------------------------------

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.GET;
    import retrofit2.http.Path;

    public interface ApiService {

        @GET("companies")
        Call<ArrayList<Company>> getCompanies();

        @GET("companies/{id}")
        Call<Company> getCompany(@Path("id") int id);
    }

---------------------------------------------
ClientUtils.java - CEO FAJL (LENIENT)
---------------------------------------------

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

MainActivity kostur i activity_main.xml: isto kao ENTITET_POSTS.

=============================================
DEO A - RETROFIT (firme sa neta)
=============================================

---------------------------------------------
A1 - Dobavi sve + prebroj
---------------------------------------------
    private void sveFirme() {
        Call<ArrayList<Company>> call = ClientUtils.apiService.getCompanies();
        call.enqueue(new Callback<ArrayList<Company>>() {
            @Override
            public void onResponse(Call<ArrayList<Company>> call, Response<ArrayList<Company>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Toast.makeText(MainActivity.this, "Firmi: " + response.body().size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Company>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> sveFirme());

---------------------------------------------
A2 - Firma sa NAJVECIM marketCap (max)  [glavni scenario]
---------------------------------------------
    private void najvecaFirma() {
        Call<ArrayList<Company>> call = ClientUtils.apiService.getCompanies();
        call.enqueue(new Callback<ArrayList<Company>>() {
            @Override
            public void onResponse(Call<ArrayList<Company>> call, Response<ArrayList<Company>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    ArrayList<Company> lista = response.body();
                    if (!lista.isEmpty()) {
                        Company max = lista.get(0);
                        for (Company c : lista) {
                            if (c.marketCap > max.marketCap) {
                                max = c;
                            }
                        }
                        tvPrvi.setText(max.name);
                    }
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Company>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: c.marketCap -> polje za max (> za najveci, < za najmanji); max.name -> sta prikazujes.
    Isti obrazac za employeeCount (najvise zaposlenih).

---------------------------------------------
A3 - Filter po industriji (industry == "Technology")
---------------------------------------------
    private void poIndustriji(String industrija) {
        Call<ArrayList<Company>> call = ClientUtils.apiService.getCompanies();
        call.enqueue(new Callback<ArrayList<Company>>() {
            @Override
            public void onResponse(Call<ArrayList<Company>> call, Response<ArrayList<Company>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    StringBuilder sb = new StringBuilder();
                    int brojac = 0;
                    for (Company c : response.body()) {
                        if (c.industry.equals(industrija)) {
                            sb.append(c.name).append("\n");
                            brojac++;
                        }
                    }
                    tvPrvi.setText("Ima " + brojac + ":\n" + sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Company>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  poIndustriji("Technology");
MENJAS: c.industry -> polje; "Technology" -> vrednost. Za tekst .equals (NE ==).

---------------------------------------------
A4 - Firme preko praga (marketCap > prag)
---------------------------------------------
    private void velike(long prag) {
        Call<ArrayList<Company>> call = ClientUtils.apiService.getCompanies();
        call.enqueue(new Callback<ArrayList<Company>>() {
            @Override
            public void onResponse(Call<ArrayList<Company>> call, Response<ArrayList<Company>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    int brojac = 0;
                    for (Company c : response.body()) {
                        if (c.marketCap > prag) {
                            brojac++;
                        }
                    }
                    Toast.makeText(MainActivity.this, "Preko praga: " + brojac,
                            Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Company>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  velike(1000000000L);
MENJAS: c.marketCap > prag -> polje i znak; prag (L na kraju za long).

=============================================
DEO B - SQLITE (firme u bazi)
=============================================

---------------------------------------------
SQLiteHelper - deo (marketCap kao integer/long)
---------------------------------------------
    public static final String TABLE = "FIRME";
    public static final String COL_ID = "_id";
    public static final String COL_NAME = "name";
    public static final String COL_INDUSTRY = "industry";
    public static final String COL_MARKET_CAP = "market_cap";

    private static final String DB_CREATE = "create table " + TABLE + "("
            + COL_ID + " integer primary key autoincrement, "
            + COL_NAME + " text, "
            + COL_INDUSTRY + " text, "
            + COL_MARKET_CAP + " integer"
            + ")";

    public void sacuvajListu(List<Company> lista) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Company c : lista) {
            ContentValues v = new ContentValues();
            v.put(COL_NAME, c.name);
            v.put(COL_INDUSTRY, c.industry);
            v.put(COL_MARKET_CAP, c.marketCap);
            db.insert(TABLE, null, v);
        }
        db.close();
    }

    public int prebroj() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, null);
        int broj = c.getCount();
        c.close();
        db.close();
        return broj;
    }

    public Company vratiPrvi() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        Company f = null;
        if (c.moveToFirst()) {
            f = new Company(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_INDUSTRY)),
                    c.getLong(c.getColumnIndexOrThrow(COL_MARKET_CAP)));
        }
        c.close();
        db.close();
        return f;
    }

Napomena: marketCap se cita sa getLong (veliki broj). Za obrisiPrvi/obrisiPoslednji/vratiPoRedu/
vratiSve -> isto kao ENTITET_POSTS, Company umesto Post.

---------------------------------------------
B - Firma sa najvecim marketCap IZ BAZE (ORDER BY DESC LIMIT 1)
---------------------------------------------
    public Company najveca() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_MARKET_CAP + " DESC", "1");
        Company f = null;
        if (c.moveToFirst()) {
            f = new Company(
                    c.getString(c.getColumnIndexOrThrow(COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(COL_INDUSTRY)),
                    c.getLong(c.getColumnIndexOrThrow(COL_MARKET_CAP)));
        }
        c.close();
        db.close();
        return f;
    }

MENJAS: "DESC" -> "ASC" za najmanju; COL_MARKET_CAP -> druga kolona.

=============================================
DEO C - SPOJ
=============================================

---------------------------------------------
C1 - Dobavi sve i sacuvaj u bazu (+ broj)
---------------------------------------------
    private void dobaviPaSacuvajSve() {
        Call<ArrayList<Company>> call = ClientUtils.apiService.getCompanies();
        call.enqueue(new Callback<ArrayList<Company>>() {
            @Override
            public void onResponse(Call<ArrayList<Company>> call, Response<ArrayList<Company>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Company>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

---------------------------------------------
C2 - Dobavi, sacuvaj, pa prikazi najvecu firmu iz baze
---------------------------------------------
    // unutar onResponse, posle sacuvajListu:
    helper.sacuvajListu(response.body());
    Company max = helper.najveca();
    if (max != null) {
        tvPrvi.setText(max.name);
    }

Za ostale spojeve koristi obrazac iz ENTITET_POSTS DEO C, Company umesto Post.

=============================================
CESTE GRESKE (companies)
=============================================
1. marketCap pogresan/pukne -> koristi long i getLong (int puca preko ~2.1 milijarde).
2. industry poredis sa == -> za tekst .equals ili .contains.
3. ostalo (Toast MainActivity.this, uhvati povratnu vrednost, spoj u onResponse) -> vidi 00 PRAVILA.
