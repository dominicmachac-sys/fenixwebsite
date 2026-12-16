# FÉNIX Pub & Music Bar – web fenixbar.cz

Statický web baru FÉNIX Pub & Music Bar v Kroměříži. Majitel a správce: Dominik Machač.
S majitelem komunikuj česky. Všechny texty na webu jsou česky.

## Jak pracovat

- Na `main` nikdy necommituj přímo. Každá změna jde do vlastní větve a pull requestu.
- Vercel ke každému PR sám vytvoří náhled (preview). Do popisu PR napiš česky, co se mění a co bylo ověřeno.
- PR mergni (a tím změnu zveřejni) až po souhlasu majitele. Po merge Vercel nasadí `main` na fenixbar.cz.
- Majitel někdy upravuje `index.html` přímo na GitHubu. Před prací si vždy stáhni aktuální `main`.
- Před odevzdáním změnu ověř v prohlížeči na počítači, tabletu i mobilu (na výšku i na šířku).

## Soubory

- `index.html` – hlavní stránka: HTML a dole JavaScript (lístek, editor, CLEAN URLS). Sekce jsou označené komentáři (`<!-- ========== NÁPOJOVÝ LÍSTEK ========== -->`, `// 01 / DATA & LOCAL STORAGE` …).
- `informace.html` – podstránka „Informace“ (právní údaje o provozovateli, prodej alkoholu, alergeny, spotřebitelské spory, osobní údaje a cookies). Navigace a patička mají stejné HTML jako na hlavní stránce; když je měníš, uprav obě stránky.
- `assets/site.css` – styly FÉNIXu sdílené oběma stránkami (barvy, písma, hero, běžící pás, novinky, lístek, rezervace, podstránka Informace). Sekce jsou označené komentáři (`/* ========== 03 / HERO ========== */` …).
- `assets/system.css`, `system.js`, `motion/`, `layout/`, `ui/`, `moments/` – systém vzhledu převzatý ze skillu `design-taste-frontend` (`.claude/skills/design-taste-frontend`). Tyto soubory needituj, změny dělej v `assets/site.css`.
- `vercel.json` – `cleanUrls: true`, `trailingSlash: false`.
- `robots.txt`, `sitemap.xml` – doména `https://www.fenixbar.cz`. Novou podstránku přidej do sitemapy.
- `fonts/` – BenguiatStd-Medium, Futura Medium (na webu se nenačítají; nadpisy jsou v ITC Benguiat z Adobe Fonts, text ve Figtree z Google Fonts). Obrázky: `fenixlogo.png` (navigace), `fenix-hero-logo.png` (logo v hero), `fenixfotka.png` (originální fotka baru v hero), `favicon.png`, `thumbnail.png`.
- `.vercelignore` – `.claude`, `.taste-skill`, `skills-lock.json` a CLAUDE.md se na fenixbar.cz nenasazují.

## Pravidla, která nesmíš porušit

- **Čisté adresy:** odkazy piš jako `/` a `/informace`, nikdy `index.html` ani `informace.html`. Odkazy na sekce hlavní stránky z podstránky: `/#menu` apod. Skript „CLEAN URLS“ na konci obou stránek posouvá na sekce bez `#` v adresním řádku – zachovej ho.
- **Cookiebot musí zůstat první `<script>` v `<head>`** na všech stránkách (hned za `<meta charset>`). V patičce je odkaz „Nastavení cookies“ (`javascript:Cookiebot.renew()`). Nová stránka musí mít obojí.
- **Navigace:** položky Novinky, Nápojový lístek, O nás, Rezervace, Informace – v hlavičce (desktop i mobilní menu) i v patičce, na všech stránkách.
- **Hero:** originální fotka baru `fenixfotka.png` a výška `clamp(440px, calc(100svh - 140px), 680px)`, aby byl hned pod ním vidět oranžový běžící pás. Pro nízké obrazovky na šířku je blok `HERO: LOW / LANDSCAPE SCREENS` v `assets/site.css`. Fotku ani výšku neměň bez souhlasu majitele.
- **Barvy:** oranžová `#ff6323`, světlý text (warm ivory) `#ffdfa1`, podklad `#0e0804` (tokeny v `assets/site.css`).

## Skill design-taste-frontend

- Vzhled webu vychází ze skillu `design-taste-frontend` (nainstalovaný v `.claude/skills/`). Při úpravách vzhledu ho použij a pusť jeho kontroly (`copy-lint.mjs`, `consistency.mjs`, `gate.mjs`).
- Pravidla z tohoto souboru mají před skillem přednost: skutečná adresa s číslem popisným, telefon a IČO zůstávají, fotky z fotobank se nevydávají za FÉNIX, hero a jeho výška zůstávají. Výjimky z kontrol skillu jsou zapsané s důvodem v `.taste-skill/waivers.json`.

## Nápojový lístek

- Data jsou v poli `const DEF=[…]` v `index.html` (sekce `// 01 / DATA & LOCAL STORAGE`). Položka: `["Název","objem/ks","cena,-"]`. Na webu se ukazuje celý lístek najednou jako text ve skupinách (bez záložek); každá kategorie je jedna skupina.
- Ceny piš ve formátu `41,-`, objemy `0,5 l`, kusy `1 ks`.
- **Při každé změně lístku zvyš verzi klíče `MKEY`** (`fenix_menu_v6` → `fenix_menu_v7` …). Jinak prohlížeče, které mají uloženou starší verzi z editoru „Upravit lístek“, ukážou staré ceny.
- Zdrojem pravdy je tištěný ceník (majitel posílá fotky). Pořadí položek drž podle něj. Položky, které na ceníku nejsou, neodstraňuj bez potvrzení.

## Údaje o provozovateli (neměnit bez potvrzení)

- Provozovatel: Dominik Machač, IČO 23527013, fyzická osoba zapsaná v živnostenském rejstříku
- Sídlo: Jánská 12/17, 767 01 Kroměříž
- Provozovna (adresa baru na webu, mapy, strukturovaná data): Moravská 2815/59, 767 01 Kroměříž
- Telefon: +420 773 150 033, Facebook: fenixbar.km
- Otevírací doba: Po–Čt 16:00–02:00, Pá–So 16:00–05:00, Ne zavřeno

## Co nedělat

- Nevymýšlej recenze, citace hostů ani jiný obsah, který by vypadal jako skutečný. Recenze z Google jsou na webu jen jako odkazy (box „Byli jste u nás?“ v sekci Rezervace: napsat recenzi `https://g.page/r/CTMmXbLRjhDAEAE/review`, přečíst recenze na profilu v Mapách). Texty recenzí na web nekopíruj a nevkládej widgety ani Google API bez dohody.
- Nepřidávej sledovací skripty (Google Analytics, Meta Pixel …) bez dohody; Cookiebot je musí blokovat a text o osobních údajích na `informace.html` je třeba upravit.
