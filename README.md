# Plánování tras autobusů

Interní webová aplikace pro plánování náhradní autobusové dopravy na uzavřených železničních tratích.
Dispečer v ní sestaví linku z bodů na mapě, spočítá délky a časy jízdy, přidá spoje a vygeneruje
jízdní řád připravený k tisku nebo exportu do XLS.

> Tento README je stručná prezentace projektu. Technický popis a návod k instalaci jsou v dalších souborech repozitáře.

## Co aplikace umí

- **Linky** s číslem, názvem, dopravcem a platností od–do. Každá linka má dva směry: **tam** a **zpět**.
- **Body trasy** z knihovny zastávek nebo zadané přímo na mapě či souřadnicemi.
- **Výpočet trasy** silničním routingem: délka a čas každého úseku.
- **Rychlosti** v obci, mimo obec a na dálnici, s výchozími hodnotami v globálním nastavení.
- **Typ úseku** u každého bodu (v obci, mimo obec, dálnice). Podle obcí se určí automaticky, dá se ručně přepsat.
- **Spoje** s časem startu. Časy zastávek a km spoje se dopočítají. Cena se počítá z ceny za km.
- **Jízdní řád** s textem pod tabulkou (globální výchozí text, který lze u linky upravit) a exportem do XLS se stylováním.
- **Knihovna zastávek** s vyhledáváním podle názvu a obce. Zastávku nelze smazat, dokud je použitá v nějaké trase.
- **Rozpracovaná linka** se ukládá na server, takže přežije obnovení stránky.
- **Přehled** s počty, součtem km a ceny spojů a položkami ke kontrole (končící platnost, linka bez spojů, body bez zastávky, neaktuální výpočet).
- **Globální nastavení** pro administrátora: výchozí text jízdního řádu, rychlosti a zoom kolečkem v mapě.

## Co je důležité z hlediska bezpečnosti a práva

- Přístup mají jen přihlášení uživatelé. Změny smí dělat administrátor. Formuláře chrání CSRF token.
- Každá uložená změna linky má číslo verze, takže se nepřepíše cizí úprava (optimistické zamykání).
- Změny nastavení a zastávek se zapisují do audit logu.
- Hesla se ukládají jako hash. Konfigurace (databáze, klíče API) je v souboru `.env`, který se do repozitáře nedostane.
- Podmínky použití mapového API se respektují: aplikace neukládá dlaždice ani snímky mapy. Ukládají se vstupy trasy a výsledky výpočtu, které API povoluje.

## Technologie

| Část | Použito |
|------|---------|
| Backend | PHP 8.3+ (testováno na 8.4), vlastní jednoduchý router a kernel bez frameworku |
| Databáze | MariaDB / MySQL, PDO, migrace v čistém SQL (`migrations/`) |
| Export | PhpSpreadsheet (XLS se stylováním) |
| Frontend | Vue 3, Vuex 4, Vue Router 4, Vite, Tailwind CSS |
| Mapa | Leaflet a dlaždice a routing z API Mapy.com |
| Testy | PHPUnit 11 (unit i integrační nad DB), Vitest a jsdom |

## Struktura repozitáře

```
src/          PHP backend
  Auth/         přihlášení, role, session
  Core/         konfigurace, DB, migrace, audit
  Http/         router, kernel, JSON a souborové odpovědi, CSRF
  Maps/         token a vyhledávání míst (API Mapy.com)
  Planning/     linky, zastávky, koncepty, nastavení, jízdní řád, přehled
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
2. Zkopírovat `.env.example` do `.env` a doplnit přístup k databázi a klíče API Mapy.com.
3. Spustit migrace: `php bin/migrate.php`.
4. Založit administrátora: `php bin/create-admin.php` (podle výpisu skriptu).
5. Sestavit frontend: `npm run build` ve složce `frontend/`.
6. Nasměrovat web server na složku `public/`.

Testy: `vendor/bin/phpunit` v kořeni a `npm test` ve složce `frontend/`.

## Stav projektu

- Aplikace je interní prototyp pro jednoho administrátora. Není připravená pro veřejný provoz.
- Trasy se počítají přes API Mapy.com a spotřebovávají kredity. Mapa se proto na stránce nenačítá automaticky.
- Ověřený je hlavně backend a logika výpočtů (testy). Vzhled a interakce se průběžně ladí.

## Co může přijít dál

- Dopracovat přehled na tabulku všech linek s km a cenou.
- Více uživatelských rolí a správa uživatelů.
- Export jízdního řádu do PDF pro tisk.
- Hromadný import zastávek a linek.
