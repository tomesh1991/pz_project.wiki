#### Rola
Baza danych jest magazynem informacji na temat użytkowników systemu i monitorowanych maszyn, a także zbiorem danych archiwalnych dotyczących pomiarów.
Przechowywane są również widoki zdefiniowane przez użytkowników systemu oraz log wydarzeń (zmiany na bazie danych, logowania użytkowników itp.).
Po stronie bazy danych znajduje się również agregacja danych pomiarowych.

#### Technologia
Entity framework dla c#

#### Model UML
[UML model of database](https://www.lucidchart.com/publicSegments/view/554e1ed9-3670-47c9-aff5-7b9b0a00ce79)

### Uruchominie apliakcji lokalnie (instrukcja znalezienia connection string)

Instrukcja testowana dla visual studio ultimate 2013:

Znalezienie connection string dla Web.cofig, czyli co wstawić w
```
<connectionStrings>;
<add name="PzProjContext" connectionString="..." providerName="System.Data.SqlClient"/>
<connectionStrings>;
```
1. Menu View/Server Explorer
2. Menu View/SQL Server Object Explorer
3. Powyższe dwie operacje otwierają okna explorera serwera i SQL
4. (okno SQL explorer) Menu kontekstowe dla istniejącego serwera sql/Properties
5. Properties opisany jako connection string zawiera działające dane. Przykłądowo "Data Source=(localdb)\ProjectsV12;Initial Catalog=master;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=False"
6. Menu View/Other Windows/Package Manager Console
7. W nowo otwarte okno wpisać "update-database -force -verbose" (użycie tej konkretnej konsoli jest spowodowane najprawdopodobniej dziwnościami połączenia power shell i visuala)
8. Odpalić projekt monitora.