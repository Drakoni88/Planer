# Mój Plan Dnia — PWA 1.0

Pierwsza działająca wersja aplikacji mobilnej instalowanej jako PWA, bez konta i bez serwera danych.

## Uruchomienie

1. Rozpakuj ZIP.
2. W katalogu `moj-plan-dnia` uruchom lokalny serwer, np. `python -m http.server 8000`.
3. Otwórz `http://localhost:8000` w przeglądarce na komputerze.
4. Aby instalować na telefonie, umieść katalog na hostingu HTTPS (np. GitHub Pages lub Netlify), otwórz stronę na telefonie i wybierz **Dodaj do ekranu głównego / Zainstaluj aplikację**. Samo otwarcie pliku HTML z pamięci telefonu nie zapewnia działania PWA ani service workera.

## Funkcje

- Kalendarz dzienny z pełnymi godzinami i edycją czasu z dokładnością do 5 minut.
- Rzeczywiste aktywności mogą się nakładać. Wierzchnia warstwa jest ustalana przez kolejność dodawania; w statystykach każda minuta liczy się tylko raz.
- Własne kategorie (początkowo puste), kolory, edycja i usuwanie; wiele kategorii na aktywność.
- Osobny plan tygodniowy, bez naliczania czasu; statusy: wykonane, pominięte, częściowe, do rozliczenia.
- Statystyki tygodniowe: procent zadań wykonanych i czas rzeczywisty z uwzględnieniem warstw; czytelne podsumowanie kategorii bez godzin w sekcji realizacji.
- Tło offline z gwiazdami oraz opcjonalna galeria zdjęć z NASA Images API (wymaga internetu). Użytkownik wybiera zdjęcie po obejrzeniu; zapytania dotyczą wyłącznie naturalnych obiektów astronomicznych. Zewnętrzna wyszukiwarka może zwrócić przypadkowe inne kadry — należy sprawdzić podgląd przed wybraniem.
- Lokalne przechowywanie w localStorage, eksport i import JSON, obsługa offline po pierwszym uruchomieniu przez HTTPS.

## Ograniczenia pierwszej wersji

- Dane nie synchronizują się między urządzeniami; odinstalowanie/czyszczenie danych przeglądarki może je usunąć. Wykonuj eksport JSON.
- Zdjęcia NASA są pobierane online i nie są objęte lokalnym cache aplikacji; galeria nie jest dostępna offline.
- Nie ma jeszcze powiadomień push, kont użytkowników ani automatycznego wiązania wpisów planu z rzeczywistymi aktywnościami. Status planu oznacza się ręcznie.
- Czynności nie mogą przechodzić przez północ w jednym wpisie; należy podzielić je na dwa dni.
- Przed wykorzystaniem zdjęć z NASA poza prywatnym użytkiem sprawdź prawa i informacje o autorze na stronie danego zdjęcia: https://www.nasa.gov/nasa-brand-center/images-and-media/ . NASA nie popiera tej aplikacji.

## Struktura

`index.html` — interfejs; `style.css` — wygląd; `app.js` — logika; `manifest.webmanifest` — instalacja PWA; `sw.js` — offline; `assets/icon.svg` — ikona.
