Proponowany model działania aplikacji:

### Tryb nauki
1. Uruchomienie aplikacji
2. (opcjonalnie) Ustawienie z których sensorów będzie się korzystać w trakcie uczenia
3. Naciśnięcie przycisku "Nauka"
4. Uruchomienie serwisów zbierających dane z sensorów i serwisu przeprowadzającego uczenie
5. Ponowne wciśnięcie przycisku "Nauka/Koniec nauki"
6. (opcjonalnie) Wyświetlenie rozpoznanych klastrów i podanie przez użytkownika ich nazw
7. Zapisanie klasyfikatora do testu

### Tryb testowania (po zakończeniu uczenia)
1. Naciśnięcie przycisku "Testowanie"
2. Uruchomienie serwisów zbierających dane z sensorów i serwisu przeprowadzającego testowanie uczenia
3. Ponowne wciśnięcie przycisku "Testowanie/Koniec testowanie"
4. Wyświetlenie wyników testu, tj. dokładności klasyfikacji lub innych współczynników uczenia

Pytania: 
- jak zrealizować komunikację pomiędzy service'ami? Za pomocą Intentów?
- czy odbiór danych z sensorów zrealizować za pomocą ContentObserverów?
- jak połączyć dane z sensorów - problem z synchronizacją
- czy możemy zastosować klasteryzację do wyznaczenia klas?
- w jaki sposób przekazywać na bieżąco dane z sensorów do strumienia -> tworzymy go z pliku
- do kiedy mamy ostateczny deadline, forma oddania?
- wyniki kolokwium