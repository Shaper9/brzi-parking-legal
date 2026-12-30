---
title: Politika privatnosti
permalink: /privatnost/
lang: sr-Latn
---

# Politika privatnosti – Brzi Parking

Poslednja izmena: 30. decembar 2026.

Brzi Parking („mi”) je besplatna aplikacija za plaćanje parkinga SMS porukom u Novom Sadu, Beogradu, Kragujevcu i Subotici. Kontakt: [brziparking@gmail.com](mailto:brziparking@gmail.com).

## Ukratko

- Nema naloga, registracije ni prijave.
- Tvoje tablice i istorija parkiranja ostaju **samo na tvom telefonu**. Mi ih ne dobijamo, ne čuvamo i ne prodajemo.
- Lokacija se koristi na telefonu da bi se pronašla zona, i mi je ne dobijamo. Da bi nacrtala mapu oko tebe, aplikacija od servisa za mapu traži taj deo grada, pa **servis za mapu može da zna gde si otprilike** (vidi [Mapa](#mapa)).
- Aplikacija nema reklame, analitiku, praćenje ni izveštaje o greškama.
- Tablica napušta telefon jedino u SMS poruci kojom plaćaš parking.
- Sa interneta aplikacija preuzima samo delove mape i najnovije javne podatke o zonama. Ti zahtevi ne nose tablice ni istoriju parkiranja, ali se iz njih vidi tvoja IP adresa, kao kod svakog zahteva na internetu, i koji deo mape ili zone kog grada su ti potrebni.
- Napojnice su dobrovoljne i idu samo preko Google Playa ili App Storea. Podatke tvoje kartice ili računa nikad ne vidimo.

## Šta aplikacija čuva na tvom telefonu

Ovi podaci se čuvaju u lokalnoj bazi aplikacije i ne šalju se nama ni bilo kome drugom:

| Podatak                                                                                                                                                                                                         | Zašto                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Registarske oznake i nazivi tvojih vozila                                                                                                                                                                       | Da bi SMS za plaćanje sadržao tačnu tablicu                                                                                           |
| Istorija parkiranja, oko godinu dana: tablica, grad, zona, SMS broj, tekst poruke, vreme i cena po cenovniku zone, a ako je lokacija bila uključena i mesto na kom je plaćeno (samo kod poslednjih 20 plaćanja) | Odbrojavanje, podsetnici, produženje, lista aktivnih parkiranja i ekran Troškovi (koliko je parkiranje koštalo po mesecu i po vozilu) |
| Zapamćena mesta: lokacija, zona i vreme svakog plaćanja ili ručnog izbora zone                                                                                                                                  | Da ti na istom mestu sledeći put odmah predloži istu zonu                                                                             |
| Grad u kom si sada ili poslednji put                                                                                                                                                                            | Da se aplikacija otvori sa zonama tog grada                                                                                           |
| Podaci o zonama preuzeti za tvoj grad                                                                                                                                                                           | Da imaš najnovije zone bez ažuriranja aplikacije                                                                                      |
| Podešavanja (jezik, tema, podsetnici, vozilo i prikaz izabrani u Troškovima)                                                                                                                                    | Da aplikacija radi onako kako želiš                                                                                                   |
| Napomena da kupovina napojnice još nije završena (samo dok je tako)                                                                                                                                             | Da aplikacija može kasnije da je završi i da je prodavnica ne vrati                                                                   |

**Koliko dugo:** istorija parkiranja se čuva od prvog dana istog meseca pre godinu dana (u novembru 2026. od 1. novembra 2025). Starija parkiranja aplikacija sama briše kad platiš sledeći put, a ekran Troškovi ih ne prikazuje. Iznosi u Troškovima se računaju na telefonu, iz ove istorije.

**Kopija telefona (backup):** ako na telefonu imaš uključenu automatsku rezervnu kopiju (Google rezervna kopija na Androidu, iCloud na iPhoneu), sistem može da uključi i podatke ove aplikacije. Tu kopiju čuvaju Google ili Apple prema svojim pravilima i ona je vezana za tvoj nalog; mi joj nemamo pristup.

## Lokacija

- Aplikacija koristi lokaciju **samo dok je otvorena**, da bi pronašla grad i zonu u kojoj si i prikazala mapu oko tebe. Nema praćenja u pozadini.
- Zona se određuje na telefonu. Mi tvoju lokaciju ne dobijamo.
- Kad se prikazuje mapa oko tebe, servis za mapu dobija podatak koji deo mape je potreban i po tome može da zna gde si otprilike (vidi [Mapa](#mapa)).
- Dozvolu možeš da ne daš ili da je povučeš u podešavanjima telefona. Tada zonu biraš ručno, a mapa se otvara na centru grada umesto oko tebe.

## SMS za plaćanje

Kad platiš, aplikacija otvara tvoju aplikaciju za poruke sa pripremljenim SMS-om na broj zone (na primer 8212 u Novom Sadu, 9111 u Beogradu, 8341 u Kragujevcu ili 9241 u Subotici), a tekst poruke je tvoja registarska oznaka. Poruku šalješ ti, sa svog broja. Nju zatim obrađuju tvoj mobilni operater i JKP „Parking servis” Novi Sad, JKP „Parking servis” Beograd, JKP „Šumadija” Kragujevac ili JKP „Parking” Subotica, zavisno od grada, prema svojim pravilima o privatnosti. Mi tu poruku ne vidimo.

## Ažuriranje podataka o zonama

Da bi nove ili izmenjene zone stigle do tebe bez ažuriranja aplikacije, aplikacija najviše jednom u 8 sati, i samo dok je otvorena, proverava da li postoje noviji podaci o zonama. Za grad u kom si preuzima malu datoteku sa servisa [GitHub Pages](https://pages.github.com/) (`shaper9.github.io`), proverava njen digitalni potpis i koristi je od sledećeg pokretanja.

- Zahtev ne sadrži lične podatke, tablice ni lokaciju. GitHub vidi tvoju IP adresu i datoteku kog grada tražiš, pa može da zna u kom si od podržanih gradova, ali ne i gde u njemu. GitHub iz bezbednosnih razloga beleži IP adrese posetilaca, prema [GitHubovoj izjavi o privatnosti](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- Bez interneta aplikacija nastavlja da koristi zone koje već ima.

## Mapa

Da bi prikazala mapu, aplikacija preuzima njene delove sa interneta, preko šifrovane veze. Ako je lokacija uključena, to su delovi oko tebe, i za malu mapu na početnom ekranu. Aplikacija ne šalje tvoje koordinate, tablice ni ime, ali se po traženim delovima vidi područje u kom si, oko 3 km² ili manje. To koristimo samo za prikaz mape.

- **Android:** od servisa [OpenFreeMap](https://openfreemap.org/privacy/), koji koristi Cloudflare. Server vidi tvoju IP adresu i koji delovi mape se traže. Prema svojoj politici, OpenFreeMap čuva zapise servera najviše 7 dana (do 30 dana kod bezbednosnih incidenata) i ne koristi kolačiće.
- **iPhone:** iz Apple Mapa. Apple vidi tvoju IP adresu i koji deo mape se prikazuje, prema [Appleovoj politici privatnosti](https://www.apple.com/legal/privacy/).

Bez interneta mapa se ne učitava, a sve ostalo radi.

## Podsetnici

Podsetnike pre isteka parkiranja zakazuje sam telefon. Nema servera za obaveštenja i ništa se ne šalje van telefona. Aplikacija traži dozvolu da ih prikaže; možeš da ih isključiš u aplikaciji ili u podešavanjima telefona, a sve ostalo i dalje radi.

## Napojnice (dobrovoljno)

Aplikacija je besplatna i ništa u njoj nije zaključano. Ako želiš, u Podešavanjima možeš da ostaviš napojnicu. Napojnica ne otključava ništa.

- Napojnica je kupovina u **Google Playu** (Android) ili **App Storeu** (iPhone). Plaćanje, podatke za plaćanje i eventualni povraćaj novca obrađuju Google ili Apple, prema svojim politikama privatnosti ([Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/)).
- Aplikacija se povezuje sa prodavnicom samo dok je ekran za napojnicu otvoren, da bi prikazala cene i obavila kupovinu.
- Podatke tvoje kartice ili računa nikad ne dobijamo. Prodaju vidimo samo u izveštajima koje Google ili Apple daju prodavcima (na primer koja napojnica, cena, datum i zemlja).
- Aplikacija ne vodi evidenciju tvojih napojnica. Na telefonu čuva samo napomenu dok kupovina još nije završena, da bi mogla kasnije da je završi; napomena se briše čim se kupovina završi.

## Šta ne radimo

Nemamo server sa tvojim podacima. Ne koristimo reklame, analitiku, alate za praćenje ni izveštaje o greškama. Ne prodajemo podatke. Internet servisi navedeni iznad (GitHub Pages za podatke o zonama, OpenFreeMap ili Apple Mape za mapu) dobijaju samo ono što je tamo opisano, jer aplikacija bez toga ne može da prikaže mapu ni da ažurira zone. Tablice i istoriju parkiranja im aplikacija nikad ne šalje. Napojnice u celosti obrađuju Google ili Apple.

## Brisanje podataka

- U aplikaciji: **Podešavanja → Obriši sve podatke** briše vozila, istoriju parkiranja i troškova, zapamćena mesta i podešavanja.
- Brisanjem aplikacije sa telefona brišu se i svi njeni podaci (osim kopije telefona, ako je imaš; nju brišeš u podešavanjima Google ili Apple naloga).

## Deca

Aplikacija nije namenjena deci i ne prikuplja podatke o njima.

## Tvoja prava

Mi ne dobijamo tvoje podatke o ličnosti, pa nemamo šta da ti pokažemo, ispravimo ili obrišemo: tablice, istorija i mesta su na tvom telefonu i pod tvojom kontrolom. Zapisima servisa za mapu i GitHuba nemamo pristup; za njih se obrati tim servisima, prema njihovim politikama privatnosti navedenim iznad. Za podatke iz SMS plaćanja obrati se svom mobilnom operateru ili javnom komunalnom preduzeću za parking svog grada. Ako misliš da su ti prava prekršena, možeš da podneseš pritužbu [Povereniku za informacije od javnog značaja i zaštitu podataka o ličnosti](https://www.poverenik.rs).

## Izmene

Ako aplikacija dobije nešto što menja ovu politiku (na primer novi grad ili novu vrstu veze sa internetom), prvo ćemo ažurirati ovaj tekst i datum na vrhu.
