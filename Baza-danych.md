#### Rola
Baza danych jest magazynem informacji na temat użytkowników systemu i monitorowanych maszyn, a także zbiorem danych archiwalnych dotyczących pomiarów.
Po stronie bazy danych znajduje się również agregacja danych pomiarowych.

#### Technologia
Microsoft SQL Server

#### Struktura
Struktura tabel i kolumn: 
* users
    + id 
    + login
    + password (hasz MD5 lub SHA)
    + mail
    + superuser
    + status
* hosts
    + id
    + name
    + ip_addr
    + status
* measurements
    + id
    + host_id
    + timestamp
    + load_cpu
    + load_mem