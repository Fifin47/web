# ondrejfila.cz

Osobní statický web nasazený přes GitHub Pages.

Repozitář slouží pro jednoduchý osobní web, neveřejně propagovanou pracovní sekci `/lab/` a menší klientské projekty bez backendu.

## Aktuální URL struktura

```text
https://ondrejfila.cz/
```

Neutrální placeholder stránky.

```text
https://ondrejfila.cz/lab/
```

Skutečný osobní web Drak.

```text
https://ondrejfila.cz/lab/apps.html
```

Katalog aplikací a projektů.

```text
https://ondrejfila.cz/lab/projekty/rodokmen/
```

Projekt Rodokmen.

## Struktura repozitáře

```text
web/
├── index.html
├── README.md
├── .gitignore
├── .nojekyll
└── lab/
    ├── index.html
    ├── ideas.html
    ├── apps.html
    ├── style.css
    ├── script.js
    ├── content.js
    ├── README_EDITACE.md
    └── projekty/
        └── rodokmen/
            └── index.html
```

## Princip

Root domény `ondrejfila.cz` záměrně obsahuje jen neutrální placeholder.

Reálný obsah webu je posunutý pod cestu:

```text
/lab/
```

Tato cesta není aktivně propagovaná. Nejde ale o skutečné zabezpečení — kdo zná přesnou URL, může obsah otevřít.

## Deployment

Hosting běží přes GitHub Pages.

Produkční větev:

```text
main
```

Publikační zdroj:

```text
main / root
```

Každý push do větve `main` automaticky nasadí novou verzi webu.

## Běžný pracovní postup

1. Vytvoř pracovní větev z aktuálního `origin/main`. Název `docs/uprava-readme` nahraď názvem své změny.

   ```cmd
   cd /d C:\GIT\web
   git status --short
   git fetch origin
   git switch -c docs/uprava-readme origin/main
   ```

   Pokud `git status --short` vypíše rozpracované změny, vyřeš je před založením větve.

2. Po úpravě souborů zkontroluj `git status` a `git diff`. Do commitu přidej jen soubory, které patří ke změně. Před commitem zkontroluj jejich obsah pomocí `git diff --staged`.

   ```cmd
   git status
   git diff
   git add README.md
   git diff --staged
   git commit -m "Uprav pracovní postup v README"
   git push -u origin docs/uprava-readme
   ```

3. Na GitHubu otevři pull request z pracovní větve do `main`. V záložce **Files changed** ověř celý rozsah změn. Pokud GitHub zobrazí automatické kontroly, ověř jejich výsledek před sloučením.

4. Sloučení PR aktualizuje `main` a spustí nasazení přes GitHub Pages. Po dokončení nasazení ověř dotčenou stránku na `ondrejfila.cz`, pokud se změna týká webu.

## Důležité poznámky

- Repozitář je veřejný, protože GitHub Pages na bezplatném plánu publikuje z public repozitáře.
- Do repozitáře nepatří hesla, tokeny, soukromé dokumenty ani citlivá data.
- Data projektu Rodokmen se ukládají lokálně v prohlížeči přes `localStorage`.
- Zálohy Rodokmenu je potřeba dělat ručně přes export JSON.
- Soubor `style.css` neměnit bez důvodu; drží vizuální baseline webu.
- Obsah hlavního webu je řízený zejména přes `lab/content.js`.

## DNS

Doména je registrovaná u Forpsi.

DNS záznamy míří na GitHub Pages:

```text
ondrejfila.cz      A      185.199.108.153
ondrejfila.cz      A      185.199.109.153
ondrejfila.cz      A      185.199.110.153
ondrejfila.cz      A      185.199.111.153
www.ondrejfila.cz  CNAME  fifin47.github.io
```

GitHub Pages má nastavenou custom domain:

```text
ondrejfila.cz
```

HTTPS je vynucené přes GitHub Pages.
