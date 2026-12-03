# WebShop

Drugi projekt u kojem sam vježbao backend u C#-u, ovaj put s pravim odnosima meðu podacima i prijavom korisnika. To je mali webshop: kupci se registriraju i prijavljuju, biraju proizvode, stavljaju ih u košaricu i šalju narudžbu. Admin dodaje kategorije i proizvode.

**Demo:** http://webshop-leca.runasp.net/

Prvi projekt je [InventoryApi](https://github.com/misir99/InventoryApi), jednostavniji CRUD s jednom tablicom. Ovdje sam htio nauèiti ono što on ne pokriva: više povezanih tablica, autentikaciju i poslovna pravila.

## Što je unutra

- C# i .NET 8, ASP.NET Core Web API
- Entity Framework Core (SQL Server) s migracijama
- Prijava preko JWT tokena, hashirane lozinke (`PasswordHasher`)
- Uloge (Customer i Admin), zaštita endpointa s `[Authorize]`
- Servisni sloj, DTO klase i validacija unosa
- Obièni HTML i JavaScript za stranicu (košarica je u pregledniku)
- Objavljeno na MonsterASP.NET (besplatni hosting) s bazom u oblaku

## Kako je posloženo

- `Models` – `Category`, `Product`, `Customer`, `Order`, `OrderItem`
- `Data` – `AppDbContext`
- `Dtos` – klase za ulaz i izlaz API-ja
- `Services` – logika (`ProductService`, `CategoryService`, `AuthService`, `OrderService`)
- `Controllers` – tanki kontroleri koji samo prevode rezultate u HTTP statuse
- `wwwroot` – stranica (`index.html`)

## Pravila koja sam htio ispoštovati

- **Narudžba je sve ili ništa.** Zaliha se smanjuje i narudžba sprema u jednom `SaveChanges`, pa se ne može dogoditi da zaliha padne, a narudžba se ne spremi.
- **Cijena se kopira u stavku narudžbe** (`UnitPrice`). Ako proizvod kasnije poskupi, stare narudžbe ostaju iste.
- **Provjera zalihe je na serveru.** Stranica je samo udobnost, jer API može zvati bilo tko.
- **Kupac se èita iz tokena**, ne iz tijela zahtjeva, pa nitko ne može naruèiti u tuðe ime.
- **Isti proizvod u više redaka** se zbraja prije provjere zalihe.
- Za krivu lozinku i nepostojeæi email vraæa se ista poruka, da se ne otkriva koji emailovi imaju raèun.

## Endpointi

| Metoda | Adresa | Pristup | Što radi |
|---|---|---|---|
| POST | `/api/auth/register` | javno | registracija (201, 400 ili 409) |
| POST | `/api/auth/login` | javno | vraæa JWT token (200 ili 401) |
| GET | `/api/categories` | javno | popis kategorija |
| POST | `/api/categories` | admin | nova kategorija |
| GET | `/api/products` | javno | popis proizvoda |
| GET | `/api/products/{id}` | javno | jedan proizvod (404 ako ga nema) |
| POST | `/api/products` | admin | novi proizvod |
| POST | `/api/orders` | prijavljen | nova narudžba (201, 400 ako nema zalihe) |
| GET | `/api/orders` | prijavljen | moje narudžbe |

## Kako pokrenuti lokalno

1. Treba ti SQL Server. Connection string je u `appsettings.json` (`localhost`, Windows autentikacija).
2. JWT kljuè nije u repozitoriju. Postavi ga preko user secrets (desni klik na projekt, **Manage User Secrets**):

```json
{
  "Jwt": {
    "Key": "ovdje-upisi-dugi-nasumicni-tekst-od-najmanje-32-znaka"
  }
}
```

3. Pokreni projekt (F5 ili `dotnet run`). Pri pokretanju se sama primijene migracije i napravi baza `WebShopDb`.
4. Stranica je na korijenu, a Swagger na `/swagger`.
5. Prvog admina napravi tako da u user secrets dodaš `Admin:Email` i `Admin:Password`. Aplikacija ga stvori pri pokretanju ako ne postoji.

## Objava

Na serveru koristim `appsettings.Production.json` s connection stringom, JWT kljuèem i podacima za prvog admina. Datoteka je u `.gitignore` jer sadrži tajne, pa je nema u repozitoriju.

## Ogranièenja i što je ostalo

- ako dva kupca istovremeno naruèe zadnji komad, oba mogu proæi provjeru prije spremanja (rješenje bi bio `RowVersion`)
- nema plaæanja, dostave ni slika proizvoda
- JWT je u `localStorage` zbog jednostavnosti, a sigurniji bi bio httpOnly kolaèiæ
- nema izmjene i brisanja proizvoda i kategorija
- testovi su napisani samo za prvi projekt
- nadogradnja na .NET 10 (.NET 8 je izašao iz podrške u studenom 2026.)