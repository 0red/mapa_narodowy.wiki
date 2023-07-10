# Nawigacja w opcji **Różne**
![image](https://user-images.githubusercontent.com/11916804/206758345-e40dcb23-1ca5-4239-ae28-e10975064954.png)
1. Obszar wyboru aktywacji oraz kolejności wyświetlania opcji
2. Klawisz przywracania ustawień początkowych oraz obszar kasowania opcji
3. Potwierdzenie wyboru opcji

Aby skorzystać z opcji wizualizacji pre-przygotowanych danych należy
1. Wywołać opcję **Różne** poprzez oznaczenie wyboru opcji [x] w [Panelu konfiguracji mapy](#panel-konfiguracji-mapy)
2. Wcisnąć napis **Różne** w [Panelu konfiguracji mapy](#panel-konfiguracji-mapy)
3. Dokonać wyboru żądanych opcji poprzez oznaczenie żądanej opcji (1) wraz parametrami (2)  oraz opcjonalną konfiguracją (3) ![image](https://user-images.githubusercontent.com/11916804/206760200-9e3c0946-785a-407b-b808-7b3b0bb41bc3.png) 
4. Ustawić odpowiednią kolejność wyświetlania metodą drag-and-drop przesuwając kolejne wybrane opcje
5. Usunięcie potencjalnych opcji poprzez brak ich zaznaczenia (1) lub przesunięciem opcji na klawisz **Drop**
6. Przywrócenie ustawień standardowych poprzez kliknięcie klawisz **Drop/Default**
7. Zatwierdzenie wyboru poprzez kliknięcie przycisku **Save**

[[Powrót na górę strony]](#)

***
# Opis pre-przygotowanych wizualizacji

## Wizualizacja pętli optycznych 
**ION Loops** - pokazuje zakładany obecnie przebieg pętli optycznych ION. 

| Ustawienie | Opis | Uwaga |
|:----------:|:-------------|:----|
| S | Szkielet | pokazuje przebieg pętli szkieletowych |
| A | Agregacja | pokazuje przebieg pętli agregacyjnych |
| D | Dostęp | pokazuje przebieg pętli dostępowych |
| NS / NR | Węzły Szkieletowe | pokazuje lokalizację węzłów **S**zkieletowych oraz **R**egeneracych|
| NA | Węzły Agregacyjne | pokazuje lokalizację węzłów agregacyjnych |
| ND | Węzły Dostępowe | pokazuje lokalizację węzłów dostępowych |

Dla ustawień wizualizacji możliwe są dodatkowe ustawienia (3):
| Ustawienie | Opis |
|:----------:|:-------------|
| Minimum Zoom for Backbone | Minimalny zoom aby pokazać przebieg sieci szkieletowej |
| Minimum Zoom for Aggregation | Minimalny zoom aby pokazać przebieg sieci agregacyjnej |
| Minimum Zoom for Access Loop | Minimalny zoom aby pokazać przebieg sieci dostępowej |
| Minimum Zoom for OTK/FO details | Miminalny zoom wskazujące szczegółowe pokazywanie przebiegu pętli w postaci odcinków "równoległych" (a nie krzywych). Może być użyte do sprawdzenia potencjalnego wpływu braku danego łącza na zaprojektowane pętle optyczne. |

Po dokonaniu wyboru należy potwierdzić przyciskiem **SET ION**.

[[Powrót na górę strony]](#)  

***

## Obiekty wybudowane ##
**Monuments errected** pokazuje wybudowane obiekty - na podstawie wypełnienia pola **montaz_wiezy_190_wyk**.

| Ustawienie | Opis |
|:----------:|:-------------|
| OSZ | Obiekty SZkieletowe |
| OR | Obiekty Radiowe |

[[Powrót na górę strony]](#)

***

## Obiekty posiadające zasilanie##
**OR with power** pokazuje wybudowane obiekty - na podstawie wypełnienia pola **prad_na_obiekcie_275_wyk**.

[[Powrót na górę strony]](#)

***

## Obiekty High Power Solution ##
Pokazuje planowane (2021) obiekty z **High Power Solution**.

[[Powrót na górę strony]](#)

***

## Obiekty planowane pod kolokację ##
**Colocation sites (temporary approved 2021-12-01)** obiekty zgodne z pismem sygn. IRR6/2.2233.3819.2021.IRR-00828-I z dnia 1 grudnia 2021 roku wyrażającym zgodę na kolokacje.

[[Powrót na górę strony]](#)

***

## Status realizacji kabli Optycznych ##
**OTK status** wizualizuję status kabli optycznych - na podstawie oficjalnych **Raportów Tygodniowych**.

| Ustawienie | Opis |
|:----------:|:-------------|
| O | **O**dbiór częściowy |
| K | **K**abel zamontowany, pomiary, gotowość |
| Z | Roboty **Z**akończone, wykonane próby |
| R | **R**oboty rozpoczęte |
| ? | inny niezdefiniowany status |

[[Powrót na górę strony]](#)

***

## Linie poza zakresem projektu ##
**Lines outside scope** pokazuje znane linie (Id-12), które nie są zawarte w Załączniku 1 - czyli nie są w zakresie Przedmiotu Zamówienia

| Ustawienie | Opis | Uwaga |
|:----------:|:-------------|:----|
| G | add existing GSM-R lines | pokazuje także istniejące na sieci PKP PLK linie GSM-R. |


 
[[Powrót na górę strony]](#)

***

## Odcinki linii z wpływem legacy ##

**Wpływ legacy ** - pokazuje odcinki linii, na których potencjalnie wpływ radiowy mogą mieć istniejące instalacje GSM-R.


[[Powrót na górę strony]](#)

***

## Wskazanie OR o określonym statusie ##

**Show OR**

| Ustawienie | Opis | Uwaga |
|:----------:|:-------------|:----|
| not | neguje wybrane ustawienia | pokazuje więc wszystkie z wyjątkiem wskazanych |
| Main | zastosuj filtry ustawione w [Panelu konfiguracji mapy](#panel-konfiguracji-mapy) | np. CWE czy regiony |
| SABP | Filtruj obiekty, dla których prowadzony jest jedynie SABP | |
| KZ | Filtruj obiekty, które występują jedynie w Kontroli Zmian | |
| Tunel | Filtruje obiekty tunelowe | |
| OC | Filtruje obiekty Centralowe  | pokazuje OC1 i OC2 |
| OSZ | Filtruje Obiekty SZkieletowe | |
| ORR | Filtruje obiekty Radiowe Regeneracyjne | OR wraz z regeneracją sieci szkieletowej|
| AGR | Filtruje obiekty AGR egacyjne | |
| OR | Filtruje obiekty radiowe | | 


[[Powrót na górę strony]](#)

***

## Wskazanie lokalizacji zgłoszonych roszczeń ##

**Zakłócenia vel Roszczenia** - na podstawie HRF

[[Powrót na górę strony]](#)

***

## Sprawdzanie błędnego statusu OR ##

* **OR withOUT ION** pokazuje OR, które nie zostały przypisane przez ION (a występują w raporcie Customer)
* **OR withOUT CWE** pokazuje OR, które nie zostały przypisane do obszarów CWE (a występują w raporcie Customer)


[[Powrót na górę strony]](#)

## Pokazywanie BTSów przypisanych do BSC ##
![image](https://github.com/0red/mapa_narodowy/assets/11916804/9f469f58-b2b5-457e-8c38-51ec4c95b64c)


* OR per BSC - włącza pokazywanie (niebieska ramka)
* NPO - włączone pokazuje plany NPO - wyłączone rzeczywiste wpisy w systemie (czerwona ramka)
* BSC - pokazuje BSC (różowa ramka)
* KOLO - pokazuje kolokację (różowa ramka)
* BEZ - pokazuje OR bez przypisania BSC (różowa ramka)
* nazwy BSC (zielona ramka)

![image](https://github.com/0red/mapa_narodowy/assets/11916804/9ab9f45f-6033-444c-bd3a-a011269912be)
W przypadku zaznaczenia żądania liczenia elementów (count) wyświetlane (w ramach wyświetlanych na ekranie) elementów będą przeliczane.

[[Powrót na górę strony]](#)

