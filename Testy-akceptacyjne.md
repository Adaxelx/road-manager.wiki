# Iteracja #1

## Przypadek użycia "Edytuj drogę":
### 1. Edycja informacji drogi  
	Wejście w zakładkę "Sieć drogowa" ->  
	Kliknięcie przycisku "Edytuj" przy sieci drogowej ->  
	Zmienienie informacji o drodze ->  
	Kliknięcie przycisku "Zapisz" ->  
	Wejście w informacje o zmienionej drodze ->  
	**TEST:** Czy widoczne informacje są zaktualizowane?  

### 2. Dodanie węzła do drogi  
	Wejście w zakładkę "Sieć drogowa" ->  
	Kliknięcie przycisku "Edytuj" przy sieci drogowej ->  
	Kliknięcie przycisku "Dodaj węzły lub odcinki płatne" ->  
	Kliknięcie przycisku "Dodaj węzeł" ->  
	Zaznaczenie punktu na mapie ->  
	Podanie nazwy węzła ->  
	Kliknięcie przycisku "OK" ->  
	Kliknięcie przycisku "Zapisz" ->  
	Wejście w informacje o zmienionej drodze ->  
	**TEST:** Czy na mapie z drogą widoczny jest nowy węzeł?  

### 3. Dodanie odcinka płatnego do drogi (na później)  
	Wejście w zakładkę "Sieć drogowa" ->  
	Kliknięcie przycisku "Edytuj" przy sieci drogowej ->  
	Kliknięcie przycisku "Dodaj węzły lub odcinki płatne" ->  
	Kliknięcie przycisku "Dodaj odcinek płatny" ->  
	Zaznaczenie 2 węzłów na mapie ->  
	Wybranie taryfikatora z listy ->  
	Kliknięcie przycisku "OK" ->  
	Kliknięcie przycisku "Zapisz" ->  
	Wejście w informacje o zmienionej drodze ->  
	**TEST:** Czy na mapie z drogą widoczny jest nowy odcinek płatny z przypisanym właściwym taryfikatorem?


## Przypadek użycia "Zarejestruj pojazd w systemie":
### 1. Rejestracja prawdziwego pojazdu w systemie  
	Wejście w zakładkę "Pojazdy" ->  
	Kliknięcie przycisku "Zarejestruj pojazd w systemie" ->  
	Podanie informacji prawdziwego pojazdu ->  
	Kliknięcie przycisku "Zarejestruj" ->  
	**TEST:** Czy pojazd pojawił się na liście pojazdów?  
	
### 2. Rejestracja nieprawdziwego pojazdu w systemie  
	Wejście w zakładkę "Pojazdy" ->  
	Kliknięcie przycisku "Zarejestruj pojazd w systemie" ->  
	Podanie informacji pojazdu z nieistniejącą rejestracją ->  
	Kliknięcie przycisku "Zarejestruj" ->  
	**TEST:** Czy system wyświetlił komunikat o nieznalezieniu takiego pojazdu?  
	**TEST:** Czy pojazd nie pojawił się na liście pojazdów?
