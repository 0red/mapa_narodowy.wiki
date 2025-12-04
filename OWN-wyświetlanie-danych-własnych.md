# Opis możliwość wyświetlania własnych danych

Po pomyślnym utworzeniu danych mogą one być wizualizowane w zależności od wybranego odcinka czasu za pomocą
[Suwaka czasu](../../wiki/Wykorzystanie-Suwaka-z-dat%C4%85)

[[Powrót na górę strony]](#)

# Możliwe parametry

## Pola daty
Obsługiwane są następujące formaty dat:
1. YYYY-MM-dd
1. YYYY.MM.dd
1. YYYY/MM/dd
1. dd.mm.YYYY
1. dd-mm-YYYY
1. dd/mm/YYYY
1. mm/dd/YYYY (wymaga zaznaczenia pola US date)




## Rysowanie punktu
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| csc |  | określa punkt do wyświetlenia możliwy do jednoznacznego określenia np. 5 cyfrowy numer [CSC](#czym-jest-csc) |
| d29 | 1-999 | Numer Linii kolejowej zgodnie z instrukcją D29 ([Id-12](https://www.plk-sa.pl/files/public/user_upload/pdf/Akty_prawne_i_przepisy/Instrukcje/Wydruk/Id/Id-12__D29__Wykaz_linii_11.07.2022.pdf)) |
| linia | | odpowiednik **d29**  wykorzystywane jak nie występuje **d29** lub jest puste  |
| lk | | odpowiednik **d29**  wykorzystywane jak nie występuje **d29**, **linia** lub są one puste  |
| lat | 52.2297700 lub [52°13′47.0″N](https://dateandtime.info/pl/citycoordinates.php?id=756135) | Szerokość geograficzna ([Latitude](https://en.wikipedia.org/wiki/Latitude)) Przedział: -90 - +90 (90S - 90N)  |
| lon | 21.0117800 lub [21°00′42.0″E](https://dateandtime.info/pl/citycoordinates.php?id=756135)| Długość geograficzna ([Longitude](https://en.wikipedia.org/wiki/Longitude)) Przedział: -180 - +180 (90W - 90E) |

Wymagane wspólne wystąpienie **csc** lub **lat+lon** lub **d29+km** lub **linia+km**  lub **lk+km** 

[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)


## Rysowanie szlaku kolejowego
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| d29 | 1-999 | Numer Linii kolejowej zgodnie z instrukcją D29 ([Id-12](https://www.plk-sa.pl/files/public/user_upload/pdf/Akty_prawne_i_przepisy/Instrukcje/Wydruk/Id/Id-12__D29__Wykaz_linii_11.07.2022.pdf)) |
| km_od | -1.303 | Początek pikietażu dla odcinka do wyświetlenia |
| km_do | 5.432 | Koniec pikietażu dla odcinka do wyświetlenia |
| km1 | -1.303 | Odpowiednik **km_od**, użyty o ile km_od nie występuje lub ma wartość pustą |
| km2 | 5.432 | Odpowiednik **km_do**, użyty o ile km_do nie występuje lub ma wartość pustą |
| linia |  | Odpowiednik **d29**, użyty o ile **d29** nie występuje lub ma wartość pustą |
| lk |  | Odpowiednik **d29**, użyty o ile **d29** oraz **linia** nie występuje lub mają wartość pustą |


Wymagane wspólne wystąpienie **linia+km_od(km1)+km_do(km2)**  lub **d29+km_od(km1)+km_do(km2)**

[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)

## Rysowanie linii prostej1
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| csc1 | Patrz opis csc [[Rysowania Punktu](#rysowanie-punktu)] | [CSC](#czym-jest-csc) punktu początkowego |
| csc2 | Patrz opis csc [[Rysowania Punktu](#rysowanie-punktu)] | [CSC](#czym-jest-csc) punktu końcowego |
| lat1 | Patrz opis lat [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (szerokość geograficzna) punktu początkowego. lat1,lon1 występują wspólnie. |
| lon1 | Patrz opis lon [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (długość geograficzna) punktu początkowego. lat1,lon1 występują wspólnie. |
| lat2 | Patrz opis lat [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (szerokość geograficzna) punktu początkowego. lat2,lon1 występują wspólnie. |
| lon2 | Patrz opis lon [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (długość geograficzna) punktu początkowego. lat2,lon2 występują wspólnie. |

Wymagane wspólne wystąpienie **csc1+csc2**  lub **lat1+lon1+lat2+lon2** lub **csc1+lat2+lon2** lub **lat1+lon1+csc2**


[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)


## Rysowanie linii prostej2 lub krzywej

Do narysowania linii prostej lub krzywej można uzyć tez formatu z przecinkie i pól path oraz curve

| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| path | lista punktów oddzielonych przecinkiem | **path** rysuje odcinki prostych<br>dla określenia lokalizacji punktów można używać następujących wartośći:<br><ul><li>[CSC](#czym-jest-csc) punktu początkowego </li><li>lat lon</li><li>nazwa petli ion np. AGR_01</li></ul> |
| curve| lista punktów oddzielonych przecinkiem | **curve** rysuje krzywą<br>dla określenia lokalizacji punktów można używać następujących wartośći:<br><ul><li>[CSC](#czym-jest-csc) punktu początkowego </li><li>lat lon</li><li>nazwa petli ion np. AGR_01</li></ul> |
| reverse | 0/1| odwraca kolejność węzłów wyświetlania krzywaj |
| opacity<br>fill<br>color<br>[dasharray](https://developer.mozilla.org/en-US/docs/Web/CSS/stroke-dasharray) | | możliwe inne parametry zgodnie z zasadą [ich działania](#ustawienia-sposobu-rysowania) |
| path_text | dodaje tekst do linii opisane w path | Istnieje możliwość customizowania krzywej zgodnie, która bazuje na lista parametrów poniżej |
| curve_text | dodaje tekst do krzywej opisane w curve | Istnieje możliwość customizowania krzywej zgodnie, która bazuje na lista parametrów poniżej |

**curve_text** oraz **path_text** może mieć następujący format rozszerzony: [text] **||** [opcje]

dostępne opcje wyświetlania tekstu nad linią [https://github.com/makinacorpus/Leaflet.TextPath/] 

| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| repeat |  | czy tekst ma być powtarzany |
| center |  | czy tekst ma być centrowany |
| below  |  | czy tekst ma być wyślwietlany pod linią |
| flip   |  | czy tekst ma być odwrócony - przydatne jak linia biegnie odwrócona |
| offset | 15 (liczba) | określa punkt przesunięcia rozpoczęcia textu |
| orientation | 15 (liczba) | kąt obrócenia tesktu |
| orientation | right | places text at right angles to the line. |
| <dowolny atrybut> | <wartość> | ustawia dowolny atrybut np: |
| fill | <kolor> | ustawia kolor |
| size | <10> | ustawia wielkość |
| opacity | <10> | ustawia przeźroczystość  |
| dy | <10> | ustawia przesnięcie (nad -/ pod +)  |




przykład zastosowania:

| Parametr | Wartość | Opis|
|:----------:|:--------------|:----|
| curve |  10779,10753,10002,10009 | rysuje krzywą między punktami
| curve |  AGR_01 | rysuje krzywą zgodnie z przebiegiem AGR_01
| curve | 52.13306655935828 21.21135506306446,52.05249047600099 20.99613327451125,52.15097600306916 20.820385976681486,52.255339294085786 21.01020678859524 | rysuje krzywą między punktami
| curve | AGR_01,52.13306655935828 21.21135506306446,52.05249047600099 20.99613327451125,52.15097600306916 20.820385976681486,52.255339294085786 21.01020678859524,10009 | rysuje krzywą między punktami AGR_01 potem 3 wskazanymi i kończy na OR10009
| curve_text| AGR_01||center|flip|size:15px| pokaże "AGR_01" wyntrowany, odwrócony o wielkości 15 pikseli

można dokonywać miks

[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)





## Ustawienia kolorów
| Parametr | Wartość | Opis | LP |
|:----------:|:-------------:|:----|:---:|
| color | ![red](https://placehold.co/15x15/ff0000/ff0000.png) `red` `#ff0000` | Określa kolor obramowania lub tekstu. Można określić kolejność wyświetlania - w przypadku pojawienia się pola o wyższym priorytecie ten będzie wyświetlany | LP |
| fill | | Określa kolor wypełnienia punktu | P |

L - dotyczy Linii, P - dotyczy Punktu, T - dotyczy dymku (Tooltip)


Kolejność przypisywania wartości dla pola **`fill`** (brak przypisania wartości, wartość 0 lub null powoduje próbę przypisania wartości kolejnego pola z listy):
* fill
* fillcolor
* fill_color
* [brak przypisania koloru wypełnienia]

Kolejność przypisania dla pola **`color`** (brak przypisania wartości, wartość 0 lub null powoduje próbę przypisania wartości kolejnego pola z listy):
* tempcolor
* temp_color
* color2
* color1
* color
* color_etap[_etap]  FF0000
  - etap 0 ![#ff4d4d](https://placehold.co/15x15/ff4d4d/ff4d4d.png) `#ff4d4d`
  - etap 1 ![green](https://placehold.co/15x15/008000/008000.png) `green` `#008000`
  - etap 2 ![#ff9900](https://placehold.co/15x15/ff9900/ff9900.png) `#ff9900`
  - etap 3 ![#00bfff](https://placehold.co/15x15/00bfff/00bfff.png) `#00bfff`
  - etap 4 ![#ff3399](https://placehold.co/15x15/ff3399/ff3399.png) `#ff3399`
  - etap 5 ![#e9967a](https://placehold.co/15x15/00bfff/e9967a.png) `#e9967a`
  - etap 6 ![black](https://placehold.co/15x15/000000/000000.png) `black` `#000000`
  - etap 7 ![#00bfff](https://placehold.co/15x15/669900/669900.png) `#669900`
* ![red](https://placehold.co/15x15/ff0000/ff0000.png) `red` `#ff0000`


Wartości koloru powinny być zgodne z możliwościami wyświetlania standardy HTML. Pomocne mogą być następujące strony:
* [https://www.w3schools.com/colors/colors_picker.asp](https://www.w3schools.com/colors/colors_picker.asp)
* [https://www.w3.org/wiki/CSS/Properties/color/keywords](https://www.w3.org/wiki/CSS/Properties/color/keywords)
* [https://htmlcolorcodes.com/](https://htmlcolorcodes.com/)
* [https://www.rapidtables.com/web/color/html-color-codes.html](https://www.rapidtables.com/web/color/html-color-codes.html)

[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)


## Ustawienia sposobu rysowania
| Parametr | Wartość | Opis [wartość domyślna] | L/P |
|:----------:|:-------------:|:----|:-:|
| weight | 3  | Grubość linii [3] | LP  |
| offset | 2  | Przesunięcie w punktach - przy liniach równoległych, aby można było obok siebie wyświetlać różne dane [2] | L |
| opacity | 0.0-1.0 | Określa poziom preźroczycztości (0 nie widać - 1 całkowicie NIEprzeźroczyste [0.6] | LP |
| etap | 0-5 | Wskazuje etap (obsolete) [0] | LP |
| prefix | _cos cos1| prefiks do wyliczania selektywnego ilości obiektów lub długości linii. w przykładzie **_cos **dołącza się do standardowego prefiksu obiektu (np. z or na or_cos), natomiast **cos1** spowoduje dodanie licznika o nazwie cos1. Prefiksy należy oddzielać spacją. Parametr niezależny od [[_layer_]](#warstwy), który odpowiada za grupowanie wyświetlania grup obiektów.| LP |
|dasharray| | kreskowanie linii zgodnie z opisem na [css-tricks](https://css-tricks.com/almanac/properties/s/stroke-dasharray/) lub [W3C](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/stroke-dasharray)  | L|


[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)

## Warstwy

| Parametr | Wartość | Opis|
|:----------:|:--------------|:----|
| layer |  warstwa1,warstwa2| przypisuje dany obiekt - punkt linię krzywą do warstwy i umożliwia grupowanie wyświetlania/ukrywania grupy obiektów.|

Przykład:

| layer             | d29 | km_od  | km_do   | color   |
| ----------------- | --- | ------ | ------- | ------- |
| warstwa1,warstwa2 | 4   | 5.344  | 245.444 | red     |
| warstwa1          | 3   | 51.344 | 235.444 | #66ff33 |
<img width="425" height="312" alt="image" src="https://github.com/user-attachments/assets/ceda43d7-cb2b-44ad-9e96-502ce3856187" />

Opcje Delete all/Enable all/Disable all/Toggle all odpowiednio kasują/włączają wszystkie/wyłączają wszystkie/zmieniają status wszystkich warstw.
Opcja Clear Search - powoduje skasowanie wyświetlania obiektu wyszukanego opcją search (analogicznie można to zrobić wyszukując pusty obiekt) - aby usunąć wyszukiwanie z listy warstw należy wybrać Delete all lub Clear all

**Uwaga: **

1. W przypadku przypisanie obiektu do wielu warstw należy pamiętać, iż wyłączając warstwę wyłącza się obiekty także z innych warstw. Zaleca się początkowo wyłączenie wszystkich warstw i włączanie tych które chce się zobaczyć.
2. parametr _layer _działa niezależnie od [[_prefix_]](#ustawienia-sposobu-rysowania).

[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)




## Standardowe dymki 

| Parametr | Wartość | Opis [wartość domyślna] | L/P |
|:----------:|:-------------:|:----|:-:|
| opis_full | | tekst (w html) nadpisywany nad standardowym dymkiem (aby przejść do nowej linii naleźy uzyć `\|` (lub `<br/>`) zamiast `\n`).  | | LT | 
| opis | jakiś tekst bez <enter> | Opis (w html) pojawiający się w dymku (aby przejść do nowej linii naleźy uzyć `\|` (lub `<br/>`) zamiast `\n`). | LPT |
| permanent | | czy opis ma się pojawiać na stałe (1, true, t) czy też tylko po najechaniu myszką (0, false, f lub puste) | LPT |
| kamien |   | dodatkowy parametr napisywany w przypadku Kamienia Milowego - pokazywany w dymku| LT  |
| uwagi |   | dodatkowy pokazywany w dymku [3] | LT |

L - dotyczy Linii, P - dotyczy Punktu, T - dotyczy dymku (Tooltip)

Przykładowe dymki dla "Template"
![image](https://user-images.githubusercontent.com/11916804/209343072-ee948f90-aa5a-4aca-80f9-89fe8fbd0298.png)



[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)

## Czym jest CSC
Parametr CSC zwyczajowo jest wewnętrznym 5 cyfrowym numerem obiektu, ale na potrzeby niniejszego dokumentu i aplikacji mogą to być dowolne jednoznacznie określone nazwy używane do identyfikacji obiektu - np. numer zgodny z IE-50, oznaczenie nadane w ramach procesu akwizycyjnego (PnB), nazwa obiektu w systemie zarządzania, etc.

Przykłady możliwego użycia w aplikacji (dane przykładowe, nie związane z danymi rzecywistymi):
* `13032` numer csc
* `c0005364_LOD_C` nr_or_7_1_36_2
* `ORx002-210907-XXX-01` nazwa_obiektu (IE50)
* `DLE1_Rokicinskie_701_A` nazwa_obiektu
* `LE1CHRASTE1` bsc 
* `L002_310_Chraste_CZZ` czs_site_name
* `GSM-R/03/0225/4/18` numer decyzji o pozwoleniu na budowę
* `52001` numer csc
* `FDS005-Z01937-XXX-01` 
* `ND Śnieżynka`



[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)

