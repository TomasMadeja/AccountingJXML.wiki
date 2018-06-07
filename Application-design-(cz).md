### Rozdělení projektu
Projekt byl rozdělen na tři funkční vrstvy + dokumentace a každou část dostal na starosti jeden z nás:
* <a href="https://github.com/TomasMadeja">Tomáš Madeja</a> - Database
* <a href="https://github.com/MartinTrubelik">Martin Trubelík</a> - Funkcionalita
* <a href="https://github.com/MonikaLezatkova">Monika Ležatková</a> - Grafické uživatelské rozhraní (GUI)
* <a href="https://github.com/Zdendav">Zdeněk David</a> - Web, wiki

### Návrh databáze
Pro ukládání údajů bylo nutné využít databázi. My jsme se rozhodli pro využití eXist-db. Je to open source databáze na XML technologii. Na rozdíl od většiny podobných databázových systémů umožňuje práci s XQuery a XSLT. V databázi ukládáme majitele, který je unikátní a uzavírá všechny obchodní transakce. Pro něj se následně ukládají jeho příjmy a výdaje a počítá výsledný zisk/ztráta za vybraná období. Dále ukládáme jednotlivé faktury. Každá faktura má uloženy osobní a kontaktní informace na obchodního partnera s kterým byl uzavřen obchod, počty a cenu jednotlivých položek, adresu dodání a den vydání a splatnosti faktury. Všechny tyto údaje se musí zapisovat do jednotlivých sloupců tabulky pro ukládání faktur. Protože veškerá kontrola pro ukládání údajů se provádí ve funkcionální vrstvě, nebylo nutné připravovat složité constrainty, ale počítá se, že všechny uložená data jsou konzistentní a validní.

### Návrh funkcionality
Funkcionalitu představuje vrstva, která spojuje databázi s GUI. Všechny požadavky od uživatele, které v GUI provádí je nutné vyhodnotit, údaje zadané do aplikace validovat, zda splňují očekávaný formát a zároveň zda jsou vyplněny všechny požadované položky a jedině potom umožnit zápis do databáze. Tato komunikace funguje oboustranně. Při počítání výsledného finančního obnosu za definované období je nutné vyčíst uložené položky z databáze, provést výpočty sum jednotlivých faktur a poté uživateli vypsat celkový výsledek.

### Návrh grafického uživatelského prostředí
První aplikační návrhy grafického prostředí byly vytvořeny v Swingu, ale z důvodů nekompatibility s jiným vývojovým prostředím než IDEA, snazší práce a přesného definování a úprav css jsme se rozhodli přejít na JavaFX. 