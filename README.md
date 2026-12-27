# Plánování tras autobusů

Interní webová aplikace pro plánování náhradní autobusové dopravy.
Plánovač v ní sestaví linku z bodů na mapě, spočítá délky a časy jízdy, přidá spoje a vygeneruje
jízdní řád připravený k tisku nebo exportu do XLS. Čtenáři mohou plány procházet bez možnosti změn.

> Tento README je stručná prezentace projektu. Technický popis a návod k instalaci jsou v dalších souborech privátního repozitáře.

## Co aplikace umí

**Trasy a linky**
- **Linky** s číslem, názvem, dopravcem a platností od–do. Každá linka má dva směry: **tam** a **zpět**.
- **Body trasy** z knihovny zastávek nebo zadané přímo na mapě či souřadnicemi.
- **Výpočet trasy** silničním routingem: délka a čas každého úseku.
- **Rychlosti** v obci, mimo obec a na dálnici, s výchozími hodnotami v globálním nastavení. Ruční časy mezi zastávkami lze jedním tlačítkem vrátit na výpočet podle rychlosti.
- **Typ úseku** u každého bodu (v obci, mimo obec, dálnice). Podle obcí se určí automaticky, dá se ručně přepsat.
- **Kopie trasy** pro opakující se výluky: vznikne nová, zatím neuložená linka.
- **Rozpracovaná linka** se ukládá na server, takže přežije obnovení stránky.
- **Sdílený odkaz** na linku pro čtenáře, který linku jen prohlíží a nemůže ji měnit.

**Spoje a jízdní řád**
- **Spoje** s časem startu. Časy zastávek a km spoje se dopočítají. Cena se počítá z ceny za km.
- Upozornění na **duplicitní odjezdy a překryvy spojů** (uložení to neblokuje).
- **Jízdní řád** s textem pod tabulkou (globální výchozí text, který lze u linky upravit), tisk a export do XLS se stylováním.
- **Tisk přehledu trasy do PDF**: body s km a minutami, tabulka spojů s časy, km a cenou.
- **Atributy spojů** (pracovní dny, sobota, neděle a svátky, bezbariérový spoj, jiná trasa, čísla) z knihovny atributů. Přiřazují se ke spojům a jsou vidět v jízdním řádu, v tisku, v exportu do XLS i v přehledu trasy, vždy s legendou.

**Historie verzí**
- Každá uložená změna vytvoří verzi, pokud se obsah opravdu změnil. Drží se posledních 20 verzí.
- Seznam verzí ukáže počet změn oproti předchozí verzi a zvýrazní, co se změnilo.
- Lze porovnat libovolné dvě verze a starší verzi načíst do editoru. Uloží se až jako nová verze, aktuální verze se nepřepíše bez vědomí uživatele.

**Knihovna zastávek**
- Vyhledávání podle názvu a obce. Zastávku nelze smazat, dokud je použitá v nějaké trase.

**Přehled a nastavení**
- **Úvodní stránka** s popisem aplikace a postupem práce (přístupná i bez přihlášení). **Přehled** je na samostatné adrese a obsahuje počty, součet km a ceny spojů a položky ke kontrole (končící platnost, linka bez spojů, body bez zastávky, neaktuální výpočet).
- **Globální nastavení** pro administrátora: výchozí text jízdního řádu, rychlosti, zoom kolečkem v mapě, kontakt na správce a odeslání testovacího e-mailu.

**Účty**
- Registrace, zapomenuté heslo a nastavení hesla odkazem e-mailem.
- Přihlášení jménem nebo e-mailem. Zobrazení hesla ikonou oka.
- Změna e-mailu jen na žádost správce. Stará adresa dostane odkaz na vrácení změny.
- Odhlášení po 60 minutách nečinnosti. Volba **„Zůstat přihlášen“** to vypne nejdéle na 16 hodin.

**Logy (jen administrátor)**
- Přehled aktivity s hledáním a exportem do CSV: přihlášení, změny účtů, úpravy tras, otevření tras a exporty jízdního řádu.
- Technický log chyb s automatickým zkrácením a rotací souboru.

## Role

| Role | Co může |
|------|---------|
| **Administrátor** | Vše: správa uživatelů, nastavení, logy, úpravy tras a zastávek. Roli prvního správce nemění nikdo, roli ostatních správců mění jen první správce |
| **Plánovač** | Trasy, zastávky, mapa, atributy jízdního řádu, nastavení, historie verzí |
| **Čtenář** | Přehled, seznam tras a jízdní řád jen ke čtení (náhled, tisk, XLS). Bez úprav |

## Bezpečnost a právo

- Přístup mají jen přihlášení uživatelé. Oprávnění se kontrolují na serveru podle role. Formuláře chrání CSRF token.
- Každá uložená změna linky má číslo verze, takže se nepřepíše cizí úprava (optimistické zamykání).
- Audit log zapisuje přihlášení, změny účtů, nastavení, zastávek a tras, otevření tras a exporty jízdního řádu.
- Hesla se ukládají jako hash. Pokusy o přihlášení a reset hesla jsou omezené. Přihlášení je svázané s heslem, takže reset hesla odhlásí ostatní relace.
- Konfigurace (databáze, e-mail, klíče API) je v souboru `.env`, který se do repozitáře nedostane.
- Podmínky použití mapového API se respektují: aplikace neukládá dlaždice ani snímky mapy. Ukládají se vstupy trasy a výsledky výpočtu, které API povoluje.

## Technologie

| Část | Použito |
|------|---------|
| Backend | PHP 8.3+ (testováno na 8.4), vlastní jednoduchý router a kernel bez frameworku |
| Databáze | MariaDB / MySQL, PDO, migrace v čistém SQL (`migrations/`) |
| Export | PhpSpreadsheet (XLS se stylováním) |
| E-maily | PHPMailer přes SMTP |
| Frontend | Vue 3, Vuex 4, Vue Router 4, Vite, Tailwind CSS |
| Mapa | Leaflet a dlaždice a routing z API Mapy.com |
| Testy | PHPUnit 11 (unit i integrační nad DB), Vitest a jsdom |

## Struktura repozitáře

```
src/          PHP backend
  Auth/         přihlášení, účty, role, session
  Core/         konfigurace, DB, migrace, audit, omezení pokusů
  Http/         router, kernel, JSON a souborové odpovědi, CSRF
  Logs/         přehled logů a export
  Mail/         e-mailové šablony a odesílání
  Maps/         token a vyhledávání míst (API Mapy.com)
  Planning/     linky, zastávky, verze, koncepty, nastavení, jízdní řád, přehled
  Routing/      výpočet trasy (API Mapy.com)
migrations/   SQL migrace (čísluje se, spouští se jen dopředu)
frontend/     Vue aplikace (api, components, map, store, views)
tests/        PHPUnit testy (unit a integrační)
bin/          skripty: migrace, založení administrátora
docs/         architektura a poznámky k API
public/       vstupní bod (index.php) a sestavený frontend
```

## Spuštění (stručně)

1. Nainstalovat závislosti: `composer install` v kořeni a `npm install` ve složce `frontend/`.
2. Zkopírovat `.env.example` do `.env` a doplnit přístup k databázi, SMTP a klíče API Mapy.com.
3. Spustit migrace: `php bin/migrate.php` (po každé aktualizaci).
4. Založit administrátora: `php bin/create-admin.php` (podle výpisu skriptu).
5. Sestavit frontend: `npm run build` ve složce `frontend/`.
6. Nasměrovat web server na složku `public/`.

Testy: `vendor/bin/phpunit` v kořeni a `npm test` ve složce `frontend/`.

## Stav projektu

- Aplikace je interní prototyp. Není připravená pro veřejný provoz.
- Trasy se počítají přes API Mapy.com a spotřebovávají kredity. Mapa se proto na stránce nenačítá automaticky.
- Backend i frontend mají automatické testy (PHPUnit a Vitest). Vzhled a interakce se průběžně ladí a ověřují ručně.

## Co může přijít dál

- Hromadný import zastávek a linek.
