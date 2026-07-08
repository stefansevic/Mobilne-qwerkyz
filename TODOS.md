=============================================
ENTITET: TODOS / ZADACI (Retrofit + SQLite)
=============================================

Za zadatke sa TODOS (endpoint /todos). Specificno: ima boolean polje completed (zavrseno/nezavrseno).
Opsta pravila: 00 PRAVILA. Nacini poziva: ENTITET_POSTS, sekcija OKIDACI. ClientUtils je lenient.

=============================================
PRAVI JSON JEDNOG TODO-a
=============================================

    {
      "userId": 3,
      "id": 1,
      "title": "Buy groceries",
      "completed": false
    }

Polja: userId, id (brojevi); title (tekst); completed (boolean true/false).
completed je BOOLEAN - to je glavna posebnost ovog entiteta (filter zavrseno/nezavrseno).

=============================================
FIKSNI DEO
=============================================

build.gradle: gson + retrofit + converter-gson, pa Sync.
AndroidManifest (iznad <application>): <uses-permission android:name="android.permission.INTERNET" />

---------------------------------------------
Todo.java (model) - CEO FAJL (oba konstruktora)
---------------------------------------------

    package com.example.kolokvijum2;

    public class Todo {
        public int userId;
        public int id;
        public String title;
        public boolean completed;

        public Todo() {
        }

        public Todo(String title, boolean completed) {
            this.title = title;
            this.completed = completed;
        }
    }

Napomena: completed je boolean. U bazi se cuva kao integer (0 = false, 1 = true), vidi DEO B.

---------------------------------------------
ApiService.java (INTERFEJS) - CEO FAJL
---------------------------------------------

    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.GET;
    import retrofit2.http.Path;

    public interface ApiService {

        @GET("todos")
        Call<ArrayList<Todo>> getTodos();

        @GET("todos/{id}")
        Call<Todo> getTodo(@Path("id") int id);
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

MainActivity kostur i activity_main.xml: isto kao ENTITET_POSTS (tacka 6 i 7).

=============================================
DEO A - RETROFIT (todos sa neta)
=============================================

---------------------------------------------
A1 - Dobavi sve + prebroj
---------------------------------------------
    private void sviTodos() {
        Call<ArrayList<Todo>> call = ClientUtils.apiService.getTodos();
        call.enqueue(new Callback<ArrayList<Todo>>() {
            @Override
            public void onResponse(Call<ArrayList<Todo>> call, Response<ArrayList<Todo>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Toast.makeText(MainActivity.this, "Todos: " + response.body().size(),
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Todo>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> sviTodos());

---------------------------------------------
A2 - SAMO ZAVRSENI (completed == true)  [glavni scenario]
---------------------------------------------
    private void samoZavrseni() {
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
                    tvPrvi.setText(sb.toString());
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Todo>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: if (t.completed) za zavrsene; if (!t.completed) za NEzavrsene.
Napomena: completed je boolean, pise se direktno u if (bez == true).

---------------------------------------------
A3 - KOLIKO je zavrseno (broj)
---------------------------------------------
    private void kolikoZavrseno() {
        Call<ArrayList<Todo>> call = ClientUtils.apiService.getTodos();
        call.enqueue(new Callback<ArrayList<Todo>>() {
            @Override
            public void onResponse(Call<ArrayList<Todo>> call, Response<ArrayList<Todo>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    int brojac = 0;
                    for (Todo t : response.body()) {
                        if (t.completed) {
                            brojac++;
                        }
                    }
                    Toast.makeText(MainActivity.this, "Zavrseno: " + brojac,
                            Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Todo>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

MENJAS: if (t.completed) -> uslov; brojac -> rezultat.

---------------------------------------------
A4 - Prvi / N-ti todo iz liste
---------------------------------------------
    // isto kao ENTITET_POSTS A3/A4, samo Todo i polje title:
    if (!lista.isEmpty()) {
        tvPrvi.setText(lista.get(0).title);
    }

MENJAS: get(0) -> get(2) treci, get(size()-1) poslednji; .title -> polje.

=============================================
DEO B - SQLITE (todos u bazi, boolean kao 0/1)
=============================================

---------------------------------------------
SQLiteHelper - deo (boolean se cuva kao integer)
---------------------------------------------
    public static final String TABLE = "TODOS";
    public static final String COL_ID = "_id";
    public static final String COL_TITLE = "title";
    public static final String COL_COMPLETED = "completed";
    public static final String COL_USER_ID = "user_id";

    private static final String DB_CREATE = "create table " + TABLE + "("
            + COL_ID + " integer primary key autoincrement, "
            + COL_TITLE + " text, "
            + COL_COMPLETED + " integer, "
            + COL_USER_ID + " integer"
            + ")";

    public void dodaj(Todo t) {
        SQLiteDatabase db = getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put(COL_TITLE, t.title);
        v.put(COL_COMPLETED, t.completed ? 1 : 0);   // boolean -> 0/1
        v.put(COL_USER_ID, t.userId);
        db.insert(TABLE, null, v);
        db.close();
    }

    public void sacuvajListu(List<Todo> lista) {
        SQLiteDatabase db = getWritableDatabase();
        db.delete(TABLE, null, null);
        for (Todo t : lista) {
            ContentValues v = new ContentValues();
            v.put(COL_TITLE, t.title);
            v.put(COL_COMPLETED, t.completed ? 1 : 0);
            v.put(COL_USER_ID, t.userId);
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

    public Todo vratiPrvi() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, null, null, null, null, COL_ID + " ASC", "1");
        Todo t = null;
        if (c.moveToFirst()) {
            boolean zavrsen = c.getInt(c.getColumnIndexOrThrow(COL_COMPLETED)) == 1;  // 0/1 -> boolean
            t = new Todo(
                    c.getString(c.getColumnIndexOrThrow(COL_TITLE)),
                    zavrsen);
        }
        c.close();
        db.close();
        return t;
    }

Objasnjenje boolean u bazi:
    SQLite nema pravi boolean tip. Cuvamo ga kao integer: true -> 1, false -> 0.
    Upis: v.put(COL_COMPLETED, t.completed ? 1 : 0);
    Citanje: boolean zavrsen = c.getInt(...) == 1;
    (t.completed ? 1 : 0 znaci: ako je completed true stavi 1, inace 0.)

Za obrisiPrvi/obrisiPoslednji/vratiPoRedu/vratiSve -> isto kao ENTITET_POSTS, Todo umesto Post.

---------------------------------------------
B - Prebroj zavrsene IZ BAZE (uslov completed = 1)
---------------------------------------------
    public int prebrojZavrsene() {
        SQLiteDatabase db = getReadableDatabase();
        Cursor c = db.query(TABLE, null, COL_COMPLETED + "=?",
                new String[]{"1"}, null, null, null);
        int broj = c.getCount();
        c.close();
        db.close();
        return broj;
    }

MENJAS: "1" -> "0" za nezavrsene.

=============================================
DEO C - SPOJ
=============================================

---------------------------------------------
C1 - Dobavi sve i sacuvaj u bazu (+ broj)
---------------------------------------------
    private void dobaviPaSacuvajSve() {
        Call<ArrayList<Todo>> call = ClientUtils.apiService.getTodos();
        call.enqueue(new Callback<ArrayList<Todo>>() {
            @Override
            public void onResponse(Call<ArrayList<Todo>> call, Response<ArrayList<Todo>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    helper.sacuvajListu(response.body());
                    int n = helper.prebroj();
                    tvPrvi.setText("U bazi: " + n);
                }
            }
            @Override
            public void onFailure(Call<ArrayList<Todo>> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

---------------------------------------------
C2 - Dobavi, sacuvaj, pa prikazi koliko zavrsenih iz baze
---------------------------------------------
    // unutar onResponse, posle sacuvajListu:
    helper.sacuvajListu(response.body());
    int zavrseno = helper.prebrojZavrsene();
    tvPrvi.setText("Zavrseno u bazi: " + zavrseno);

Za ostale spojeve koristi obrazac iz ENTITET_POSTS DEO C, Todo umesto Post.

=============================================
CESTE GRESKE (todos)
=============================================
1. completed poredis kao tekst -> to je boolean; if (t.completed) direktno (bez == true).
2. u bazi boolean -> cuvaj kao 0/1 (t.completed ? 1 : 0), citaj getInt(...) == 1.
3. ostalo (Toast MainActivity.this, uhvati povratnu vrednost, spoj u onResponse) -> vidi 00 PRAVILA.
