---
name: dokonaly-trik
description: Vytvoř náhledovku Dokonalý trik ve stylu uložených vzorů RECENZE KARET z nové uživatelovy fotografie. Použij při vyvolání /dokonaly-trik nebo $dokonaly-trik a při požadavku na tento konkrétní styl náhledovky.
---

# Dokonalý trik

Uživatel chce opakovaně stejnou šablonu náhledovky; mění se pouze fotografie produktu. Přiložená nová fotka je podklad pro hotový obrázek, ne žádost o rozbor stylu. Rovnou vytvoř výsledek, ne návrh postupu. Komunikuj česky.

## Uložené vzory

Tyto soubory patří ke skillu a zůstávají dostupné i bez původního chatu:
- [Hlavní vzor – Avengers](assets/reference-avengers.png)
- [Dune](assets/reference-dune.png)
- [Rick a Morty](assets/reference-rick-morty.png)

Prohlédni hlavní vzor a novou fotku. Další dva vzory ukazují, že grafická vrstva je neměnná i pro různé produkty. Při použití nástroje předávej skutečné lokální cesty, vyřešené relativně k adresáři tohoto skillu. Staré produkty ze vzorů nesmějí být ve výsledku.

## Pevná šablona

Rozměry jsou vztažené k plátnu 1280 × 720 (16:9). Při vyšším rozlišení škáluj vše poměrně.

- Sytě růžové plátno, přibližně #DB145B. Fotografie uvnitř obdélníku od (20, 20) do (1260, 704), zaoblení přibližně 58 px. Růžový okraj přibližně 20 px nahoře a po stranách, 16 px dole. Barvy a tvar přebírej vizuálně ze vzoru.
- Levá strana fotografie je černá s měkkým přechodem do fotky vpravo. Plocha pod textem a šipkou má být téměř černá. Produkt dominuje pravé polovině, zhruba x=640–1240, a je dostatečně velký a ostrý.
- Horní bílý pravoúhlý pruh x=0–577, y=75–200. Obsahuje přesně „RECENZE“, sytě růžově přibližně #FF0055, velkým velmi tučným bezpatkovým písmem podle vzoru. Text začíná přibližně x=32, y=90. Výška verzálek přibližně 84 px.
- Hned pod ním antracitový pruh přibližně #292929, x=0–433, y=200–325. Obsahuje přesně „KARET“, bíle, se stejnou typografií, začátek přibližně x=32, y=217. Pruhy zasahují až k levému okraji celého plátna přes růžový rám; nezaoblovat je.
- Pod pruhy je identická silná bílá ručně kreslená zahnutá šipka. Začíná přibližně (131, 325), vede dolů a obloukem doprava přes (180, 456), končí hrotem kolem (555, 425). Horní rameno hrotu začíná kolem (420, 367), dolní kolem (459, 536). Tah asi 18–22 px, lehce nepravidelný, kulaté konce. Zachovat její tvar, velikost i umístění ze vzoru.
- Bez dalších nápisů, log, odznaků, dekorací nebo nových efektů. Výchozí text je vždy RECENZE / KARET, i když uživatel pošle pouze fotku. Název skillu „Dokonalý trik“ se do obrázku nepřidává.

## Vytvoření

Použij dostupný nástroj pro generování/úpravu obrázků a jeho pravidla; je-li dostupný skill imagegen, načti ho. Jde o úpravu podle obrazové reference. Do editace předej hlavní vzor a novou fotku (případně další uložené vzory, pomohou-li). U lokálních souborů použij referenced_image_paths; před úpravou je prohlédni. Pokud nový obrázek existuje jen v konverzaci, zvol podporovaný způsob zahrnutí všech potřebných obrázků. Nevynechávej novou fotku z obrazových vstupů.

Zadej úpravu ve smyslu: „Zachovej grafickou šablonu první reference co nejpřesněji: růžový rám, zaoblení, černý levý přechod, oba pruhy, přesný text RECENZE KARET, typografii i bílou kreslenou šipku. Nahraď pouze původní produktovou fotografii novou přiloženou fotografií. Nový produkt umísti velký vpravo. Zachovej jeho skutečný design, potisk, barvy a proporce, nic na něm nepřekresluj ani nevymýšlej. Žádný starý produkt ze vzoru. Výsledek 16:9, cílově 1280 × 720, neprůhledný.“

Přizpůsob pouze výřez a měřítko nové fotky, aby produkt neležel pod textem a byl zřetelný. Je-li nutné doplnit pozadí, doplň pouze prostředí. Nevymýšlej jiný produkt. Výslovné změny od uživatele mají přednost před výchozí šablonou.

Pokud chybí nová fotografie, požádej stručně o její přiložení. Na styl, texty, barvy a rozměry se znovu neptej. Není nutné žádat o původní vzory, jsou zde uložené.

Před předáním zkontroluj oba přesné nápisy, rám, šipku, čitelnost produktu a shodu se vzorem. Viditelné odchylky oprav dostupným editačním nástrojem. Netvrď, že výsledek je pixelově totožný, pokud to není ověřené. Vrať hotový obrázek přímo v chatu a případný dostupný soubor ke stažení, s krátkým českým doprovodem.
