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
- Versionen står längst ner på sidan (v1.24 när den här filen skrevs).

## Filer

- `index.html`: allt i en fil, vanilla HTML, CSS och JS. Source Serif 4 och
  IBM Plex Sans/Mono, ljust och mörkt tema. Accentfärg dammig rosa.
- `manifest.json`, `sw.js` (nätet först, sparad kopia offline).
- `icons/`: 32, 180, 192 och 512 px. `images/katt.png`: kattavataren vid rubriken.
- `.github/workflows/supabase-keepalive.yml`: gör en ofarlig läsning
  (`get_list` med en kod som inte finns) i Supabase var femte dag, så att gratisprojektet inte pausas efter en vecka utan aktivitet.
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
  varans namn hämtas från Open Food Facts och kan kortas innan den läggs till.
  Namn som familjen bekräftat kommer appen ihåg per streckkod.
- **Inköpsrunda:** datumsatta inköpsrundor med arkiv. Avbockade varor grupperas,
  och listan sorteras efter hur man brukar handla. Historik per affär i 4 månader;
  arkiverade rundor som är äldre än så raderas.
- **Gemensam/Personlig:** två flikar. Gemensam visar vem som lagt till varan
  (namnet ställs in i ⚙).
- **Synk via Supabase** (bara Gemensam): tabellen `lists` kan inte läsas eller
  skrivas direkt, bara via databasfunktionerna `get_list(code)` och
  `save_list(code, new_data)`. Delningskoden fungerar alltså som lösenord och är
  lång och slumpad (`lista-xxxx-xxxx-xxxx-xxxx-xxxx`, minst 24 tecken).
  Realtid sker med en broadcast-"ping" på kanalen `list-<kod>` utan data; den som
  hör den hämtar listan igen, och appen hämtar också listan när den öppnas.
  Project URL, anon key och delningskod förs över till en annan enhet med
  QR-kod eller som en kopierad klump. SQL för att sätta upp tabellen och
  funktionerna visas i inställningarna.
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
- Höj versionen längst ner på sidan (`Shoppinglista v1.24` i `index.html`) och
  `CACHE_NAME` i `sw.js` vid varje ändring.
- En merge till `main` publicerar appen: fråga "Ska jag publicera vX till main?"
  och vänta på mitt ja.
- **Gustafs format:** Gustaf läser och skriver samma Supabase-rad via
  `get_list`/`save_list` och pingar appen efteråt. Ändras
  formatet på `data` måste `gustaf/lambda_function.py` i HomeAutomation ändras
  samtidigt.
- Supabase: anon key ensam ger ingen åtkomst, det krävs delningskoden. Inget
  känsligt ska ändå läggas här (känsligt går via OneDrive).
- Gemensamma regler för alla projekt finns i `KarmaDonkey/projekt-nav`
  (`konventioner/gemensamt.md` och `konventioner/familjeappar.md`).

## Relaterade projekt

- **Familjeappar** `KarmaDonkey/Familjeappar`: startsidan med brickan till Shoppinglistan.
- **HomeAutomation** `KarmaDonkey/HomeAutomation` (privat): Gustaf, Alexa-skillen
  som lägger varor på Gemensam (flyttad hit från det här repot 2026-12-06).
  Hemmets egna Alexa-kommandon får ett eget Supabase-projekt, inte det här.
- **Ledger** `KarmaDonkey/Ledger`: har en tidig kopia av shoppinglistan (`shoppinglista.html`).
- **projekt-nav** `KarmaDonkey/projekt-nav`: översikt och samordning av alla projekt.
