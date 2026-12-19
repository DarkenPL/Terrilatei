# Zasady pracy w repo Terrilatei (dla Claude'a)

Repo to kopia raportów z sesji kampanii „Spalony Gulasz w Szemrotach”, którą prowadzi Darken (MG). Od sesji 4 raporty powstają bezpośrednio w repo; Google Docs nie jest już ich źródłem. Pełny opis: README.md, sekcja „Jak powstają raporty”.

## Raporty (`raporty/sesja-NN.md`)

- Raporty pisze się i poprawia bezpośrednio w plikach `raporty/sesja-NN.md`. Nie przenoś ich do Google Docs i nie używaj do nich łącznika Google Docs.
- Nowy raport: plik `raporty/sesja-NN.md` z nagłówkiem 1 „Spalony Gulasz w Szemrotach — raport z sesji N”, w formacie dotychczasowych raportów; w tym samym commicie dopisz go do listy raportów w README.md.
- Przed commitem pokaż Darkenowi treść nowego raportu albo większej zmiany, chyba że sam każe wrzucić od razu.
- Raporty z sesji 1–3 przyszły z Google Docs przez `narzedzia/synchronizuj_docs.py`. Skrypt i `narzedzia/stan_synchronizacji.json` zostają jako archiwum; nie uruchamiaj synchronizacji ani `sprawdz`, chyba że Darken o to poprosi.
- Przed commitem zmian w `narzedzia/`: `python3 narzedzia/test_synchronizuj_docs.py` (to samo robi GitHub Actions).

## Proces tworzenia raportu

1. **Źródła:** pakiet z `sesja.py` (transkrypt z podpisanymi mówcami) i zapis żetonów z aplikacji (`ez-tokens-*.txt`). Transkrypt to Whisper: popraw nazwy własne według wcześniejszych raportów i `podsumowanie.md` (np. Darken, Ksenia Radlic, Sowiński, Fafik, Ixion, Noktianie).
2. **Wersje pośrednie przed pisaniem** (agenty, wyniki poza repo, np. w `pomocnicze/` w katalogu roboczym):
   - dziennik mechaniki: każdy konflikt i żeton z aplikacji zestawiony z nagraniem (czas, kto ciągnął, co mówił MG, skutek, pewność), rozbieżności, sytuacje rozstrzygnięte bez żetonów;
   - oś czasu: zdarzenia w fikcji, retcony, położenie postaci i NPC w kolejnych momentach, kto co ma przy sobie.
3. **Raport** pisany na podstawie transkryptu i obu wersji pośrednich, w formacie dotychczasowych raportów.
4. **Recenzja:** niezależny agent sprawdza raport z transkryptem i żetonami (błędy faktów, żetony, pominięcia, rozdzielenie wiedzy postaci i graczy). Dostaje wcześniejsze raporty i `podsumowanie.md` jako kontekst, żeby nie zgłaszał skutków z poprzednich sesji jako błędów.
5. **Pytania do MG:** zbierz w jedną listę sprawy, których nagranie nie rozstrzyga, i zapytaj Darkena. Jego odpowiedzi są rozstrzygające; to, co ustalił po sesji, opisz w raporcie jako jego potwierdzenie.
6. **Przed commitem** pokaż Darkenowi raport z poprawkami po recenzji i odpowiedziach (chyba że każe wrzucić od razu).
7. **Ten sam commit albo zaraz po nim:** wpis na liście raportów w README, sekcja „Gdzie jesteśmy po sesji N” w README i `podsumowanie.md` zaktualizowane do stanu po sesji. Bez treści z `mg/`.

## Commity

- Autor: `Darken <jacek@darken.pl>`, gałąź `main`.
- Nie commituj JSON-ów z Docs ani plików .docx.

## Co edytujesz normalnie w repo

`raporty/`, `README.md` (opis „Gdzie jesteśmy”, lista raportów), `podsumowanie.md`, `obrazy/`, `narzedzia/`, `mg/` (materiały tylko dla MG, ze spoilerami; nie przenoś ich treści do README ani `podsumowanie.md`, które czytają graczki).
