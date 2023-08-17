Po uruchomieniu widoczny jest następujący ekran (wizualizacja przykładowa):

![image](https://user-images.githubusercontent.com/11916804/206705749-7fb07ddc-a146-4a23-b8cd-bfc2ae15032e.png)
1. [Pasek menu](#pasek-menu)
1. [Panel mapy](#panel-mapy)
1. [Panel konfiguracji mapy](#panel-konfiguracji-mapy)
1. [Panel danych](#panel-danych)

# Pasek menu
Służy do wyboru niektórych funkcji programu niezależnie od wyświetlanych danych.

Do najważniejszych opcji należą:
* File
  * Exit Application - wyjście z programu (zamknięcie aplikacji)
* Update 
  * Reload - ponownie uruchamia aplikację
  * Perform Update and restart - wymusza próbę [wyszukania aktualizacji danych aplikacji](wiki/Instalacja-i-uruchomienie-programu#aktualizacja-danych) oraz w przypadku pomyślnego uaktualnienia **ponownie uruchamia aplikację**
  * Restart without update - ponownie uruchamia aplikację bez pobranych aktualizacji
  * delete files and exit - kasuje plik aktualizacji i zamyka aplikację
* Navigate
  * Home - ponownie uruchamia aplikację
* Help
  * Show version - pokazuje aktualne wersje komponentów aplikacji

[[Powrót na górę strony]](#) [[Powrót do Pasek menu]](#pasek-menu)


# Panel mapy

Panel mapy składa się z następujących komponentów:

![image](https://user-images.githubusercontent.com/11916804/206714155-073a6afe-e545-4f9d-9368-70105784f9fc.png)

1. [Obszar wizualizacji mapy](#obszar-wizualizacji-mapy) wraz z danymi dodatkowymi
1. Panel zmiany [skali mapy](#skala-mapy) (zoom)
1. Wskaźnik aktualnej [skali mapy](#skala-mapy)
1. Panel wyszukiwania
1. Panel wyboru warstw podkładowych
1. Panel zewnętrznej geolokacji
1. Panel rysowania
1. Panel miarki
1. Panel zrzutu ekranu
1. Informacja o licencji wyświetlanego podkładu mapy 
1. Graficzny wskaźnik [skali](#skala-mapy) na mapie

[[Powrót na górę strony]](#) [[Powrót do Panel mapy]](#panel-mapy)


## Obszar wizualizacji mapy

Stanowi obszar na którym wyświetlane są wybrane przez użytkownika dane na wybranym podkładzie. Do wyświetlania obrazów podkładów wymagane jest dostęp do sieci Internet oraz działanie zewnętrznych serwerów dostawców map.

Nawigacja po obszarze wymaga użycia myszki.

* wciśnięcie lewego przycisku myszy i przesuwanie myszką kiedy kursor wskazuje 
![image](https://user-images.githubusercontent.com/11916804/206720861-25744c4b-e00d-491e-8c23-fc9c21c2194c.png)
powoduje przesuwanie mapy (opcja pan) 
* kliknięcie lewego przycisku na mapie kiedy wskazywany jest następujący 
![image](https://user-images.githubusercontent.com/11916804/206721402-ab13a0ea-ddb5-44c5-a297-bf3cb076fc43.png) kursor - powoduje wywołanie akcji najczęściej związanej z pokazaniem danych dla wybranego obiektu

* przesuwanie kursorem na mapie kiedy wskazywany jest następujący 
![image](https://user-images.githubusercontent.com/11916804/206721402-ab13a0ea-ddb5-44c5-a297-bf3cb076fc43.png) kursor - w przypadku posiadania stosownych danych spowoduje wyświetlenie "dymku" z najważniejszymi informacjami na temat wybranego obiektu

* kliknięcie prawego przycisku na mapie spowoduje wyświetlenie dodatkowego menu z wyborem dostępnych akcji. Najczęściej będą to opcje:
  * Show coordinate - pokazujące [informacje o wybranym puncie](#informacja-o-wybranym-puncie-na-mapie) na mapie
  * Center map here - ustawie punkt środkowy mapy na wybranym punkcie
  * Zoom in/out - powoduje zmianę [skali mapy](#skala-mapy) o wartość +/-1
  * reload/force reload - powoduje wymuszenie restartu aplikacji

![image](https://user-images.githubusercontent.com/11916804/209555080-38277002-fc2a-40ba-b7d4-ec4df5d5343f.png)


* użycie kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (najczęściej o wartość +/-1)


[[Powrót na górę strony]](#) [[Powrót do Panel mapy]](#panel-mapy)


## Informacja o wybranym puncie na mapie
Po wybraniu z [obszaru wizualizacji mapy](#obszar-wizualizacji-mapy) przy pomocy prawego przycisku myszy opcji **Show coordinates**, aplikacja w [panelu danych](#panel-danych) wskaże następuje **przybliżone** dane o wskazanym punkcie:

* dane GPS wybranego punktu na mapie `gps: 52.72963909783717,25.2103700045644` - oznacza dane 52.72963 (N) 25.21037 (E)
* odległości od najbliższych 5 liniach kolejowych wraz ze wskazaniem 
`90 km do linii: 31 km:154.384`  oznacza, iż wybrany punkt znajduje się 90km od linii kolejowej numer 31 i gdyby był na tej linii to jego pikietaż wynosiłby około 154.384.

Funkcjonalność ma na celu wskazania przybliżonej numeracji punktu względem danej linii kolejowej. Jest to szczególnie ważne w przypadku korzystania z map podkładowych PKP, które nie zawsze pokazują pikietaż na właściwej linii kolejowej, w szczególności, gdy mapa wskazuje więcej jak jedną linię kolejową.

[[Powrót na górę strony]](#) [[Powrót do Panel mapy]](#panel-mapy)


## Skala mapy
Skalę mapy można zmieniać w następujący sposób
* Użycie [Paska menu](#pasek-menu) oraz wybranie opcji Navigate Zoom In/Zoom Out - powoduje zmianę skali o -/+ 1
* Użycie prawego przycisku myszy w [Obszarze wizualizacji mapy](#obszar-wizualizacji-mapy) oraz wybranie opcji Navigate Zoom In/Zoom Out - powoduje zmianę skali o -/+ 1
* użycie kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (zmiana o wartość +/-1)
* wciśnięcie klawisza **SHIFT** podczas użycia kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (zmiana o wartość +/-0.5)
* wciśnięcie klawisza **CTRL** podczas użycia kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (zmiana o wartość +/-0.1)
**Uwaga!!!! Nie używać klawisz ALT podczas używania kółka myszki.**

Aktualne wskazanie wybranej skali mapy znajduje się w panelu 3 wskazanym na rysunku [Panelu mapy](#panel-mapy)

[[Powrót na górę strony]](#) [[Powrót do Panel mapy]](#panel-mapy)


# Panel konfiguracji mapy

Służy do wyboru podstawowych wyświetlanych opcji w [Obszarze wizualizacji mapy](#obszar-wizualizacji-mapy).

Możliwe do wyboru są następujące opcje:

 **Clear ALL** służy do szybkiego wyłączania wszystkich wyświetlanych opcji.

| Ustawienie| Opis | Uwaga |
|:----------:|:-------------|:----|
| GSM-R | wskazuje na obszar planowanego zapewnienia zasięgu na potrzeby usług głosowych | (Załącznik 1 do OPZ) |
| ETCS | wskazuje na obszar planowanego zapewnienia zasięgu na potrzeby ETCSv2 | (Załącznik 9 do OPZ) |
| FO(OTK) | wskazuje na obszar planowanego zapewnienia teoretycznego kabla optycznego | (Załącznik 1) wraz z LK35, LK97 oraz LK104 |
| FO scope: PLK | wskazuje na obszar planowanego zapewnienia kabla optycznego przez PKP PLK| (Załącznik 5 oraz 21)|
| FO scope: spc2| wskazuje na obszar planowanego zapewnienia kabla optycznego przez SPC-2 | na podstawie HRF |
| FO scope: fonon | wskazuje na obszar planowanego zapewnienia kabla optycznego przez FONON | na podstawie HRF |
| OR | wskazuje lokalizacje planowanych OR | |
| OSZ | wskazuje lokalizacje OSZ | |
| FDS | wskazuje lokalizacje planowanych FDS | |
| SILK:Linie | wizualizuje przebieg linii kolejowych | na podstawie danych z systemu SILK |
| SILK:Posterunki | wizualizuje lokalizacje posterunków kolejowych | na podstawie danych z systemu SILK |
| [OWN](own-wyświetlanie-danych-własnych) | Wyświetlanie samodzielnie przygotowanych danych | |
| [Różne](wizualizacja-danych-pre-przygotowanych) | Wizualizacja innych pre-przygotowanych danych | |

[Suwak czasu](../../wiki/Wykorzystanie-Suwaka-z-dat%C4%85) służy do wizualizacji danych w przypadku gdy w danych występuje kolumna z datą (YYYY-MM-DD)

Aby wybrać konkretne pole należy najpierw wybrać zakres danych (z możliwych tabel po prawej stronie - OR, FDS, HRF, OWN [dostępna po wybraniu OWN oraz wpisaniu danych [Set]), a następnie wybraniu odpowiedniego pola i nawigowaniu [Suwakiem czasu](../../wiki/Wykorzystanie-Suwaka-z-dat%C4%85) 

[[Powrót na górę strony]](#) [[Powrót do Panel konfiguracji mapy]](#panel-konfiguracji-mapy)

# Panel danych

W tym miejscu pokazywane są dane o wybranym w [Obszarze wizualizacji mapy](#obszar-wizualizacji-mapy) obiekcie.

[[Powrót na górę strony]](#) [[Powrót do Panel danych]](#panel-danych)
