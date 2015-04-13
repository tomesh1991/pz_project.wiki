#### Rola
Baza danych jest magazynem informacji na temat użytkowników systemu i monitorowanych maszyn, a także zbiorem danych archiwalnych dotyczących pomiarów.
Przechowywane są również widoki zdefiniowane przez użytkowników systemu oraz log wydarzeń (zmiany na bazie danych, logowania użytkowników itp.).
Po stronie bazy danych znajduje się również agregacja danych pomiarowych.

#### Technologia
Microsoft SQL Server/MySQL

#### Struktura
Propozycja struktury tabel i kolumn: 
* users - użytkownicy
    + id 
    + login
    + password (hasz SHA-2)
    + mail
    + superuser
    + status
* hosts - maszyny (sensory)
    + id
    + name
    + ip_addr
    + status
* measurements (pomiary)
    + id
    + host_id
    + timestamp
    + load_cpu
    + load_mem
* views (widoki zdefiniowane przez użytkowników)
    + id
    + user_id
    + type
    + view_query
    + status
* syslog (log systemu)
    + id
    + timestamp
    + event

#### Funkcje/procedury
TO DO...