# Gra na P

Prosta polskojęzyczna gra słowna działająca w przeglądarce i jako instalowalna aplikacja PWA.

## Zasady
Jedna osoba opisuje hasło, używając wyłącznie słów zaczynających się na literę **P**. Druga osoba próbuje je odgadnąć.

## Funkcje
- wybór kategorii,
- trzy poziomy trudności,
- tryb z czasem lub bez czasu,
- czas rundy od 1 do 10 minut,
- brak powtarzania haseł w jednej sesji,
- pauza i wznowienie odliczania,
- działanie offline po pierwszym uruchomieniu,
- możliwość instalacji jako PWA.

## Uruchomienie lokalne
```bash
python -m http.server 8000
```
Potem otwórz `http://localhost:8000`.

## Publikacja na GitHub Pages
1. Utwórz repozytorium.
2. Wgraj wszystkie pliki z tego projektu.
3. Otwórz **Settings → Pages**.
4. Wybierz **GitHub Actions** jako źródło publikacji.
5. Wypchnij pliki na gałąź `main`.

Workflow opublikuje aplikację automatycznie.

## Ważne po aktualizacji
Po zmianie aplikacji zwiększ numer wersji w `service-worker.js`, np. `gra-na-p-v2`, aby użytkownicy otrzymali nową wersję.
