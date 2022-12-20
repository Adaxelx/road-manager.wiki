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
Wejście w zakładkę "Rejestr pojazdów" ->  
Podanie informacji prawdziwego pojazdu ->  
Kliknięcie przycisku "Zarejestruj pojazd" ->  
**TEST:** Czy pojawiła się informacja, że zapis się udał?


## Przypadek użycia "Dodaj drogę"
### 1. Poprawne dodanie drogi
1. Użytkownik klika przycisk "Dodaj sieć drogową"
2. Użytkownik wypełnia formularz dodania sieci drogowej.
3. Użytkownik klika zapisz.\
Rezultat oczekiwany:\
System zapisuje nową sieć drogową i zostaje wyświetlony komunikat z treścią "Sieć drogowa została zapisana"

### 2. Dodanie drogi - niespełnienie walidacji
1. Użytkownik klika przycisk "Dodaj sieć drogową"
2. Użytkownik wypełnia formularz dodania sieci drogowej, w której łamie co najmniej jeden warunek walidacji (np. brak co najmniej 2 węzłów)
3. Użytkownik klika zapisz.\
Rezultat oczekiwany:\
System wyświetla komunikat lub komunikaty dotyczące pól, które nie przeszły walidacji oraz wyświetla komunikat "Błędnie wypełniony formularz".

## Przypadek użycia "Wyświetl sieć drogową"
### 1. Wyświetlenie istniejącej sieci drogowej
1. Użytkownik klika przycisk "Sieć drogowa"
2. Użytkownik klika przycisk "Edytuj" przy jednej z dróg\
Rezultat oczekiwany:\
Użytkownik widzi mapę z wybraną drogą.

# Iteracja #2

## Przypadek użycia "Zobacz listę taryfikatorów":

### Poprawne wyświetlenie listy taryfikatorów (pustej)
1. Administrator bazy danych klika przycisk "Taryfikator"\
Rezultat oczekiwany:\
System wyświetla pustą listę taryfikatorów.

#### Dane testowe:
```json
[]
```

## Przypadek użycia "Stwórz taryfikator":

### Prawidłowe dodanie taryfikatora
1. Invoke "Zobacz listę taryfikatorów"
2. Administrator bazy danych klika "Dodaj"
3. Administrator bazy danych wprowadza dane taryfikatora oraz taryfy należące do taryfikatora.
4. System weryfikuje dane taryfikatora i taryfy.
5. System zapisuje dane taryfikatora.
Rezultat oczekiwany:
System wyświetla na listę taryfikatorów wraz z nowymi danymi taryfikatora.

#### Dane testowe:
```json
{
  "name": "Taryfikator1",
  "vehicleTollDTOS": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

### Nieprawidłowe dodanie taryfikatora - błąd walidacji
1. Invoke "Zobacz listę taryfikatorów"
2. Administrator bazy danych klika "Dodaj"
3. Administrator bazy danych wprowadza niepoprawne dane taryfikatora oraz taryfy należące do taryfikatora.
4. System weryfikuje dane taryfikatora.
5. System wyświetla komunikat o błędzie.
Rezultat oczekiwany:
System wyświetla listę taryfikatorów bez nowego taryfikatora oraz komunikat o błędzie.

#### Dane testowe:
```json
{
  "vehicleToll": [{"pricePerKilometer": 12.3,"vehicleType": "Samochód osobowy"}]
}
```

## Przypadek użycia "Zobacz listę taryfikatorów": (cd. po dodaniu)

### Poprawne wyświetlenie listy taryfikatorów
1. Administrator bazy danych klika przycisk "Taryfikator"\
Rezultat oczekiwany:\
System wyświetla listę taryfikatorów z taryfami

#### Dane testowe:
```json
[{
  "name": "Taryfikator1",
  "vehicleTollDTOS": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}]
```

## Przypadek użycia "Wyświetl listę opłat" i "Zarejestruj przejazd pojazdu":
1. Użytkownik wchodzi w zakładkę "Opłaty"
2. System wyświetla okno listy opłat
3. Czujnik wysyła żądanie zarejestrowania przejazdu pojazdu o rejestracji "WWA4444" przez pierwsze skrzyżowanie odcinka drogi A
4. System zapisuje informacje o przejeździe
5. Czujnik wysyła żądanie zarejestrowania przejazdu pojazdu o rejestracji "WWA4444" przez drugie skrzyżowanie odcinka drogi A
6. System zapisuje informacje o przejeździe
7. System dodaje płatność dla danego przejazdu
8. Użytkownik wchodzi w zakładkę "Opłaty"
9. System wyświetla okno listy opłat  
Rezultat oczekiwany:  
Opłata dla przejazdu przez odcinek drogi A na początku nie była, a na końcu była widoczna na liście opłat

# Iteracja #3

## Przypadek użycia "Edytuj taryfikator":

### Prawidłowa edycja tarfyikatora
1. Invoke "Stwórz taryfikator" (dane testowe 1)
2. Administrator bazy danych klika "Edytuj"
3. Administrator bazy danych wprowadza nowe dane taryfikatora oraz taryfy należące do taryfikatora (dane testowe 2).
4. System weryfikuje dane taryfikatora i taryfy.
5. System zapisuje dane taryfikatora.
Rezultat oczekiwany:
System wyświetla na listę taryfikatorów wraz z nowymi danymi taryfikatora.

#### Dane testowe:

##### 1.

```json
{
  "name": "Taryfikator1",
  "vehicleTollDTOS": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

##### 2.

```json
{
  "name": "Taryfikator2",
  "vehicleTollDTOS": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

### Nieprawidłowa edycja tarfyikatora - brak nazwy
1. Invoke "Stwórz taryfikator" (dane testowe 1)
2. Administrator bazy danych klika "Edytuj"
3. Administrator bazy danych wprowadza nowe dane taryfikatora oraz taryfy należące do taryfikatora, usuwając nazwę tarfyikatora (dane testowe 2).
4. System weryfikuje dane taryfikatora i taryfy.
5. System zapisuje dane taryfikatora.
Rezultat oczekiwany:
System wyświetla komunikat o błędzie.

#### Dane testowe:

##### 1.

```json
{
  "name": "Taryfikator2",
  "vehicleTollDTOS": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

##### 2.

```json
{
  "name": "",
  "vehicleTollDTOS": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

## Przypadek użycia - Dokonaj opłaty

### Poprawna płatność
1. Invoke "Wyświetl listę opłat" (dane testowe 1.)
2. Użytkownik klika opłatę, którą chce opłacić (np. id = 1)
3. System wyświetla widok Szczegółów Zaległej Opłaty
4. Użytkownik klika przycisk opłać.
5. System przekierowuje do systemu płatności PayU.
6. Użytkownik dokonuje płatności.
7. System PayU informuje o dokonaniu płatności.
8. System usuwa przejazd listy opłat.

Rezultat oczekiwany:
System wyświetla listę opłat (dane testowe 2.), pomniejszoną o zapłaconą opłatę.

Dane testowe: 

##### 1.
```json
[{
  "id": 1,
  "paid": false,
  "price": 100
},
{
  "id": 2,
  "paid": false,
  "price": 200
}]
```

##### 2.
```json
[{
  "id": 1,
  "paid": false,
  "price": 100
}]
```

### Niepoprawna płatność
1. Invoke "Wyświetl listę opłat" (dane testowe 1.)
2. Użytkownik klika opłatę, którą chce opłacić (np. id = 1)
3. System wyświetla widok Szczegółów Zaległej Opłaty
4. Użytkownik klika przycisk opłać.
5. System przekierowuje do systemu płatności PayU.
6. Użytkownik dokonuje płatności.
7. System PayU informuje o błędnym przeprowadzeniu płatności.

Rezultat oczekiwany:
System wyświetla widok Szczegółów Zaległej Opłaty, tak aby użytkownik mógł ponownie spróbować dokonać płatności.

Dane testowe: 

##### 1.
```json
[{
  "id": 1,
  "paid": false,
  "price": 100
}]
```

## Przypadek użycia - Wykupienie abonamentu:
### Pomyślne wykupienie abonamentu
1. Kliknięcie w zakładkę "Abonamenty".
2. Kliknięcie przycisku "Wykup abonament".
3. Wybranie typu abonamentu "Abonament roczny"
4. Kliknięcie przycisku "Zatwierdź i zapłać".
5. Przejście przez proces płatności.
6. Kliknięcie w Przycisk menu głównego.
7. Kliknięcie w zakładkę "Abonamenty".
Rezultat oczekiwany: W zakładce "Abonamenty" na liście abonamentów pojawił się po 7. kroku jeden abonament zgodny z wybranym typem abonamentu w porównaniu do stanu listy z 1. kroku.

### Niepomyślne wykupienie abonamentu (brak opłacenia)## Pomyślne wykupienie abonamentu
1. Kliknięcie w zakładkę "Abonamenty".
2. Kliknięcie przycisku "Wykup abonament".
3. Wybranie typu abonamentu "Abonament roczny"
4. Kliknięcie przycisku "Zatwierdź i zapłać".
5. Powrót do strony głównej bez przejścia przez proces płatności.
6. Kliknięcie w zakładkę "Abonamenty".
Rezultat oczekiwany: W zakładce "Abonamenty" na liście abonamentów po 6. kroku nie pojawił się żaden abonament w porównaniu do stanu listy z 1. kroku.

### Niepomyślne wykupienie abonamentu (brak wybranego typu abonamentu)
1. Kliknięcie w zakładkę "Abonamenty".
2. Kliknięcie przycisku "Wykup abonament".
3. Kliknięcie przycisku "Zatwierdź i zapłać".
Rezultat oczekiwany: System nie pozwolił przejść do płatności i wyświetlił komunikat z prośbą o uzupełnienie danych.




