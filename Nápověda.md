# Nápověda k používání Integrovaného centrálního vyhledávací rozhraní INPROVE  

1) **Úvodní strana**  

![](https://user-images.githubusercontent.com/5946836/103207728-58496f00-48ff-11eb-9f29-1c2252199bc3.png)


Vstupní stránka integrovaného centrálního vyhledávacího rozhraní INPROVE poskytuje základní informace o zapojených datových setech a nástrojích. Prostřednictvím symbolu v pravém horním rohu


![](https://user-images.githubusercontent.com/5946836/103208174-46b49700-4900-11eb-8867-a68ad44928be.png)

je možné se přímo propojit do zdrojového systému. Vstupní stránka také obsahuje vyhledávací okno, kam se vpisují formou slova či kombinace slov požadované vyhledávací dotazy.  

![03](https://user-images.githubusercontent.com/5946836/103208262-7bc0e980-4900-11eb-96e3-5f8c9fa23837.png)



**Vyhledávání**

Vyhledávání kopíruje vyhledávací mechanismy využívané Registrem digitalizace:

* Nerozlišují se malá a velká písmena, ale rozlišují se písmena s diakritikou
* Po odeslání dotazu jsou vyhledána synonyma a proběhne tzv. lemmatizace (, tj. doplnění slovníkových tvarů daného slova)
* Výsledky jsou seřazeny podle míry shody (předřazeny jsou záznamy, kde je zadané slovo názvem, poté je-li slovo obsaženo v názvu, následuje vyhledání z ostatních údajů atd.)  

  2) **Úvodní strana**  

**Zobrazení výsledků**  

Nativně se výsledky dotazu zobrazí **seřazené podle relevance** (tzn. podle míry shody hledaného výrazu a nabízených výsledků). Na levé straně rozhraní zobrazujícího výsledek dotazu je uveden počet výsledků ve zdrojových databázích. Výchozí členění dotazů je nastavené podle jejich pořadí, tzn. první je využit výsledek nacházející se ve Virtuální depozitní knihovně.


![04](https://user-images.githubusercontent.com/5946836/103208530-246f4900-4901-11eb-9aa0-7263d7a4871b.png)

K tomuto výsledku jsou následně připojena další data ze systémů, které mají pro daný vyhledávací dotaz adekvátní zpětnou vazbu. Barevný proužek po straně záznamu označuje počet výskytů daného záznamu napříč zdrojovými databázemi. Zeleným proužkem jsou označena data, která jsou dostupná ve Virtuální depozitní knihovně, tmavě modrým proužkem data dostupná v Registru digitalizace, červeným proužkem data dostupná v Registru odkyselování, žlutým proužkem v Databázi provenienčních znaků a konečně světle modrým proužkem v nástroji pro evidenci periodik (obsah této databáze se v současné době buduje a tento atribut tak nemají prakticky žádné dokumenty; data budou zveřejněna po kompletaci regionální mutace titulu, což je časově velmi náročná záležitost).

![05](https://user-images.githubusercontent.com/5946836/103208673-8d56c100-4901-11eb-941b-528b7ede6215.png)



Výsledek vyhledávání je implicitně nastavený jako kompletní. Výstup lze zúžit po zatrhnutí tlačítka „Skrýt detail“.

![06](https://user-images.githubusercontent.com/5946836/103208757-c2631380-4901-11eb-9f21-39ca4840433c.png)


Toto tlačítko se následně změní do podoby „Zobrazit detail“, které zpětně rozbalí skryté hodnoty.


### Další možnosti zobrazení výsledků

Vzhledem k faktu, že centrální vyhledávací rozhraní INPROVE aktivně komunikuje se zdrojovými databázemi prostřednictvím pokročilého API rozhraní, umožňuje dále používat filtry a facetové vyhledávání, které je použito v těchto zdrojových nástrojích. Po prokliknutí na Registr digitalizace

![07](https://user-images.githubusercontent.com/5946836/103209003-3d2c2e80-4902-11eb-90e1-4f7d735065a6.png)


se tak zobrazí informace o nativní digitální knihovně, stavu zpracování či vlastníku originálního dokumentu.

![08](https://user-images.githubusercontent.com/5946836/103209075-75cc0800-4902-11eb-86b1-b6803443619e.png)


Obdobná situace platí i u Registru odkyselování, kde si je možná data následně filtrovat dle vlastníka, druhu vazby, typu papíru či poškození vazby.

Všechny tyto filtry kopírují facetové vyhledávání u nativních systémů. Nelze přidávat žádná další pole, která se v původních nástrojích nevyskytují.

V záhlaví systému si lze variabilně zobrazit ještě časovou osu s údaji o množství vydaných svazků v daném časové období.


![09](https://user-images.githubusercontent.com/5946836/103209361-3d78f980-4903-11eb-9aab-d44a7f17beb9.png)
![10](https://user-images.githubusercontent.com/5946836/103209445-6ac5a780-4903-11eb-8355-ef09601e0eb6.png)


  3) **Propojení na další systémy**
Integrované centrální vyhledávací rozhraní INPROVE je v rámci výsledků vyhledávání napojeno i na další, jiné než zdrojové, knihovnické systémy – digitální knihovny Kramerius, záznamy v knihovním systému či originální metadata. Po rozkliknutí uvedených odkazů se otevře v další záložce příslušný systém – vždy na dotčeném dokumentu.

![11](https://user-images.githubusercontent.com/5946836/103209519-9c3e7300-4903-11eb-8020-c1ff293c7194.png)

Příklad přesměrování na digitální knihovnu Kramerius.  
![12](https://user-images.githubusercontent.com/5946836/103209520-9cd70980-4903-11eb-832d-da6010f723d6.png)




