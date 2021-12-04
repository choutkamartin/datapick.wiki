Use cases are written in the Czech language.

Dle: https://wiki.knihovna.cz/index.php/Use_Case#P.C5.99.C3.ADklad

# Kdo používá nástroj?
Nástroj bude používat osoba, která bude chtít svá data označit. Osobou může být:
* Jednotlivec, vyžadující menší počet označených dat, k osobním účelům a projektům.
* Tým v malém či středním podniku, který nemá dostatek kapacity na anotaci středního počtu dat.
* Velký podnik či korporace, který vyvíjí aplikaci, má finance, a potřebuje velké množství přesných dat. 

## Use case č. 1
* Titulek: Zřízení účtu
* Popis: Uživatel si chce zřídit účet pro možnost komunikace s nástrojem či API nástroje.
* Primární aktér: Uživatel
* Podmínky: Uživatel má přístup k internetu, má funkční e-mailovou schránku, webová stránka nástroje je funkční a běží bez problémů.
* Ověření úspěšného průběhu případu užití: O vytvořeném uživateli je uložen záznam do databáze, uživatel dostane potvrzení o úspěšné registraci na obrazovce a do e-mailové schránky.

1. Webová stránka uživateli zobrazuje úvodní stránku.
2. Uživatel nachází tlačítko "Registrovat se".
3. Webová stránka přenese uživatele na stránku, kde se může registrovat.
4. Uživateli se zobrazí registrační formulář, kde musí vyplnit svoji e-mailovou schránku.
5. Uživatel vyplní údaje a klikne na dále.
6. Webová stránka uživateli zahlásí, že byl na jeho e-mailovou schránku zaslán odkaz, pomocí něhož může pokračovat v registraci.
7. Uživatel se přesune do své e-mailové schránky, najde e-mail a klikne na odkaz.
8. Odkaz v novém okně otevře stránku, kde je další krok registrace, zde si uživatel nastaví heslo a vyplní jméno a příjmení.
9. Uživatel klikne na "Registrovat".
10. Webová stránka provede validaci zadaných dat a při úspěšné validaci zobrazí hlášku, že byla jeho registrace úspěšná.
11. Webová stránka přenese uživatele na hlavní stránku uživatelského účtu.
12. Na e-mailovou schránku bude zaslán odkaz o úspěšné registraci.