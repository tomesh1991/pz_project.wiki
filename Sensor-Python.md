# Sensor Python
***
## Działanie
Do działań sensora zaliczamy:  
1. Cykliczne wysyłanie mierzonej wartości parametru lub parametrów w formacie Json za pomocą protokołu UDP.  
2. Zakończenie działania na polecenie Monitora (polecenie STOP, HALT lub inne przesłane przez REST).  
3. Wstrzymanie działania na określony czas (do rozważenia).  

## Technologie
Sensor będzie wymagał użycia szeregu bibliotek python'a:  
**UDP**:     biblioteka standardowa  
**Json**:    biblioteka standardowa  
**REST**:    biblioteka standardowa  
**Sensory**: PySensors 0.0.3 (lub alternatywnie standardowych takich jak: platform, socket, etc.)

Używamy pythona w wersji **2.7.9**!

## Przydatne linki
https://docs.python.org/2/library/platform.html

https://docs.python.org/2/library/socket.html
