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

- `index.html` – celý hlavní web v jednom souboru: CSS v `<style>`, HTML, JavaScript dole. Sekce jsou označené komentáři (`/* ========== 08 / HERO ========== */`, `<!-- ========== NÁPOJOVÝ LÍSTEK ========== -->`, `// 01 / DATA & LOCAL STORAGE` …).
- `informace.html` – podstránka „Informace“ (právní údaje o provozovateli, prodej alkoholu, alergeny, spotřebitelské spory, osobní údaje a cookies). Používá stejné CSS jako hlavní stránka (zkopírované v jejím `<style>`); změny designu sdílených částí (navigace, patička) proveď v obou souborech.
- `vercel.json` – `cleanUrls: true`, `trailingSlash: false`.
- `robots.txt`, `sitemap.xml` – doména `https://www.fenixbar.cz`. Novou podstránku přidej do sitemapy.
- `fonts/` – BenguiatStd-Medium, Futura Medium. Obrázky: `fenixlogo.png` (logo v patičce), `fenixfotka.webp` (fotka v hero, na webu s průhledností 50 % přes tmavé pozadí), `favicon.png`, `thumbnail.png`.
- `piva/` – loga piv pro pás „Jaká piva čepujeme?“ (`radegast.png`, `pilsner-urquell.png`, `kozel.png`).

## Pravidla, která nesmíš porušit

- **Čisté adresy:** odkazy piš jako `/` a `/informace`, nikdy `index.html` ani `informace.html`. Odkazy na sekce hlavní stránky z podstránky: `/#menu` apod. Skript „CLEAN URLS“ na konci obou stránek posouvá na sekce bez `#` v adresním řádku – zachovej ho.
- **Cookiebot musí zůstat první `<script>` v `<head>`** na všech stránkách (hned za `<meta charset>`). V patičce je odkaz „Nastavení cookies“ (`javascript:Cookiebot.renew()`). Nová stránka musí mít obojí.
- **Navigace:** položky Novinky, Nápojový lístek, O nás, Rezervace, Informace – v hlavičce i v patičce, na všech stránkách. Na počítači a tabletu je hlavička vycentrovaná bez loga. Na mobilu (do 640 px a nízké obrazovky na šířku) je v hlavičce vlevo logo FÉNIX (`fenixlogo.png`) a vpravo burger menu, které vysune navigaci (skript `MOBILE NAVIGATION`, funkce `closeMobileMenu()` je volaná i ze skriptu CLEAN URLS).
- **Hero:** hero spolu s oranžovým běžícím pásem vyplní přesně první obrazovku pod hlavičkou (`calc(100svh - var(--hdr) - var(--tape))`, výšku hlavičky `--hdr` a pásu `--tape` nastavuje skript) – rozhodnutí majitele. První obrazovka tedy končí hned pod pásem. Pro nízké obrazovky na šířku je blok `HERO: LOW / LANDSCAPE SCREENS` na konci CSS (menší logo a mezery).
- **Písma:** nadpisy a tlačítka Benguiat (Typekit `itc-benguiat`, proměnná `--serif`), texty Jost z Google Fonts (proměnná `--sans`).
- **Barvy:** oranžová `#ff6323`, světlý text warm ivory `#ffdfa1`, pozadí `#0e0804`. Animace (pásy, gradient v pozadí, odhalování sekcí) se vypínají při `prefers-reduced-motion`.

## Nápojový lístek

- Data jsou v poli `const DEF=[…]` v `index.html` (sekce `// 01 / DATA & LOCAL STORAGE`). Položka: `["Název","objem/ks","cena,-"]`.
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
