# AccountingJXML: Evidence příjmů a výdajů

#### **Vedoucí:**
* [Mgr. Luděk Bártek, Ph.D.](https://github.com/ludekbartek)

#### **Členové:**
* [Monika Ležatková](https://github.com/MonikaLezatkova)
* [Tomáš Madeja](https://github.com/TomasMadeja)
* [Martin Trubelík](https://github.com/MartinTrubelik)
* [Zdeněk David](https://github.com/Zdendav)

#### **Zadání:**

Studenti navrhnou a vytvoří desktopovou aplikaci v Javě pro evidenci příjmů a výdajů drobného živnostvníka, která bude data ukládat ve vhodné podobě do nativní XML databáze. K danému účelu studenti navrhnou strukturu XML dat a popíší ji ve formátu XML Schema. 
##### Systém by měl umět:
* zaevidovat nový příjem
* zaevidovat nový výdaj
* spočítat zisk/ztrátu od začátku účetního období (roku)
* provést export do dat ve vhodné podobě do PDF.
##### Ke každé platbě se budou evidovat následující údaje:
* údaje o plátci
* údaje o příjemci
* datum vystavení dokladu
* datum splatnosti dokladu
* seznam fakturovaných položek.

#### **Role:**
* XML databáze - [Tomáš Madeja](https://github.com/TomasMadeja)
* Funkcionalita - [Martin Trubelík](https://github.com/MartinTrubelik)
* GUI - [Monika Ležatková](https://github.com/MonikaLezatkova)
* Wiki, web - [Zdeněk David](https://github.com/Zdendav)

#### XML databáze
Textový popis: Naše databáze má uloženého majitele (Owner), který má tyto parametry
String name, String address, String ico, String dic, String bank, String note, String email, String telephone,
proto aby byl Owner korektní a bylo umožněno ho uložit, musí být všechny položky až na note vyplněny a projít kontrolou regulárních výrazů na předpokládané vstupy daných parametrů. Tato kontrola probíhá ve funkcionální části aplikace automaticky při vyplňování jednotlivých položek v GUI.
Jeho příjmy a výdaje jsou reprezentovány obchodem s entitou a vztahem, zda byla transakce nákup nebo prodej.