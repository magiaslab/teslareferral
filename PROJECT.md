# CodiceEV — teslareferral.it

Landing indipendente per un link referral Tesla. Non è un sito ufficiale e non è affiliato a Tesla, Inc. né a Octopus Energy.

**Strategia (settembre 2026):** le query «referral tesla» in Italia hanno volumi bassi. Il traffico reale (GSC 18 ago–15 set 2026) è sulle query **buyer-intent**: `/consegna` = 72% delle impression. Le pagine referral restano il **layer di conversione**; le pagine di acquisto portano traffico e chiudono sulla CTA (stesso listino + 1.000 km Supercharger, codice prima dell'ordine). **Nessuna feature di inventario/stock live.**

Stack: Astro (output `static`), Tailwind 4, TypeScript strict. Host: Netlify. Dominio: `https://teslareferral.it` (`trailingSlash: 'never'`).

Fonte keyword: DataForSEO Italia agosto 2026 + GSC agosto–settembre 2026.

## Pagine e target

| URL | Ruolo | Target primario |
|---|---|---|
| `/` | Home referral + hub buyer | conversione referral |
| `/consegna` | **Porta di traffico #1** | `tesla pronta consegna` (+ Milano/Italia/modelli) |
| `/tempi-di-consegna` | Attesa ordine configurato | `tempi consegna tesla model 3` (pos 1 GSC) |
| `/prezzo-incentivi` | **Porta di traffico #2** | `prezzi tesla 2026`, incentivi Model 3 |
| `/model-y` | Pillar SUV | `tesla model y` (60.500/mese) |
| `/model-y-standard` | Sotto-intento in crescita | `tesla model y standard` |
| `/model-3` | Pillar berlina | autonomia, Highland, prezzo |
| `/model-3-2026` | Novità / AI Overview | `tesla model 3 2026` |
| `/store-tesla-italia` | Locale (niente concessionari) | `concessionari tesla italia` |
| `/tesla-usata-o-nuova` | Usato → nuovo | `tesla model 3/y usata` |
| `/come-funziona` | Pillar referral | come funziona il codice |
| `/faq` | FAQ referral | cluster domande |
| `/tesla-assisted-driving-italia` | Guida assistita (ex FSD) approvata in Italia il 20/11/2026 | `fsd italia`, `tesla assisted driving`, `guida autonoma tesla italia` |
| `/autopilot-tesla` | Cosa cambia per Autopilot base, avanzato e FSD comprato | `autopilot tesla`, `autopilot avanzato`, `trasferimento fsd` |
| `/software` | Grok / aggiornamenti | `grok tesla italia` |
| `/ricarica` · `/ricarica-domestica` | Supporto E-E-A-T | non traffico |
| `/privacy` · `/cookie` | Legali | — |

Redirect 301: `/guida/come-funziona-il-referral-tesla`, `/referral-tesla-model-y`, `/referral-tesla-model-3`, `/referral-tesla-model-s`, `/referral-tesla-model-x`, `/prezzi`, `/incentivi`.

Nel 2026 sono idonei al referral **solo Model 3 e Model Y** nuove, comprate da Tesla. **Non vale sull'usato.**

## Content collections

Aggiornare il testo senza toccare i layout:

- `src/content/cities/` — sezioni città di `/consegna`
- `src/content/stores/` — Store/Delivery Center
- `src/content/software-notes/` — FSD e Grok
- `src/content/wait-times.json` — attese configurate vs pronta consegna
- `src/content/prices.json` — listino (verificare su Tesla.com)
- `src/content/models.json` — pillar Model 3 / Model Y
- `src/content/availability.json` — stock e consegna stimata dal configuratore, con data (box `StockStatus` su /consegna e /tempi-di-consegna). Da ricontrollare a ogni inizio e fine trimestre: se la data è vecchia il box diventa una promessa falsa

## SEO / GEO

- Un H1 con keyword; H2 come domande o query esatte; quick-answer estraibile subito dopo l'H1.
- Box «Punti chiave»; «Ultimo aggiornamento: {MESE ANNO}» (`VERIFIED_DATE` in `src/consts.ts`).
- Schema: `Article` + `FAQPage`; `ItemList` su tabelle. **Niente `LocalBusiness`** su `/store-tesla-italia`.
- Canonical, hreflang `it-IT`, sitemap Astro, `robots.txt` con GPTBot, OAI-SearchBot, PerplexityBot, ClaudeBot, Google-Extended.

## Analytics e Search Console

- **GA4:** `PUBLIC_GA_ID` (produzione: `G-FLVRTYBGDW`). Consent Mode v2 **advanced**: `gtag.js` sempre caricato; default storage `denied`; `url_passthrough` e `ads_data_redaction`; al consenso `analytics_storage: granted`. Scelta in cookie di prima parte `cookie-consent` (non `localStorage`).
- Eventi: `referral_click` (`data-referral-cta`, `cta_position`, `page_path`, `model`) e `whatsapp_click` su `wa.me`, entrambi con `transport_type: 'beacon'` anche senza consenso (DebugView). Helper: `src/lib/analytics.ts` → `track()`.
- Facoltativi cookieless: `PUBLIC_UMAMI_ID`, `PUBLIC_PLAUSIBLE_DOMAIN` (non si caricano se vuoti).
- **GSC:** proprietà **Dominio** verificata via DNS TXT. Opzionale: `PUBLIC_GSC_VERIFICATION`.

Env di produzione: Netlify → Site configuration → Environment variables.

## Da aggiornare

- `VERIFIED_DATE` e listino in `src/content/prices.json` a ogni verifica su Tesla.com
- Tempi in `wait-times.json` e indirizzi in `stores/` / `cities/` se Tesla sposta hub o finestre
- Termini Tesla / Octopus
- Privacy e cookie se cambia il tracciamento

## Guida assistita (dal 21/11/2026)

Fatti e date in `src/content/assisted-driving.json` (prezzo, paesi, scadenza trasferimento, fonti). Da ricontrollare sulle pagine Tesla Italia elencate nel file: quando la Commissione pubblica la decisione europea (attesa a gennaio 2027, dopo il sì del 15/12/2026), quando arriva la versione per Hardware 3 e se Tesla porta in Italia il referral per la guida assistita (al 28/12/2026 solo negli Stati Uniti). Il trasferimento del pacchetto comprato è finito il 20/12/2026. I dati non scritti da Tesla (49 € per chi ha Autopilot avanzato, conferma con la rotellina oltre il +10%, parcheggio non incluso in Europa) sono nel testo come racconti di chi l'ha provato.

## Date di verifica

- `REFERRAL_VERIFIED_DATE` (`src/consts.ts`): ultimo controllo del programma referral su tesla.com/it_it (pagina «Segnala e guadagna» e link ts.la). Compare in home, nel piè di pagina, nella tabella modelli e nel titolo per Google («dicembre 2026»). Aggiornarla ogni mese, dopo aver riaperto le due pagine.
- `PRICES_VERIFIED_DATE`: ultimo controllo dei listini Model 3 e Model Y sul configuratore (prezzo in contanti per privati). Vale per prezzi, schede modello, Model 3 2026 e Model Y Standard (riga «Ultimo aggiornamento» e `dateModified`). Al 07/12/2026 listini identici al 9/10.
- `VERIFIED_DATE`: data generale delle altre pagine (ricarica, store, software, FAQ…). Si cambia solo quando quelle pagine vengono riviste.
- `availability.json`: `checkedAt` è il controllo dello stock (vale per consegna e tempi di consegna), `configuredCheckedAt` la data delle stime di consegna del configuratore. Le stime si leggono solo aprendo il riepilogo ordine: da rifare a mano.
- `assisted-driving.json`: `publishedAt` è la data di pubblicazione delle guide, `checkedAt` l'ultimo controllo delle pagine Tesla, `euVoteOn` la data del voto europeo (passato il 15/12/2026). `countries` segue l'elenco della pagina Tesla Italia; la Svizzera non è nell'Unione e il conto dei paesi UE mancanti la esclude.
- Dal 30/10/2026 Tesla ha cambiato il referral in altri paesi (Stati Uniti) e il riassunto AI di Google lo riporta come generale. In Italia al 07/12/2026 vale ancora: la home lo dice nella sezione «Il referral Tesla vale ancora in Italia?».
