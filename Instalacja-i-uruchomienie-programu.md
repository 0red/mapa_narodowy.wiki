# Instalacja programu

W tym celu należy

## wersja pmo_install.exe
Instalacja programu MapyJR polega na fizycznym pobraniu instalatora aplikacji (wykonywalnego pliku **pmo_install.exe**).
1. Otrzymać plik aplikacji instalatora **pmo_install** lub w przypadku braku pobrać ze strony [https://nokia.sharepoint.com/:f:/r/sites/PL_railways_GSMR/Collaboration/Rollout/Shared%20Documents/Mapy_JR](https://nokia.sharepoint.com/:f:/r/sites/PL_railways_GSMR/Collaboration/Rollout/Shared%20Documents/Mapy_JR) lub poprzez łatwy skrót [http://pmo.jr.pl](http://pmo.jr.pl)
1. Uruchomić i dokonać instalacji

Aplikacja jest gotowa do uruchomienia
* w zależności od wybranej opcji na pulpicie pojawia się skrót do aplikacji
* aplikacja jest dostępna z Menu Start --> PMO Mapy JR
  * PMO MapyJR - uruchamiam aplikację
  * PMO MapyJR Instrukcja - uruchamia instrukcję (wymagany internet)



## wersja pmo.exe
Instalacja programu MapyJR polega na fizycznym pobraniu wykonywalnego pliku **pmo.exe**.
1. Otrzymać plik aplikacji **pmo.exe** lub w przypadku braku pobrać ze strony [PMO](https://nokia-my.sharepoint.com/:f:/p/jacek_rusin/EnLczoSR_ORPsvO_8a2qehYBW4ReB0bJsTuCTiShfJUi_Q?e=QTnlNf)
1. Przegrać w dogodne miejsce --> np. na Pulpit (Desktop)

Aplikacja jest gotowa do uruchomienia


[[Powrót na górę strony]](#)
***

# Uruchomienie programu

Należy uruchomić program 
1. z menu Start poprzez wybór 
![image](https://user-images.githubusercontent.com/11916804/227808975-75cb9eb5-4b52-4b9c-ac62-8f91b107a154.png)
1. z menu Start zacząć pisać pmo - i wybrac PMO - MapyJR
1. lub uruchomić **pmo.exe** z lokalizacji wybranej przez użytkownika w kroku [Instalacja-programu](Instalacja-i-uruchomienie-programu#instalacja-programu). W tym celu należy uruchomić program klikając jego ikonkę .
![image](https://user-images.githubusercontent.com/11916804/206702740-02219d35-fd9d-43e9-9e1c-f0b92b70175c.png)

W przypadku problemów z uruchomieniem, proszę sprawdzić poniższą [sekcję](#mo%C5%BCliwe-problemy-przy-uruchomieniu-programu).

Po uruchomieniu pojawi się monit o wpisanie hasła. 

![image](https://user-images.githubusercontent.com/11916804/206703026-9dfb3e07-33f6-454c-89e8-cbff28c69825.png)

Należy wpisać właściwe aktualne hasło do uruchomienia aplikacji, które zostanie przekazane wraz z dostępem do aplikacji.

Po wpisaniu właściwego hasła nastąpi uruchomienie się aplikacji. Opis interfejsu znajduje się na [stronie](Opis-interfejsu).

**Uwaga! Proces tworzenia wirtualnego środowiska uruchomieniowego wraz z inicjalizacją danych może w zależności od możliwości komputera może zajmować trochę czasu.**

![image](https://user-images.githubusercontent.com/11916804/206703440-ddbd042b-a57a-47eb-a656-e8826501af50.png)

[[Powrót na górę strony]](#)

***

## Uwagi odnośnie pierwszego uruchomienia
Pierwsze uruchomienie może trwać dłużej ze względu na potrzebę utworzenia środowiska aplikacji.

Po pierwszym uruchomieniu o ile użytkownik posiada uprawnienie do korzystania z aplikacji powinna nastąpić [aktualizacja danych](wiki/Instalacja-i-uruchomienie-programu/#aktualizacja-danych) aplikacji, które nie są dystrybuowane wraz z samą instalacją.

## Aktualizacja aplikacji
W przypadku monitu odnośnie upłynięcia czasu działania aplikacji lub potrzeby jej aktualizacji należy pobrać aktualną wersję aplikacji zgodnie z punktem [Instalacja-programu](../wiki/Instalacja-i-uruchomienie-programu#instalacja-programu).

## Aktualizacja danych
W przypadku monitu o dostępnej aktualizacji danych, w celu pracy na najbardziej aktualnych dostępnych danych projektowych, należy:
1. Pobrać najnowsze dane - plik dane.<data>.txt z [https://nokia.sharepoint.com/:f:/r/sites/PL_railways_GSMR/Collaboration/Rollout/Shared%20Documents/Mapy_JR](https://nokia.sharepoint.com/:f:/r/sites/PL_railways_GSMR/Collaboration/Rollout/Shared%20Documents/Mapy_JR)
![image](https://user-images.githubusercontent.com/11916804/227808326-823c739a-48d3-4729-b48a-532f168208e5.png)
1. przeciągnąć pobrany plik z Exploratora Windows na aplikację, co powinno uruchomić proces aktualizacji
1. Po aktualizacji danych nastąpi monit o ponowne uruchomienie programu. (proces może zająć dłuższy okres czasu)
1. Po pomyślnej aktualizacji aplikacja pokaże najnowsze dane

Uwaga:
1. Z racji bezpieczeństwa nie będzie już dostępna automatyczna aktualizacja danych.
1. Z racji bezpieczeństwa pliki danych starsze niż 30 dni nie będą możliwe do użytkowania - należy okresowo pobierać aktualną wersję pliku danych i dokonywać aktualizacji.
1. Do automatycznego powiadamiania o aktualizacji danych potrzebny jest dostęp do sieci Internet w szczególności do strony [https://www.jr.pl/projects/mapa/](https://www.jr.pl/projects/mapa/)
1. Do aktualizacji danych potrzebny jest dostęp do sieci Internet w szczególności do strony [https://nokia.sharepoint.com/:f:/r/sites/PL_railways_GSMR/Collaboration/Rollout/Shared%20Documents/Mapy_JR](https://nokia.sharepoint.com/:f:/r/sites/PL_railways_GSMR/Collaboration/Rollout/Shared%20Documents/Mapy_JR)

[[Powrót na górę strony]](#)

***

# Wymagania techniczne do prawidłowego funkcjonowania aplikacji:
* Windows 10 lub nowszy
* Architektura x86, 8GB RAM, 100MB pamięci na dysku
* Możliwość uruchomienia pliku pmo.exe – wyjątek na antywirusie w razie konieczności
* Dostęp do Internetu w celu aktualizacji i pobierania danych oraz map podkładowych – bez Internetu program może nie pokazywać map podkładowych i posiada jedynie ostatnio pobrane dane projektowe

[[Powrót na górę strony]](#)

***

# Deinstalacja programu

O ile program zainstalowano za pomocą instalatora **pmo_install.exe** program można odinstalować w standardowy sposób dla systemu Windows
* Start -> Add Remove Programs
* PMO Mapy JR - uninstall

[[Powrót na górę strony]](#)

***

# Możliwe problemy przy uruchomieniu programu

## Potrzeba odblokowania pliku exe.

Po ściągnięciu pliku exe przed jego uruchomieniem może nastąpić potrzeba  jego odblokowania.

1. W tym celu używamy prawy guzik myszki na pliku **pmo.exe** i wybieramy **Properties/Właściwości**
2. W zakładce General sprawdzamy czy plik je jest zablokowany i ew. odznaczamy właściwość **Unblock/Odblokuj**

![image](https://user-images.githubusercontent.com/11916804/209554065-0bee26b8-e0da-4c13-be7b-5fa41b860bb6.png)

## Problem z antywirusem (np. eSET)

Czasem program antywirusowy uważa aplikację za zagrożenie

1. Wybrać aplikację antywirusa
2. Sprawdzić czy nie podlega kwarantannie --> jak tak to przywrócić
3. Ustawić wyjątek dla pmo.exe - podając pełną ścieżkę do **pmo.exe** 

![image](https://user-images.githubusercontent.com/11916804/209554388-bedee39c-f95d-4bb3-a583-0a7de2379361.png)


[[Powrót na górę strony]](#)


## Dane potrzebne do zgłoszenia problemu

Aby zgłosić problem  
1. naciśnij [windows] +[pause/break]
1. naciśnij Copy
1. Dane prześlij do autora programu

![image](https://user-images.githubusercontent.com/11916804/210088110-63597b21-fbe9-4aa6-b580-5c011e99ecc7.png)



[[Powrót na górę strony]](#)

