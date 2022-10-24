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

## Przypadek użycia "Dodaj drogę"
### 1. Poprawne dodanie drogi\
1. Użytkownik klika przycisk "Dodaj sieć drogową"\
2. Użytkownik wypełnia formularz dodania sieci drogowej.\
3. Użytkownik klika zapisz.\
Rezultat oczekiwany:\
System zapisuje nową sieć drogową i zostaje wyświetlony komunikat z treścią "Sieć drogowa została zapisana"

### 2. Dodanie drogi - niespełnienie walidacji
1. Użytkownik klika przycisk "Dodaj sieć drogową"\
2. Użytkownik wypełnia formularz dodania sieci drogowej, w której łamie conajmniej jeden warunek walidacji (np. brak conajmniej 2 węzłów)\
3. Użytkownik klika zapisz.\
Rezultat oczekiwany:\
System wyświetla komunikat z treścią "Błędnie wypełniony formularz".

## Przypadek użycia "Wyświetl sieć drogową"
### 1. Wyświetlenie istniejącej sieci drogowej
1. Użytkownik klika przycisk "Sieci drogowe"\
Rezultat oczekiwany:\
Użytkownik widzi mapę z siecią drogową.

### 2. Próba wyświetlenia sieci drogowej, która nie jest dodana.
1. Użytkownik klika przycisk "Sieci drogowe"\
Rezultat oczekiwany:\
System wyświetla komunikat "Brak dostępnych sieci drogowych"
