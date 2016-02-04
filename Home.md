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


TODO:
1) Uruchomić AWARE'a jako aplikację (import jako aplikacja)


Pytania: 
- jak zrealizować komunikację pomiędzy service'ami? Za pomocą Intentów? aware, contentobserver, broadcast receviery, (wziąć ostatnią linijkę z bazy danych), 

Założyć sobie, że jeśli przychodzi nowa dana z sensoru, kompletujemy dane w ten sposó, że uzupełniamy niewiadome dane ostatnimi danymi z sensorów które nie dostały nowych danych

Funkcja która dodaje dane do strumienia 
nie przeuczać, douczać, 

generujemy plik co 20 minut

czy nie wystarczy stworzyć serializowany obiekt zamiast serviceów, pamiętać o onSaveInstance żeby obiekt nie ginął


- czy odbiór danych z sensorów zrealizować za pomocą ContentObserverów?
- jak połączyć dane z sensorów - problem z synchronizacją
- czy możemy zastosować klasteryzację do wyznaczenia klas? Nie zdążymy, wpisać labele ręcznie (przyjamniej jeśli chodzi o lokalizację)
- w jaki sposób przekazywać na bieżąco dane z sensorów do strumienia -> tworzymy go z pliku
- do kiedy mamy ostateczny deadline, forma oddania? następne spotkanie 9.02 chyba że będziemy mieli wcześniej coś do pokazania, kontakt mailowy
ostateczny 19.02


Jak realizujemy lokalizację? T.j przez sensor AWARE Locations czy przez plugin Google Fused Location?

