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

* Hosts - wszystkie hosty
Używane : GET
URI: 
{home}/hosts/

Odpowiedź (JSON):
```json
{"name" : "mainmonitor", "href" : "http://10.0.0.1/hosts/"[
  { "hostid" : "1", "hostname": "h1", "href" : "http://10.0.1.100/hosts/h1"},
  { "hostid" : "2", "hostname": "h2", "href" : "http://10.0.1.101/hosts/h2"},
  { "hostid" : "3", "hostname": "h3", "href" : "http://10.0.1.103/hosts/h3"} ]
}  
```

* Hosts/id - szczegóły hosta
Używane : GET
URI: 
{home}/hosts/{id}

Odpowiedź (JSON):
```json
 {"hostid" : "1", "hostname": "{id}", "href" : "http://10.0.1.100/hosts/{id}" [
   { "sensors" : "2" [
      {"sensorname" : "cpu"},
      {"sensorname" : "ram"},
   ]}
]}
```
* Ram zużycie dla konkretnego hosta
Używane : GET
URI: 
{home}/hosts/{id}/ram

Odpowiedź (JSON):
```json
 {"hostid" : "{id}", "hostname": "h{id}", "href" : "http://10.0.1.100/hosts/{id}" [
   { "sensor" : "1" [
      {"sensorname" : "ram"[{
         "rusage1" : "XXXX" 
       }        
     ]}
   ]}
]}
```

* Ram zużycie dla grupy  hostów
Używane : GET
URI: 
{home}/hosts/{id1};{id2};{id3}/ram

Odpowiedź (JSON):

```json
{"hosts" : "3" [
 {"hostid" : "{id1}", "hostname": "h{id1}", "href" : "http://10.0.1.100/hosts/{id1}" [
   { "sensor" : "1" [
      {"sensorname" : "ram"[{
         "rusage1" : "XXXX" 
       }        
     ]}
   ]}
]}
 {"hostid" : "{id2}", "hostname": "h{id2}", "href" : "http://10.0.1.100/hosts/{id2}" [
   { "sensor" : "1" [
      {"sensorname" : "ram"[{
         "rusage1" : "XXXX" 
       }        
     ]}
   ]}
]}
```

* RAM - 100 ostatnich pomiarów dla hosta
Używane : GET
URI: 
{home}/hosts/{id}/ram/range[&n=100]

Odpowiedź (JSON):
```json
 {"hostid" : "{id}", "hostname": "h{id}", "href" : "http://10.0.1.100/hosts/{id}" [
   { "sensor" : "1" [
      {"sensorname" : "ram"[{
         "rusage1" : "XXXX",
         "rusage2" : "XXXX",
         "rusage3" : "XXXX",
         "rusage4" : "XXXX"
       }        
     ]}
   ]}
]}
```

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