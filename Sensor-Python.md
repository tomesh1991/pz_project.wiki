# Sensor Python
***
## Działanie
Do działań sensora zaliczamy:  
1. Cykliczne wysyłanie mierzonej wartości parametru lub parametrów w formacie Json za pomocą protokołu UDP.  
2. Zakończenie działania na polecenie Monitora (polecenie STOP, HALT lub inne przesłane przez REST).  
3. Wstrzymanie działania na określony czas (do rozważenia).  

Używamy pythona w wersji **3.4**!
WAŻNE: potrzebukemy biblioteki requests oraz psutil

Sensor ucruchamiamy poleceniem:
python SystemLoad configuration/config-system-load

## Przydatne linki
https://docs.python.org/2/library/platform.html

https://docs.python.org/2/library/socket.html
