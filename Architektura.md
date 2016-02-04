1. Sensors
    * uruchamianie sensorów
    * ustawienie częstotliwości próbkowania
    * pozamykanie sensorów po zakończeniu działania 

2. Listening (pośrednik)
    * odbiór danych z sensorów jeśli nadeszła nowa dana (Brodcast Receiver?)
    * oznacz dane (np. zrobić jakieś reguły które nadają label na podstawie czasu)/ ręczna edycja bazy?
    * stworzenie nowej instancji danych uczących (na podstawie poprzednich danych plus nowej dane z danego sensoru)
    * wysyłanie danych do uczenia co N minut (np. 20 minut) - jak to zrobić? np. pośrednik też wysyła Broadcast, a uczenie je odbiera? wysłanie zwykłego obiektu jako intent? (https://stackoverflow.com/questions/6242268/repeat-a-task-with-a-time-delay/6242292#6242292)

3. Uczenie
    * odbierz nowe dane do uczenia 
    * dodaj je do strumienia uczącego
    * naucz się na ich podstawie








