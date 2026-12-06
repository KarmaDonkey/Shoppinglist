# Shoppinglistan – projektbeskrivning

Klistra in den här filen som första meddelande när du startar en ny chatt om
Shoppinglistan, så kan den fortsätta där förra slutade.

## Vad det är

Shoppinglistan är inköpslistan i Familjeappar: en PWA för iPhone med en lista
per affär. Listan **Gemensam** delas mellan mig och min dotter via Supabase,
och **Personlig** stannar på den egna telefonen. Alexa-butlern Gustaf kan lägga
till varor på Gemensam.

## Var den finns

- Repo: `KarmaDonkey/Shoppinglist` (publikt), gren `main`.
- Live: https://karmadonkey.github.io/Shoppinglist/ via GitHub Pages.
- Versionen står längst ner på sidan (v1.23 när den här filen skrevs).

## Filer

- `index.html`: allt i en fil, vanilla HTML, CSS och JS. Source Serif 4 och
  IBM Plex Sans/Mono, ljust och mörkt tema. Accentfärg dammig rosa.
- `manifest.json`, `sw.js` (nätet först, sparad kopia offline).
- `icons/`: 32, 180, 192 och 512 px. `images/katt.png`: kattavataren vid rubriken.
- `.github/workflows/supabase-keepalive.yml`: läser en rad ur Supabase var
  femte dag, så att gratisprojektet inte pausas efter en vecka utan aktivitet.
  Kräver Actions-hemligheterna `SUPABASE_URL` och `SUPABASE_ANON_KEY`.
- `README.md`, `PROJEKT.md` (den här filen).

## Funktioner hittills

- **Affärer:** ett kort per affär, med telefonnummer och ring-knapp, egen
  ordning och "Hantera affärer". Tomma affärer döljs.
- **Lägga till varor:** "Skriv eller klistra in" med `@affär` för att välja
  affär (förslag medan man skriver, ny affär skapas vid behov) och `, 3` för
  antal. Topp 10-varor per affär som förslag. Kategorier gissas från ordet och
  kan ändras för hand.
- **Streckkoder:** EAN-skanning (ZXing) från verktygsfältet eller per affär;
  varans namn hämtas från Open Food Facts.
- **Inköpsrunda:** datumsatta inköpsrundor med arkiv. Avbockade varor grupperas,
  och listan sorteras efter hur man brukar handla. Historik per affär i 4 månader.
- **Gemensam/Personlig:** två flikar. Gemensam visar vem som lagt till varan
  (namnet ställs in i ⚙).
- **Synk via Supabase** (bara Gemensam): tabellen `lists` med realtime. Project
  URL, anon key och en delningskod skrivs in i appen och kan föras över till en
  annan enhet med QR-kod eller som en kopierad klump. SQL för att sätta upp
  tabellen visas i inställningarna.
- Länken "← Familjeappar" leder tillbaka till startsidan.

## Data

- `localStorage`, nycklar med prefixet `shoppinglista-` (t.ex.
  `shoppinglista-listor-v2`, `shoppinglista-sync-v1`). Äldre `-v1` migreras.
- Supabase: en rad per delningskod i `lists` (`id`, `data` jsonb, `updated_at`).

## Viktiga regler och saker att veta

- **Fråga alltid innan du börjar bygga.** Förklara först, bygg när jag säger till.
- Repot är publikt: inga nycklar eller hemligheter i koden. Supabase-uppgifterna
  skrivs in i appen och ligger som Actions-hemligheter.
- **Om jag tar bort hemskärmsikonen kan appens lokala data försvinna**, till
  exempel Personlig-listan. Varna mig innan du föreslår något sådant.
- Ändra inte ikonen utan att jag uttryckligen ber om det.
- Höj versionen längst ner på sidan (`Shoppinglista v1.23` i `index.html`) och
  `CACHE_NAME` i `sw.js` vid varje ändring.
- En merge till `main` publicerar appen: fråga "Ska jag publicera vX till main?"
  och vänta på mitt ja.
- **Gustafs format:** Gustaf skriver direkt i samma Supabase-rad. Ändras
  formatet på `data` måste `gustaf/lambda_function.py` i HomeAutomation ändras
  samtidigt.
- Supabase-tabellens policy släpper in alla som har anon key, så delningskoden
  och nyckeln är det som skyddar listan. Inget känsligt ska läggas här.
- Gemensamma regler för alla projekt finns i `KarmaDonkey/projekt-nav`
  (`konventioner/gemensamt.md` och `konventioner/familjeappar.md`).

## Relaterade projekt

- **Familjeappar** `KarmaDonkey/Familjeappar`: startsidan med brickan till Shoppinglistan.
- **HomeAutomation** `KarmaDonkey/HomeAutomation` (privat): Gustaf, Alexa-skillen
  som lägger varor på Gemensam (flyttad hit från det här repot 2026-12-06).
  Hemmets egna Alexa-kommandon får ett eget Supabase-projekt, inte det här.
- **Ledger** `KarmaDonkey/Ledger`: har en tidig kopia av shoppinglistan (`shoppinglista.html`).
- **projekt-nav** `KarmaDonkey/projekt-nav`: översikt och samordning av alla projekt.
