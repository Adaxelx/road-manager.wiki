# Iteracja #1

## Przypadek użycia "Dodaj drogę"
### 1. Poprawne dodanie drogi
1. Użytkownik klika przycisk "Sieć drogowa"
2. Użytkownik klika przycisk "Dodaj sieć drogową"
3. Użytkownik wypełnia formularz dodania sieci drogowej (dane testowe 1).
4. Użytkownik klika zapisz.\
   Rezultat oczekiwany:\
   System zapisuje nową sieć drogową i zostaje wyświetlony komunikat z treścią "Sieć drogowa została zapisana"

#### Dane testowe 1:
```json
{
  "code": "21-123",
  "name": "A2",
  "segments": [{
     "start": {"latitude": 51.234, "longitude": 19.0132, "name": ""},
     "end": {"latitude": 52.234, "longitude": 19.4132, "name": ""}
   }
  ],
  "type":"HIGHWAY"
}
```

### 2. Dodanie drogi - niespełnienie walidacji
1. Użytkownik klika przycisk "Sieć drogowa"
2. Użytkownik klika przycisk "Dodaj sieć drogową"
3. Użytkownik wypełnia formularz dodania sieci drogowej (dane testowe 2).
4. Użytkownik klika zapisz.\
   Rezultat oczekiwany:\
   System wyświetla komunikat lub komunikaty dotyczące pól, które nie przeszły walidacji oraz wyświetla komunikat "Błędnie wypełniony formularz".

#### Dane testowe 2:
```json
{
  "code": "21-123",
  "name": "A2",
  "segments": [{
     "start": {"latitude": 51.234, "longitude": 19.0132, "name": ""},
    }
  ],
  "type":"HIGHWAY"
}
```

## Przypadek użycia "Wyświetl sieć drogową"
### 1. Wyświetlenie istniejącej sieci drogowej
1. Użytkownik klika przycisk "Sieć drogowa"
2. Użytkownik klika przycisk edycji drogi którą chce zobaczyć.\
   Rezultat oczekiwany:\
   Użytkownik widzi mapę z wybraną drogą.

## Przypadek użycia "Edytuj drogę":
### 1. Edycja informacji drogi
1. Wejście w zakładkę "Sieć drogowa"
2. Kliknięcie przycisku "Edytuj" przy sieci drogowej (dane testowe 1)
3. Zmienienie kodu, nazwy i typu sieci drogowej
4. Kliknięcie przycisku "Zapisz"
5. Powrót do menu głównego
6. Wejście w zakładkę "Sieć drogowa"\
   **Rezultat oczekiwany:** Na liście dróg kod, nazwa oraz typ zmienionej drogi są zaktualizowane. (dane testowe 2)

#### Dane testowe 1:
```json
{
  "code": "21-123",
  "name": "A2",
  "segments": [{
     "start": {"latitude": 51.234, "longitude": 19.0132, "name": ""},
     "end": {"latitude": 52.234, "longitude": 19.4132, "name": ""}
   }
  ],
  "type":"HIGHWAY"
}
```

#### Dane testowe 2:
```json
{
  "code": "21-456",
  "name": "A3",
  "segments": [{
     "start": {"latitude": 51.234, "longitude": 19.0132, "name": ""},
     "end": {"latitude": 52.234, "longitude": 19.4132, "name": ""}
   }
  ],
  "type":"HIGHWAY"
}
```

### 2. Dodanie węzła do drogi
1. Wejście w zakładkę "Sieć drogowa"
2. Kliknięcie przycisku "Edytuj" przy sieci drogowej (dane testowe 3)
3. Kliknięcie przycisku "Dodaj skrzyżowanie"
4. Przeciągnięcie punktu na mapie
5. Kliknięcie przycisku "Zapisz"
6. Powrót do menu głównego
7. Wejście w zakładkę "Sieć drogowa"
8. Kliknięcie przycisku "Edytuj" przy sieci drogowej\
   **Rezultat oczekiwany:** Na mapie sieci drogowej widoczny jest nowy węzeł na ustawionej pozycji. (dane testowe 4)

#### Dane testowe 3:
```json
{
  "code": "21-456",
  "name": "A3",
  "segments": [{
     "start": {"latitude": 51.234, "longitude": 19.0132, "name": ""},
     "end": {"latitude": 52.234, "longitude": 19.4132, "name": ""}
    }
  ],
  "type":"HIGHWAY"
}
```

#### Dane testowe 4:
```json
{
  "code": "21-456",
  "name": "A3",
  "segments": [{
     "start": {"latitude": 51.234, "longitude": 19.0132, "name": ""},
     "end": {"latitude": 52.234, "longitude": 19.4132, "name": ""}
    },
    {
     "start": {"latitude": 52.234, "longitude": 19.4132, "name": ""},
     "end": {"latitude": 54.234, "longitude": 20.4132, "name": ""}
    }
  ],
  "type":"HIGHWAY"
}
```

## Przypadek użycia "Zarejestruj pojazd w systemie":
### 1. Rejestracja prawdziwego pojazdu w systemie
1. Wejście w zakładkę "Rejestr pojazdów"
2. Podanie informacji prawdziwego pojazdu
3. Kliknięcie przycisku "Zarejestruj pojazd"\
   **Rezultat oczekiwany:** System wyświetla komunikat o poprawnej rejestracji pojazdu.

#### Dane testowe:
```json
{
  "secondOwner": "Jan Kowalski",
  "registrationNumber": "CD2189IO",
  "technicalID": 8527721373530106
}
```



# Iteracja #2

## Przypadek użycia "Zobacz listę taryfikatorów":

### Poprawne wyświetlenie listy taryfikatorów (pustej)
1. Administrator bazy danych klika przycisk "Taryfikatory"\
   Rezultat oczekiwany:\
   System wyświetla pustą listę taryfikatorów.

#### Dane testowe:
```json
[]
```

## Przypadek użycia "Stwórz taryfikator":

### Prawidłowe dodanie taryfikatora
1. Wywołaj przypadek użycia "Zobacz listę taryfikatorów"
2. Administrator bazy danych klika "Dodaj taryfikator"
3. Administrator bazy danych wprowadza dane taryfikatora oraz taryfy należące do taryfikatora.
4. Administrator bazy danych klika "Zapisz".
5. System weryfikuje dane taryfikatora i taryfy.
6. System zapisuje dane taryfikatora.
   Rezultat oczekiwany:
   System wyświetla listę taryfikatorów wraz z nowymi danymi taryfikatora.

#### Dane testowe:
```json
{
  "name": "Taryfikator1",
  "vehicleTolls": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[5,6] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

### Nieprawidłowe dodanie taryfikatora - błąd walidacji
1. Wywołaj przypadek użycia "Zobacz listę taryfikatorów"
2. Administrator bazy danych klika "Dodaj taryfikator"
3. Administrator bazy danych wprowadza niepoprawne dane taryfikatora oraz taryfy należące do taryfikatora.
4. Administrator bazy danych klika "Zapisz".
5. System weryfikuje dane taryfikatora.
   Rezultat oczekiwany:
   System wyświetla komunikat o błędzie.

#### Dane testowe:
```json
{
  "vehicleToll": [{"pricePerKilometer": 12.3,"vehicleType": "Samochód osobowy"}]
}
```

## Przypadek użycia "Zobacz listę taryfikatorów": (cd. po dodaniu)

### Poprawne wyświetlenie listy taryfikatorów
1. Administrator bazy danych klika przycisk "Taryfikatory"\
   Rezultat oczekiwany:\
   System wyświetla listę taryfikatorów z taryfami

#### Dane testowe:
```json
[{
  "name": "Taryfikator1",
  "vehicleTolls": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[5,6] // Przykładowe id - mogą się różnić w prawdziwych danych
}]
```

## Przypadki użycia "Wyświetl listę opłat" i "Zarejestruj przejazd pojazdu":
1. Wejście w zakładkę "Sieć drogowa"
2. Kliknięcie przycisku "Dodaj sieć drogową"
3. Podanie nazwy, kodu oraz typu sieci drogowej (patrz Dane testowe)
4. Dodanie dwóch węzłów sieci drogowej na mapie oddalonych od siebie o dowolny dystans większy od 0
5. Kliknięcie przycisku "Zapisz"
6. Wejście w zakładkę "Taryfikatory"
7. Kliknięcie przycisku "Edytuj taryfikator"
8. Podanie danych taryfikatora (patrz Dane testowe)
9. Kliknięcie przycisku "Zapisz"
10. Wejście w zakładkę "Opłaty"
11. Wejście w zakładkę "Rejestr pojazdów"
12. Wypełnienie danych pojazdu
13. Kliknięcie przycisku "Zarejestruj pojazd"
14. Wysłanie przez czujnik żądania zarejestrowania pierwszego przejazdu pojazdu
15. Wysłanie przez czujnik żądania zarejestrowania drugiego przejazdu pojazdu
16. Wejście w zakładkę "Opłaty"\
    **Rezultat oczekiwany:** Opłata dla przejazdu przez dany odcinek drogi w kroku 10. nie była, a finalnie była widoczna na liście opłat

#### Dane testowe:
Utworzenie sieci drogowej:
```json
{
  "code": "A1",
  "name": "Autostrada gdańska",
  "type": "HIGHWAY",
  "segments": [...]
}
```

Utworzenie taryfikatora:
```json
{
  "name": "Taryfikator autostradowy",
  "vehicleTolls": [
    {
      "pricePerKilometer": 1,
      "vehicleType": "CAR"
    },
    {
      "pricePerKilometer": 2,
      "vehicleType": "TRUCK"
    }
  ],
  "roadSegments": []
}
```

Zarejestrowanie pojazdu:
```json
{
  "secondOwner": "Jan Kowalski",
  "registrationNumber": "CD2189IO",
  "technicalID": 8527721373530106
}
```

Żądanie HTTP z czujnika o zarejestrowanie pierwszego przejazdu pojazdu:
```
POST http://localhost:8080/registerPassage
Body:
{
    "date": "2018-01-02",
    "latitude": 10,
    "longitude": 10,
    "registrationNumber": "CD2189IO"
}
```

Żądanie HTTP z czujnika o zarejestrowanie drugiego przejazdu pojazdu:
```
POST http://localhost:8080/registerPassage
Body:
{
    "date": "2018-01-02",
    "latitude": 50,
    "longitude": 40,
    "registrationNumber": "CD2189IO"
}
```



# Iteracja #3

## Przypadek użycia "Edytuj taryfikator":

### Prawidłowa edycja tarfyikatora
1. Wywołaj przypadek użycia "Stwórz taryfikator" (dane testowe 1)
2. Administrator bazy danych klika "Edytuj"
3. Administrator bazy danych wprowadza nowe dane taryfikatora oraz taryfy należące do taryfikatora (dane testowe 2).
4. Administrator bazy danych klika "Zapisz".
5. System weryfikuje dane taryfikatora i taryfy.
6. System zapisuje dane taryfikatora.
   Rezultat oczekiwany:
   System wyświetla na listę taryfikatorów wraz z nowymi danymi taryfikatora.

#### Dane testowe:

##### 1.

```json
{
  "name": "Taryfikator1",
  "vehicleTolls": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

##### 2.

```json
{
  "name": "Taryfikator2",
  "vehicleTolls": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

### Nieprawidłowa edycja tarfyikatora - brak nazwy
1. Wywołaj przypadek użycia "Stwórz taryfikator" (dane testowe 1)
2. Administrator bazy danych klika "Edytuj taryfikator"
3. Administrator bazy danych wprowadza nowe dane taryfikatora oraz taryfy należące do taryfikatora, usuwając nazwę tarfyikatora (dane testowe 2).
4. Administrator bazy danych klika "Zapisz".
5. System weryfikuje dane taryfikatora i taryfy.
   Rezultat oczekiwany:
   System wyświetla komunikat o błędzie.

#### Dane testowe:

##### 1.

```json
{
  "name": "Taryfikator2",
  "vehicleTolls": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

##### 2.

```json
{
  "name": "",
  "vehicleTolls": [{"pricePerKilometer": 12.3,"vehicleType": "TRUCK"},{"pricePerKilometer": 3.3,"vehicleType": "CAR"}],
  "roadSegments":[1,2,3] // Przykładowe id - mogą się różnić w prawdziwych danych
}
```

## Przypadek użycia - Dokonaj opłaty

### Poprawna płatność
1. Wywołaj przypadek użycia "Wyświetl listę opłat" (dane testowe 1.)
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
1. Wejście w zakładkę "Abonamenty".
2. Kliknięcie przycisku "Wykup abonament".
3. Wybranie typu abonamentu "Bilet roczny dla samochodów osobowych"
4. Kliknięcie przycisku "Zatwierdź i zapłać".
5. Przejście przez proces płatności.
6. Powrót do menu głównego.
7. Wejście w zakładkę "Abonamenty".\
   **Rezultat oczekiwany:** W zakładce "Abonamenty" na liście abonamentów pojawił się po 7. kroku jeden abonament zgodny z wybranym typem abonamentu w porównaniu do stanu listy z 1. kroku.

### Niepomyślne wykupienie abonamentu (brak opłacenia)## Pomyślne wykupienie abonamentu
1. Wejście w zakładkę "Abonamenty".
2. Kliknięcie przycisku "Wykup abonament".
3. Wybranie typu abonamentu "Bilet roczny dla samochodów osobowych"
4. Kliknięcie przycisku "Zatwierdź i zapłać".
5. Powrót do menu głównego bez przejścia przez proces płatności.
6. Wejście w zakładkę "Abonamenty".\
   **Rezultat oczekiwany:** W zakładce "Abonamenty" na liście abonamentów po 6. kroku nie pojawił się żaden abonament w porównaniu do stanu listy z 1. kroku.

### Niepomyślne wykupienie abonamentu (brak wybranego typu abonamentu)
1. Wejście w zakładkę "Abonamenty".
2. Kliknięcie przycisku "Wykup abonament".
3. Kliknięcie przycisku "Zatwierdź i zapłać".\
   **Rezultat oczekiwany:** System nie pozwolił przejść do płatności i wyświetlił komunikat z informacją o nieudanej próbnie opłacenia abonamentu.

