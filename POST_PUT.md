=============================================
POST i PUT (dodavanje i azuriranje) + SQLite
=============================================

Za zadatke koji traze slanje na server: POST (dodaj novo) i PUT (izmeni postojece).
Vazi za svaki entitet (Post, Comment, User...). U primerima je Comment/Post; zameni model i endpoint.

Opsta pravila: 00 PRAVILA. Nacini poziva (dugme/checkbox/switch/EditText): ENTITET_POSTS, OKIDACI.
Napomena: neki kolokvijumi koriste jsonplaceholder.typicode.com umesto beeceptor. Isti kod,
    samo drugi baseUrl u ClientUtils (vidi P0). Sve ostalo identicno.

RECNIK:
   POST = dodavanje novog objekta na server (@POST). Salje se ceo objekat u telu (@Body).
   PUT  = izmena postojeceg po id (@PUT("...({id})")). Salje se izmenjen objekat (@Body).
   @Body = objekat ide u telo zahteva (Gson ga pretvori u JSON).
   @Path = vrednost ide u URL (npr. comments/7).

=============================================
P0 - PODESAVANJE (ApiService + ClientUtils)
=============================================

---------------------------------------------
ApiService - POST i PUT metode (dodaj sta treba)
---------------------------------------------
    package com.example.kolokvijum2;

    import java.util.ArrayList;
    import retrofit2.Call;
    import retrofit2.http.Body;
    import retrofit2.http.GET;
    import retrofit2.http.POST;
    import retrofit2.http.PUT;
    import retrofit2.http.Path;

    public interface ApiService {

        @GET("comments")
        Call<ArrayList<Comment>> getComments();

        @GET("comments/{id}")
        Call<Comment> getComment(@Path("id") int id);

        @POST("comments")
        Call<Comment> addComment(@Body Comment comment);

        @PUT("comments/{id}")
        Call<Comment> updateComment(@Path("id") int id, @Body Comment comment);
    }

MENJAS: comments -> tvoj endpoint; Comment -> tvoj model.

---------------------------------------------
ClientUtils - ako kolokvijum trazi jsonplaceholder
---------------------------------------------
Isti lenient ClientUtils kao svuda, samo baseUrl drugaciji ako zadatak kaze jsonplaceholder:

    public static final String SERVICE_API_PATH =
            "https://jsonplaceholder.typicode.com/";

Za beeceptor ostaje "https://dummy-json.mock.beeceptor.com/". Sve ostalo (lenient gson) isto.

=============================================
DEO 1 - CIST POST (dodavanje na server)
=============================================

---------------------------------------------
P1 - Dodaj objekat (osnovni POST)
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void dodaj() {
        Comment c = new Comment();
        c.name = "Pera";
        c.email = "pera@pera.rs";
        c.body = "Tekst";
        Call<Comment> call = ClientUtils.apiService.addComment(c);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.code() == 200 || response.code() == 201) {
                    Toast.makeText(MainActivity.this, "Dodato, id: " + response.body().id,
                            Toast.LENGTH_LONG).show();
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "POST greska: " + t.getMessage());
            }
        });
    }

POZIV:
    na dugme:  dugme.setOnClickListener(v -> dodaj());
MENJAS: polja c.name/c.email/c.body -> po zadatku.
Napomena: POST cesto vraca 201 (Created), zato proveri i 200 i 201.

---------------------------------------------
P2 - Dodaj sa vrednostima iz EditText polja
---------------------------------------------
GDE: metoda prima vrednosti. Poziv iz dugmeta, citas EditText.

    private void dodajIz(String ime, String telo) {
        Comment c = new Comment();
        c.name = ime;
        c.body = telo;
        Call<Comment> call = ClientUtils.apiService.addComment(c);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Toast.makeText(MainActivity.this, "Dodato", Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "POST greska: " + t.getMessage());
            }
        });
    }

POZIV (na dugme, citas polja):
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        String ime = etIme.getText().toString();
        String telo = etTelo.getText().toString();
        dodajIz(ime, telo);
    });
MENJAS: etIme/etTelo -> tvoja EditText polja; polja objekta -> po zadatku.

---------------------------------------------
P3 - Dodaj pa prikazi vraceni objekat u TextView
---------------------------------------------
    private void dodajPaPrikazi() {
        Comment c = new Comment();
        c.name = "Mika";
        Call<Comment> call = ClientUtils.apiService.addComment(c);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    tvPrvi.setText("Dodat: " + response.body().name + " (id " + response.body().id + ")");
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "POST greska: " + t.getMessage());
            }
        });
    }

MENJAS: response.body().name -> polje koje prikazujes.

=============================================
DEO 2 - CIST PUT (azuriranje na serveru)
=============================================

Kod PUT-a je obrazac: prvo GET (dobavi objekat), izmeni polje, pa PUT (posalji nazad).
PUT skoro uvek ide UNUTAR onResponse od GET-a. Zato je "GET pa PUT" (ugnjezdeno).

---------------------------------------------
P4 - Azuriraj SEDMI komentar, email = a@a.a, Toast  [pravi kolokvijum]
---------------------------------------------
GDE: metoda ISPOD onCreate. Poziv "pri pokretanju" u onCreate.

    private void azurirajSedmi() {
        Call<Comment> getCall = ClientUtils.apiService.getComment(7);
        getCall.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Comment c = response.body();
                    c.email = "a@a.a";
                    Call<Comment> putCall = ClientUtils.apiService.updateComment(7, c);
                    putCall.enqueue(new Callback<Comment>() {
                        @Override
                        public void onResponse(Call<Comment> call, Response<Comment> response) {
                            if (response.isSuccessful() && response.body() != null) {
                                Toast.makeText(MainActivity.this, response.body().email,
                                        Toast.LENGTH_LONG).show();
                            }
                        }
                        @Override
                        public void onFailure(Call<Comment> call, Throwable t) {
                            Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

POZIV:
    pri pokretanju:  u onCreate ->  azurirajSedmi();
MENJAS pri pozivu: 7 (na dva mesta: getComment(7) i updateComment(7, c)) -> id iz zadatka.
MENJAS u kodu: c.email = "a@a.a"; -> polje i vrednost koje zadatak trazi.
Napomena: id se navodi DVA puta (u GET i u PUT). Oba moraju biti isti.

---------------------------------------------
P5 - Azuriraj po unetom id (iz EditText-a)
---------------------------------------------
    private void azuriraj(int id, String noviEmail) {
        Call<Comment> getCall = ClientUtils.apiService.getComment(id);
        getCall.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Comment c = response.body();
                    c.email = noviEmail;
                    Call<Comment> putCall = ClientUtils.apiService.updateComment(id, c);
                    putCall.enqueue(new Callback<Comment>() {
                        @Override
                        public void onResponse(Call<Comment> call, Response<Comment> response) {
                            if (response.isSuccessful() && response.body() != null) {
                                tvPrvi.setText(response.body().email);
                            }
                        }
                        @Override
                        public void onFailure(Call<Comment> call, Throwable t) {
                            Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

POZIV (na dugme, id iz EditText-a):
    dugme.setOnClickListener(v -> {
        int id = Integer.parseInt(etId.getText().toString());
        azuriraj(id, "novi@email.rs");
    });
MENJAS: noviEmail i polje -> po zadatku.

---------------------------------------------
P6 - Azuriraj vise polja odjednom
---------------------------------------------
    // unutar onResponse od GET-a, pre PUT-a:
    Comment c = response.body();
    c.email = "a@a.a";
    c.name = "Novo ime";
    c.body = "Novo telo";
    // pa PUT kao u P4/P5

MENJAS: koliko polja menjas -> toliko linija c.polje = vrednost.

---------------------------------------------
P7 - PUT bez prethodnog GET-a (napravis objekat rucno)
---------------------------------------------
Ako zadatak NE trazi da sacuvas ostala polja, mozes odmah PUT sa novim objektom:

    private void zameni(int id) {
        Comment c = new Comment();
        c.name = "Samo ovo";
        c.email = "x@x.x";
        Call<Comment> call = ClientUtils.apiService.updateComment(id, c);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Toast.makeText(MainActivity.this, "Azurirano", Toast.LENGTH_SHORT).show();
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "PUT greska: " + t.getMessage());
            }
        });
    }

Napomena: koristi GET pa PUT (P4) kad treba da sacuvas ostala polja; ovaj P7 kad ne treba.

=============================================
DEO 3 - POST/PUT OKINUTI RAZLICITIM WIDGETIMA
=============================================

---------------------------------------------
P8 - POST na klik dugmeta
---------------------------------------------
    Button dugme = findViewById(R.id.dugme);
    dugme.setOnClickListener(v -> {
        dodaj();
    });

---------------------------------------------
P9 - PUT kad je checkbox cekiran
---------------------------------------------
    CheckBox cb = findViewById(R.id.cb);
    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            azurirajSedmi();
        }
    });

---------------------------------------------
P10 - PUT kada se Switch DRUGI put prebaci na on  [obrazac iz kolokvijuma]
---------------------------------------------
GDE: polje private int brojOn = 0; IZNAD onCreate.

    private int brojOn = 0;

    // u onCreate:
    Switch sw = findViewById(R.id.sw);
    sw.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            brojOn++;
            if (brojOn == 2) {
                azurirajSedmi();
            }
        }
    });

Objasnjenje: brojOn broji koliko puta je prebacen na on. Tek kad je 2. put (== 2), radi akciju.
MENJAS: == 2 -> koji put; akcija u if.
Napomena: ovo je isti obrazac kao "drugi put cekiran". Vidi i P17 (drugi put -> drugi post).

---------------------------------------------
P11 - POST sa vrednoscu iz EditText-a na klik
---------------------------------------------
    dugme.setOnClickListener(v -> {
        String ime = etIme.getText().toString();
        dodajIz(ime, "");
    });

=============================================
DEO 4 - GET okinut EditText-om (unos broja)
=============================================

---------------------------------------------
P12 - Unese broj -> tekst komentara tog rednog broja  [pravi kolokvijum]
---------------------------------------------
Zadatak: kad se u prvo EditText polje unese broj, drugo EditText polje se puni tekstom
komentara pod tim rednim brojem sa sajta.

GDE: metoda komentarPoBroju ISPOD onCreate. TextWatcher UNUTAR onCreate.

    private void komentarPoBroju(int broj) {
        Call<Comment> call = ClientUtils.apiService.getComment(broj);
        call.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    etTelo.setText(response.body().body);
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "Greska: " + t.getMessage());
            }
        });
    }

    // u onCreate (TextWatcher na prvo polje etBroj):
    etBroj.addTextChangedListener(new TextWatcher() {
        @Override public void beforeTextChanged(CharSequence s, int a, int b, int c) { }
        @Override public void onTextChanged(CharSequence s, int a, int b, int c) {
            String t = s.toString();
            if (!t.isEmpty()) {
                try {
                    komentarPoBroju(Integer.parseInt(t));
                } catch (NumberFormatException e) { }
            }
        }
        @Override public void afterTextChanged(Editable s) { }
    });

Objasnjenje: "redni broj" ovde znaci id (comments/broj). etBroj je prvo polje (unos), etTelo drugo (prikaz).
MENJAS: etBroj/etTelo -> tvoja polja; response.body().body -> polje.
Napomena: ako "redni broj" znaci pozicija u listi (ne id), koristi getComments() pa lista.get(broj).

=============================================
DEO 5 - KOMBINACIJA POST/PUT + SQLITE
=============================================

Da, moze da se kombinuje. Dva smera:
   (a) sa servera -> u bazu: dobavis/azuriras na serveru, pa rezultat UPISES u bazu.
   (b) iz baze -> na server: procitas objekat IZ baze, pa ga POST/PUT na server.

---------------------------------------------
P13 - Azuriraj na serveru (PUT), pa upisi rezultat u bazu
---------------------------------------------
GDE: metoda ISPOD onCreate.

    private void azurirajPaUpisi(int id) {
        Call<Comment> getCall = ClientUtils.apiService.getComment(id);
        getCall.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Comment c = response.body();
                    c.email = "a@a.a";
                    Call<Comment> putCall = ClientUtils.apiService.updateComment(id, c);
                    putCall.enqueue(new Callback<Comment>() {
                        @Override
                        public void onResponse(Call<Comment> call, Response<Comment> response) {
                            if (response.isSuccessful() && response.body() != null) {
                                helper.dodaj(response.body());   // upis u bazu OVDE
                                Toast.makeText(MainActivity.this, "Azurirano i sacuvano",
                                        Toast.LENGTH_SHORT).show();
                            }
                        }
                        @Override
                        public void onFailure(Call<Comment> call, Throwable t) {
                            Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> azurirajPaUpisi(7));
MENJAS: id; c.email = vrednost. Upis u bazu je u onResponse od PUT-a (posle uspesne izmene).

---------------------------------------------
P14 - Dobavi jedan (GET), upisi u bazu, pa PUT na serveru
---------------------------------------------
    // u onResponse od GET-a:
    Comment c = response.body();
    helper.dodaj(c);              // prvo u bazu (kakav je stigao)
    c.name = "Izmenjeno";
    // pa PUT (ugnjezdeno, kao P4)

MENJAS: redosled po zadatku (upis pre ili posle izmene).

---------------------------------------------
P15 - Procitaj prvi IZ BAZE, pa ga POST na server
---------------------------------------------
Smer baza -> server. Prvo procitas iz baze, pa saljes.

    private void prviIzBazeNaServer() {
        Comment prvi = helper.vratiPrvi();      // iz baze (cist SQLite)
        if (prvi != null) {
            Call<Comment> call = ClientUtils.apiService.addComment(prvi);   // POST na server
            call.enqueue(new Callback<Comment>() {
                @Override
                public void onResponse(Call<Comment> call, Response<Comment> response) {
                    if (response.isSuccessful() && response.body() != null) {
                        Toast.makeText(MainActivity.this, "Poslato na server",
                                Toast.LENGTH_SHORT).show();
                    }
                }
                @Override
                public void onFailure(Call<Comment> call, Throwable t) {
                    Log.e("RETROFIT", "POST greska: " + t.getMessage());
                }
            });
        }
    }

POZIV:  na dugme:  dugme.setOnClickListener(v -> prviIzBazeNaServer());
Objasnjenje: helper.vratiPrvi() je cist SQLite (odmah), pa POST. Ovde nema cekanja na GET.
MENJAS: vratiPrvi -> vratiPoslednji/vratiPoRedu po zadatku.

---------------------------------------------
P16 - Dodaj na server (POST), pa ceo spisak sa servera upisi u bazu
---------------------------------------------
    private void dodajPaOsveziBazu() {
        Comment novi = new Comment();
        novi.name = "Novi";
        Call<Comment> postCall = ClientUtils.apiService.addComment(novi);
        postCall.enqueue(new Callback<Comment>() {
            @Override
            public void onResponse(Call<Comment> call, Response<Comment> response) {
                if (response.isSuccessful()) {
                    // posle dodavanja, povuci sve i osvezi bazu:
                    Call<ArrayList<Comment>> getCall = ClientUtils.apiService.getComments();
                    getCall.enqueue(new Callback<ArrayList<Comment>>() {
                        @Override
                        public void onResponse(Call<ArrayList<Comment>> call, Response<ArrayList<Comment>> response) {
                            if (response.isSuccessful() && response.body() != null) {
                                helper.sacuvajListu(response.body());
                                tvPrvi.setText("U bazi: " + helper.prebroj());
                            }
                        }
                        @Override
                        public void onFailure(Call<ArrayList<Comment>> call, Throwable t) {
                            Log.e("RETROFIT", "GET greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<Comment> call, Throwable t) {
                Log.e("RETROFIT", "POST greska: " + t.getMessage());
            }
        });
    }

Objasnjenje: POST pa u njegovom onResponse GET pa upis. Ugnjezdeno (jedno ceka drugo).

=============================================
DEO 6 - "DRUGI PUT" I BROJAC OBRASCI (cesti)
=============================================

---------------------------------------------
P17 - Switch DRUGI put on -> title DRUGOG posta u TextView  [pravi kolokvijum]
---------------------------------------------
GDE: polje private int brojOn = 0; IZNAD onCreate. sw blok UNUTAR onCreate.

    private int brojOn = 0;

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

Objasnjenje: brojOn broji "on" prebacaje. Tek na drugi (==2) dobavi i uzmi get(1) (drugi post).
MENJAS: == 2 -> koji put; get(1) -> koji po redu; .title -> polje.

---------------------------------------------
P18 - Svaki naredni put cekiranja -> POST novog objekta
---------------------------------------------
    private int broj = 0;

    cb.setOnCheckedChangeListener((buttonView, isChecked) -> {
        if (isChecked) {
            broj++;
            Comment c = new Comment();
            c.name = "Komentar " + broj;
            ClientUtils.apiService.addComment(c).enqueue(new Callback<Comment>() {
                @Override
                public void onResponse(Call<Comment> call, Response<Comment> response) {
                    Toast.makeText(MainActivity.this, "Dodat " + broj, Toast.LENGTH_SHORT).show();
                }
                @Override
                public void onFailure(Call<Comment> call, Throwable t) {
                    Log.e("RETROFIT", "POST greska: " + t.getMessage());
                }
            });
        }
    });

Napomena: ClientUtils.apiService.addComment(c).enqueue(...) je isto kao da si prvo napravio Call
    pa pozvao enqueue. Krace, ali radi isto.

=============================================
DEO 7 - JOS POST/PUT VARIJANTI
=============================================

---------------------------------------------
P19 - PUT: prebaci completed na true (Todo) - boolean
---------------------------------------------
    private void zavrsiTodo(int id) {
        Call<Todo> getCall = ClientUtils.apiService.getTodo(id);
        getCall.enqueue(new Callback<Todo>() {
            @Override
            public void onResponse(Call<Todo> call, Response<Todo> response) {
                if (response.isSuccessful() && response.body() != null) {
                    Todo t = response.body();
                    t.completed = true;
                    ClientUtils.apiService.updateTodo(id, t).enqueue(new Callback<Todo>() {
                        @Override
                        public void onResponse(Call<Todo> call, Response<Todo> response) {
                            Toast.makeText(MainActivity.this, "Zavrsen", Toast.LENGTH_SHORT).show();
                        }
                        @Override
                        public void onFailure(Call<Todo> call, Throwable t) {
                            Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                        }
                    });
                }
            }
            @Override
            public void onFailure(Call<Todo> call, Throwable t) {
                Log.e("RETROFIT", "GET greska: " + t.getMessage());
            }
        });
    }

MENJAS: t.completed = true; -> polje i vrednost. Zahteva updateTodo u ApiService.

---------------------------------------------
P20 - POST pa prikazi kod odgovora (status)
---------------------------------------------
    ClientUtils.apiService.addComment(c).enqueue(new Callback<Comment>() {
        @Override
        public void onResponse(Call<Comment> call, Response<Comment> response) {
            tvPrvi.setText("Status: " + response.code());   // 200/201 uspeh
        }
        @Override
        public void onFailure(Call<Comment> call, Throwable t) {
            Log.e("RETROFIT", "POST greska: " + t.getMessage());
        }
    });

MENJAS: response.code() -> broj statusa (koristno za proveru da li je proslo).

---------------------------------------------
P21 - Azuriraj pa dobavi izmenjeni (GET posle PUT) i prikazi
---------------------------------------------
    // u onResponse od PUT-a, ponovo GET da potvrdis izmenu:
    ClientUtils.apiService.getComment(id).enqueue(new Callback<Comment>() {
        @Override
        public void onResponse(Call<Comment> call, Response<Comment> response) {
            if (response.isSuccessful() && response.body() != null) {
                tvPrvi.setText(response.body().email);
            }
        }
        @Override
        public void onFailure(Call<Comment> call, Throwable t) {
            Log.e("RETROFIT", "GET greska: " + t.getMessage());
        }
    });

---------------------------------------------
P22 - Azuriraj prvi IZ BAZE na serveru (baza -> PUT)
---------------------------------------------
    private void azurirajPrviIzBaze() {
        Comment prvi = helper.vratiPrvi();
        if (prvi != null) {
            prvi.email = "a@a.a";
            ClientUtils.apiService.updateComment(prvi.id, prvi).enqueue(new Callback<Comment>() {
                @Override
                public void onResponse(Call<Comment> call, Response<Comment> response) {
                    Toast.makeText(MainActivity.this, "Azuriran na serveru", Toast.LENGTH_SHORT).show();
                }
                @Override
                public void onFailure(Call<Comment> call, Throwable t) {
                    Log.e("RETROFIT", "PUT greska: " + t.getMessage());
                }
            });
        }
    }

Objasnjenje: procitas iz baze (cist SQLite), izmenis polje, pa PUT na server sa tim id.
MENJAS: prvi.email = vrednost; vratiPrvi -> druga metoda po zadatku.

=============================================
UNIVERZALNI SABLON (za bilo koji entitet)
=============================================

POST (dodavanje):
    1. napravi objekat: Model m = new Model();  pa popuni polja (m.polje = ...)
    2. Call<Model> call = ClientUtils.apiService.addModel(m);
    3. call.enqueue(...); u onResponse proveri response.code() 200/201
    (ApiService: @POST("endpoint") Call<Model> addModel(@Body Model m);)

PUT (azuriranje) - obrazac GET pa PUT:
    1. GET po id: getModel(id)
    2. u onResponse: uzmi objekat, izmeni polje (m.polje = novaVrednost)
    3. PUT: updateModel(id, m), ugnjezdeno u onResponse od GET-a
    4. u onResponse od PUT-a: prikazi rezultat (Toast/setText)
    (ApiService: @PUT("endpoint/{id}") Call<Model> updateModel(@Path("id") int id, @Body Model m);)

Kombinacija sa SQLite:
    server -> baza: upis (helper.dodaj / sacuvajListu) ide u onResponse od GET/PUT/POST.
    baza -> server: procitaj (helper.vratiPrvi) pa POST/PUT sa tim objektom.

=============================================
CESTE GRESKE (POST/PUT) - vidi i 00 PRAVILA
=============================================

1. PUT id naveden samo na jednom mestu -> mora i u getModel(id) i u updateModel(id, m).
2. Toast u ugnjezdenom callback-u sa this -> MainActivity.this.
3. POST vraca 201 a ti proveravas samo 200 -> proveri i 200 i 201 (ili isSuccessful()).
4. upis u bazu posle PUT-a stavljen van onResponse -> mora U onResponse (podaci tek tad stignu).
5. menjas polje pre GET-a (nemas objekat) -> prvo GET, u onResponse izmeni, pa PUT.
6. malformed JSON -> lenient ClientUtils (Pravilo 10).
