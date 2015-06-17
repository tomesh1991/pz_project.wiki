#Programowanie zespołowe 2015

##Podręcznik instalacji

##Wymagania

Do uruchomienia projektu potrzebujemy:

•	Visual studio 2013 Ultimate lub Community edition z nakładką Python for visual studio,

•	Python w wersji 3.4.3,

•	Opcjonalnie Git for Windows z zaznaczoną opcją Git bash.

Ścieżka do pliku python.exe powinna znajdować się w zmiennej systemowej PATH aby skrypt uruchamiający sensory zadziałał poprawnie. Jeżeli ścieżka nie jest dodana należy ją dodać, lub uruchomić sensory ręcznie używając programu python.exe.

##Uruchomienie

###Monitor

Za pomocą Visual Studio uruchamiamy plik projektu PZ_Solution.sln i uruchamiamy przyciskiem Run.
W otwartym przez Visual Studio oknie przeglądarki mamy dostępne menu projektu.

###Sensor

Otwieramy kosolę basha (Git bash) w katalogu z plikami sensora. Znajduje się tam plik install.bash. W konsoli wpisujemy .install.bash i jako parametr podajemy adres interfejsu RESTowego, np. http://localhost:52123/api/measurements. 
Oba sensory powinny zostać uruchomione i zacząć wysyłać dane do monitora.
