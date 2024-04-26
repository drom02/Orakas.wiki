# Ukázkové použití Orakas
Prvním krokem při používání Orakas musí být vytvoření minimálně jedné lokace, která bude sloužit jako domovská lokace pro nově vytvořené klienty. Pro vytvoření lokace je zapotřebí vyplnit dvě povinné položky – adresu lokace a její název a kliknout na tlačítko „Nová lokace“. Lokaci je zapotřebí vytvořit jako první, poněvadž lokace je jednou z povinných položek při tvorbě klienta. Ten při tvorbě potřebuje, kromě lokace, také vyplnit 
Poté lze vytvořit a správně nastavit veškeré potřebné klienty a asistenty skrze části aplikace popsané v druhé kapitole. 
Poté je zapotřebí na základě vstupů od asistentů upravit automaticky vygenerovanou šablonu dostupnosti asistentů, tak aby odpovídala skutečné situaci. Po uložení takto připravené šablony dostupnosti je zapotřebí upravit šablona požadavků klientů tak, aby odpovídala požadavkům každého asistenta. 
Po dokončení těchto příprav nezbývá nic jiného, než stisknout tlačítko „najít řešení“. Po chvilce bude vygenerováno řešení, což se projeví obsazením všech možných směn. Pomocí tlačítka „Ohodnoť řešení“, lze zobrazit, zda byly všechny požadavky úspěšně naplněny. Zároveň byl na plochu uložen excelový soubor obsahující report za daný měsíc.
 
## Hlavní obrazovka
Hlavní obrazovka je rozdělena na dvě části. Na levé straně obrazovky je menu s možnostmi a vybraným rokem a měsícem. Vybraný rok a měsíc určují, s jakým měsícem se právě pracuje a toto nastavení je vždy aplikováno pro celou aplikaci. (Vybraný měsíc lze změnit výběrem cílového roku a měsíce v kalendáři, který se nachází v horní části obrazovky a kliknutím na tlačítko vybrat datum. Tím dojde k potvrzení vybraného data.) 
Pod tlačítkem vybrat datum jsou tlačítka „Najít řešení“ a „Vymazat řešení“.  Po stisknutí „Najít řešení“ program najde řešení rozvrhu pro vybraný měsíc. Vymazat řešení pak odstraní současné řešení. 
Zbytek obrazovky obsahuje grafické zobrazení rozvrhu měsíce. Rozvrh je rozdělen na sloupce, kde každý sloupec reprezentuje den a řádky, přičemž každý řádek představuje směny klienta. Každý klient má dva řádky, které jsou barevně rozděleny. Světlé řádky představují denní směny, kdežto tmavé řádky představují noční směny. Při kliknutí na políčko reprezentující směnu se otevře menu zobrazující podrobné informace o daném dnu. Toto menu lze zavřít opětovným klepnutím na vybrané políčko.
Toto menu je, stejně jako hlavní obrazovka, rozdělené na dvě části. Levá část obsahuje informace, které se týkají celého dne, kdežto pravá část menu obsahuje informace o vybraném intervalu.
![hlavn_obrazovka](https://github.com/drom02/Orakas/assets/75013338/ba98083e-5dd1-49db-ad0d-4bfae0844f45)



## Úpravy směn 
Obrazovka úprav směn je rozdělena, podobně jako hlavní obrazovka, na menu a grafické zobrazení dostupnosti asistentů. Ze seznamu asistentů, který je na levé straně obrazovky, lze kliknutím vybrat asistenta. Vybraný asistent je v seznamu zvýrazněn. 
Pod seznamem asistentů jsou menu s výběrem módu. Prvním módem je výběr mezi módem úpravy dní a úpravy hodin. Při módu výběru hodin lze kliknutím levým tlačítkem myši přidat vybraného asistenta do dané směny a pravým odebrat. Pokud je aktivován mód úpravy hodin, lze klepnutím na jednu ze zapsaných dostupností,  ji vybrat pro úpravu hodin dostupnosti. Hodiny vybrané dostupnosti lze měnit pomocí polí s hodnotami, nacházejícími se pod posuvníky sloužícími k výběru módu. 
Menu s možnostmi obsahuje možnosti načíst hodnoty z excelu, uložit změny a vygenerovat šablony. Při načtení hodnot z excelu stačí vybrat vyplněnou šablonu pro odpovídající měsíc. Tlačítko „uložit změny“ uloží provedené změny. A v neposlední řadě, „vygenerovat šablony“ vytvoří šablony rozvrhu pro veškeré asistenty pro daný měsíc. Tyto šablony lze rozeslat k vyplnění. Šablony obsahují  seznam dnů ve formě sloupců, přičemž v každém sloupci jsou hodnoty kdy má dostupnost asistenta pro daný den začínat a kdy končit. Pokud asistent není dostupný pro daný den, stačí jakoukoli z hodnot nahradit „null“;

![pravy_smn](https://github.com/drom02/Orakas/assets/75013338/96ee7d5b-ca6c-4fd2-a98f-381819976dd2)

## Klienti
Obrazovka správy klientů je, stejně jako ostatní, rozdělena do menu umístěného nalevo a pole s hodnotami napravo. Menu obsahuje list s už existujícími klienty a pod ním jsou tlačítka „Uložit“, „Nový klient“ a „“Smazat“. Nový klient vytvoří z hodnot zadaných do pole hodnot nového klienta. Stisknutí tlačítka „Uložit“ se změní hodnoty vybraného klienta na současné hodnoty z polí hodnot. Poslední z tlačítek, „Smazat“, odstraní vybraného klienta.
Co se týče hodnot, jméno a příjmení a komentáře jsou zřejmé bez dalšího vysvětlování. Status značí, zda je daný klient aktivní a při používán při generování šablon.
![klient](https://github.com/drom02/Orakas/assets/75013338/040fe284-78a3-4ccc-84ea-6069a9367abe)

## Asistenti
Obrazovka pro správu asistentů se drží standardního rozložení, kdy menu je po levé straně obrazovky a pravá strana slouží k zadávání hodnot. Pravá strana je dále rozdělena na čtyři samostatné bloky. První z těchto bloků slouží k zadávání hodnot, stejně jako u Lokací a Klientů. Kromě známých položek jako jsou jméno, příjmení a poznámky, má asistent atribut status, který značí, zda je asistent aktivní a je automaticky vyplňován do šablon. Dalším atributem je typ smlouvy označuje, zda asistent pracuje na HPP, DPP či DPČ, zatímco úvazek udává, na jak velkou část úvazku pracuje. V případě že je vybráno HPP či DPČ, je úvazek nahrazen počtem smluvních hodin na měsíc.
Druhým samostatným blokem je kompatibilita asistenta s klienty. Lze vybrat jeden ze tří typů kompatibility. Každý řádek s kompatibilitou je pojmenován, dle klienta, pro kterého určuje kompatibilitu. 
Třetím blokem je tabulka, označující, kdy normálně daný asistent pracuje. Pokud je pole zelené, pak bude asistent automaticky při tvorbě základního stavu dostupných asistentů zapsán jako dostupný. Přičemž, k opaku dojde, pokud je pole rudé. Mezi těmito stavy lze přepnout jednoduchým kliknutím na jedno z polí. První sloupec z leva označuje denní směny a pravý sloupec noční směny. 
Posledním z bloků slouží pro správu dovolených vybraného asistenta. Každá dovolená je zobrazena v seznamu, kde je každá záznam složen z data začátku a konce příslušné dovolené.  Vytvoření nové dovelené spočívá ve výběru dat začátku a konce, označení zda se dovolená počítá do fondu pracovní doby (například návštěvu u doktora) a pak stačí kliknout na tlačítko „vytvořit dovolenou“. Opakem tohoto je tlačítko „odstraní dovolenou“, které odstraní vybranou dovolenou. 
Veškeré provedené změny je zapotřebí uložit za pomocí tlačítka „uložit“, nebo budou výběru jiného asistenta veškeré změny ztraceny. 

![asistenti](https://github.com/drom02/Orakas/assets/75013338/8e1d3083-ab40-4223-a3bb-cc6d67401e5b)

## Lokace
Obrazovka správy lokací je rozdělena na dvě části, menu na levé straně a pole s hodnotami na pravé. Menu obsahuje list pro výběr už existující lokace. Pod tímto listem jsou tři tlačítka. „Uložit novou lokaci“, „Uložit změny“ a „Smazat“. Uložit novou lokaci uloží hodnoty zadané do polí s hodnotami jako novou lokaci. Stisknutí tlačítka „Uložit změny“ pak změní hodnoty vybraného lokace na hodnoty z polí hodnot. Identifikátor používaný danou lokací se ale nezmění, tedy i historické záznamy budou odrážet tyto změny. Poslední z tlačítek, „Smazat“, odstraní danou lokaci ze seznamu. (Ovšem, tato lokace zůstane domovskou lokací pro klienty, kteří ji tak měli nastavenou a je zapotřebí je manuálně změnit.)
![lokace](https://github.com/drom02/Orakas/assets/75013338/2d6df456-e70f-4ec2-ae8e-f0557067f605)




