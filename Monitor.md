#### Główne informacje
***


**Monitor jest głównym systemem działającym w aplikacji który odpowiada za:**

1. Komunikację między elementami aplikacji- baza danych, sensory, aplikacje klienckie,
2. Zarządzanie użytkownikami i aktywnymi sensorami
3. Przetwarzanie informacji z sensorów i zapisywanie ich w bazie danych,
4. Odpowiednie przetwarzanie i analiza danych w celu wysłania ich do aplikacji klienckiej,

Elementami wchodzącymi w skład badania przez sensory, oraz danymi z nich przetwarzanymi, będą obciążenie procesora oraz zużycie pamięci na konkretnej maszynie.

Jako podstawowej struktury do komunikacji między GUI oraz Monitorem używa się obiektów JSON ze względu na ich prostotę oraz dobre wsparcie w używanych technologiach.

Wstępny szkic projektu zakłada bardziej złożone obliczenia w celu, agregacja, proste modele, w obrębie Monitora (wyjątkiem tu mogą być operację możliwe do wykonania na poziomie bazy danych, ze względu na zmniejszenie obciążenia jednostki będącej monitorem)



#### Metody
***

**GET**

Zbiór metod umożliwiających jedynie pobranie danych do odczytu, tj. już skondensowane dane oraz dane proste dla pojedynczej jednostki monitorowanego systemu.

Sprawdzenie po ID obciążenia konkretnej maszyny.
Wylistowanie wszystkich maszyn 
**GET**
* Hosts - wszystkie hosty
* Hosts/id - szczegóły hosta
* Ram - 100 ostatnich pomiarów RAM
* Ram/id pomiar Ram dla hosta o id
* CPU- 100 ostatnich pomiarów CPU
* CPU/id pomiar CPU dla hosta o id
* Resources 100 ostatnich pomiarów
* Resources/id 100 ostatnich pomiarów dla hosta
* Measurements lista pimiarów szczegółowych (opis) bez wartości
* Measurements/id pomiar złożony dla wszystkich hostów
* Measurements/id/id pomiar złożony dla hosta


**POST**
Zbiór metod umożliwiających wprowadzanie własnych danych : 
ze względu na poziom autoryzacji : 
SuperUser - możliwy zrzut zarchiwizowanych danych, skasowanie wcześniej zapisanych danych.
User - możliwość wprowadzania ręcznie filtra wyszukiwania
Unknown - dostęp jedynie do bazowej funkcjonalności (GET)

* ...
* ...