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

* użycie kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (najczęściej o wartość +/-1)

## Informacja o wybranym puncie na mapie
Po wybraniu z [obszaru wizualizacji mapy](#obszar-wizualizacji-mapy) stosownej opcji przy pomocy prawego przycisku myszy aplikacja w [panelu danych](#panel-danych) wskaże następuje **przybliżone** dane o wskazanym punkcie:

* dane GPS wybranego punktu na mapie `gps: 52.72963909783717,25.2103700045644` - oznacza dane 52.72963 (N) 25.21037 (E)
* odległości od najbliższych 5 liniach kolejowych wraz ze wskazaniem 
`90 km do linii: 31 km:154.384`  oznacza, iż wybrany punkt znajduje się 90km od linii kolejowej numer 31 i gdyby był na tej linii to jego pikietaż wynosiłby około 154.384.

Funkcjonalność ma na celu wskazania przybliżonej numeracji punktu względem danej linii kolejowej. Jest to szczególnie ważne w przypadku korzystania z map podkładowych PKP, które nie zawsze pokazują pikietaż na właściwej linii kolejowej, w szczególności, gdy mapa wskazuje więcej jak jedną linię kolejową.

## Skala mapy
Skalę mapy można zmieniać w następujący sposób
* Użycie [Paska menu](#pasek-menu) oraz wybranie opcji Navigate Zoom In/Zoom Out - powoduje zmianę skali o -/+ 1
* Użycie prawego przycisku myszy w [Obszarze wizualizacji mapy](#obszar-wizualizacji-mapy) oraz wybranie opcji Navigate Zoom In/Zoom Out - powoduje zmianę skali o -/+ 1
* użycie kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (zmiana o wartość +/-1)
* wciśnięcie klawisza <CTRL> podczas użycia kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (zmiana o wartość +/-0.5)
* wciśnięcie klawisza <ALT> podczas użycia kółka (wheel) myszki - powoduje zmianę [skali mapy](#skala-mapy) (zmiana o wartość +/-0.25)

Aktualne wskazanie wybranej skali mapy znajduje się w panelu 3 wskazanym na rysunku [Panelu mapy](#panel-mapy)


# Panel konfiguracji mapy

# Panel danych

