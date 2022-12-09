# Opis możliwość wyświetlania własnych danych


[[Powrót na górę strony]](#)

# Możliwe parametry

## Rysowanie punktu
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| csc |  | określa punkt  |
| lat | 52.2297700 lub [52°13′47.0″N](https://dateandtime.info/pl/citycoordinates.php?id=756135) | Szerokość geograficzna ([Latitude](https://en.wikipedia.org/wiki/Latitude)) Przedział: -90 - +90 (90S - 90N)  |
| lon | 21.0117800 lub [21°00′42.0″E](https://dateandtime.info/pl/citycoordinates.php?id=756135)| Długość geograficzna ([Longitude](https://en.wikipedia.org/wiki/Longitude)) Przedział: -180 - +180 (90W - 90E) |


[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)


## Rysowanie szlaku kolejowego
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| d29 | 1-999 | Numer Linii kolejowej zgodnie z instrukcją D29 ([Id-12](https://www.plk-sa.pl/files/public/user_upload/pdf/Akty_prawne_i_przepisy/Instrukcje/Wydruk/Id/Id-12__D29__Wykaz_linii_11.07.2022.pdf)) |
| km_od | -1.303 | Początek pikietażu dla odcinka do wyświetlenia |
| km_do | 5.432 | Koniec pikietażu dla odcinka do wyświetlenia |


[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)

## Rysowanie linii prostej
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| csc1 | Patrz opis csc [[Rysowania Punktu](#rysowanie-punktu)] | CSC punktu początkowego |
| csc2 | Patrz opis csc [[Rysowania Punktu](#rysowanie-punktu)] | CSC punktu końcowego |
| lat1 | Patrz opis lat [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (szerokość geograficzna) punktu początkowego. lat1,lon1 występują wspólnie. |
| lon1 | Patrz opis lon [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (długość geograficzna) punktu początkowego. lat1,lon1 występują wspólnie. |
| lat2 | Patrz opis lat [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (szerokość geograficzna) punktu początkowego. lat2,lon1 występują wspólnie. |
| lon2 | Patrz opis lon [[Rysowania Punktu](#rysowanie-punktu)] | współrzędne (długość geograficzna) punktu początkowego. lat2,lon2 występują wspólnie. |


[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)


## Ustawienia kolorów
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| color |  |  |

Kolejność wyświetlania
* tempcolor
* k.temp_color
* color2
* color1
* color
* color_etap[_etap]  
  - etap 0 ![#ff4d4d](https://placehold.co/15x15/ff4d4d/ff4d4d.png) `#ff4d4d`
  - etap 1 ![green](https://placehold.co/15x15/008000/008000.png) `green` `#008000`
  - etap 2 ![#ff9900](https://placehold.co/15x15/ff9900/ff9900.png) `#ff9900`
  - etap 3 ![#00bfff](https://placehold.co/15x15/00bfff/00bfff.png) `#00bfff`
  - etap 4 ![#ff3399](https://placehold.co/15x15/ff3399/ff3399.png) `#ff3399`
  - etap 5 ![#e9967a](https://placehold.co/15x15/00bfff/e9967a.png) `#e9967a`
  - etap 6 ![black](https://placehold.co/15x15/000000/000000.png) `black` `#000000`
  - etap 7 ![#00bfff](https://placehold.co/15x15/669900/669900.png) `#669900`




- ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) `#f03c15`
- ![#c5f015](https://placehold.co/15x15/c5f015/c5f015.png) `#c5f015`
- ![#1589F0](https://placehold.co/15x15/1589F0/1589F0.png) `#1589F0`

Wartości koloru powinny być zgodne z możliwościami wyświetlania standardy HTML. Pomocne mogą być następujące strony:
* [https://www.w3schools.com/colors/colors_picker.asp](https://www.w3schools.com/colors/colors_picker.asp)
* [https://www.w3.org/wiki/CSS/Properties/color/keywords](https://www.w3.org/wiki/CSS/Properties/color/keywords)
* [https://htmlcolorcodes.com/](https://htmlcolorcodes.com/)
* [https://www.rapidtables.com/web/color/html-color-codes.html](https://www.rapidtables.com/web/color/html-color-codes.html)

[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)


## Ustawienia sposobu rysowania
| Parametr | Wartość | Opis|
|:----------:|:-------------:|:----|
| opis |  | Opis pojawiający się w dymku (w html - aby przejść do nowej linii naleźy uzyć `<br/>`) |
| weight |  | Grubość linii |
| offset |  | Przesunięcie w punktach - przy liniach równoległych, aby można było obok siebie wyświetlać różne dane |
| opacity | 0.0-1.0 | Określa poziom preźroczycztości (0 nie widać - 1 całkowicie NIEprzeźroczyste |
| etap | 0-5 | Wskazuje etap (obsolete) |



[[Powrót na górę strony]](#) [[Powrót do listy parametrów]](#mo%C5%BCliwe-parametry)
