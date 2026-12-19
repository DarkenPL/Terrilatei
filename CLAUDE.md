# Zasady pracy w repo Terrilatei (dla Claude'a)

Repo to kopia raportów z sesji kampanii „Spalony Gulasz w Szemrotach”, którą prowadzi Darken (MG). Od sesji 4 raporty powstają bezpośrednio w repo; Google Docs nie jest już ich źródłem. Pełny opis: README.md, sekcja „Jak powstają raporty”.

## Raporty (`raporty/sesja-NN.md`)

- Raporty pisze się i poprawia bezpośrednio w plikach `raporty/sesja-NN.md`. Nie przenoś ich do Google Docs i nie używaj do nich łącznika Google Docs.
- Nowy raport: plik `raporty/sesja-NN.md` z nagłówkiem 1 „Spalony Gulasz w Szemrotach — raport z sesji N”, w formacie dotychczasowych raportów; w tym samym commicie dopisz go do listy raportów w README.md.
- Przed commitem pokaż Darkenowi treść nowego raportu albo większej zmiany, chyba że sam każe wrzucić od razu.
- Raporty z sesji 1–3 przyszły z Google Docs przez `narzedzia/synchronizuj_docs.py`. Skrypt i `narzedzia/stan_synchronizacji.json` zostają jako archiwum; nie uruchamiaj synchronizacji ani `sprawdz`, chyba że Darken o to poprosi.
- Przed commitem zmian w `narzedzia/`: `python3 narzedzia/test_synchronizuj_docs.py` (to samo robi GitHub Actions).

## Commity

- Autor: `Darken <jacek@darken.pl>`, gałąź `main`.
- Nie commituj JSON-ów z Docs ani plików .docx.

## Co edytujesz normalnie w repo

`raporty/`, `README.md` (opis „Gdzie jesteśmy”, lista raportów), `podsumowanie.md`, `obrazy/`, `narzedzia/`, `mg/` (materiały tylko dla MG, ze spoilerami; nie przenoś ich treści do README ani `podsumowanie.md`, które czytają graczki).
