# Terrilatei
Raporty z sesji

## Spalony Gulasz w Szemrotach

Jesteśmy lokalną komórką Terriletei, agencji, która ubezpiecza i odbudowuje tereny po wojnie i zajmuje się anomaliami „niższego sortu”. Przyjechałyśmy do Szemrot po anonimowym cynku, że pomnik Sowińskiego chodzi nocą do spalonego baru „Gulasz u Mamy”.

### Gdzie jesteśmy po sesji 4

Sprawa Szemrot jest zamknięta. Pod miastem ludzie pod dowództwem Sowińskiego, m.in. Wiesława, zamurowali coś, co wydziela energię Ixion i przecieka w dół, do źródeł geotermalnych; stąd rośnie temperatura. Posąg Sowińskiego naprawdę chodzi: pilnuje, żeby to zostało zamknięte, i chciał zabić Idę, która rozbierała mur. Wiesława z poczucia winy wydawała darmowe jedzenie, a kiedy Ida zaczęła kopać, wysadziła dom.

Wyszłyśmy z podziemi prosto na ludzi Kseni Radlic, którzy zaspawywali wejście pod termami. Ksenia nas zamknęła, a potem na termy wszedł posąg. Uratowałyśmy dzieci, rannego żołnierza Mareczka i większość cywilów; Irse wjechała autem w posąg, a ten zszedł z powrotem pod ziemię. Ida przeżyje, ale przechodzi przemianę anomalną. Straciłyśmy auto i sprzęt, a za zniszczenie dronów Kseni drużyna musi coś dla niej zrobić.

Co zostaje, jeśli wrócimy do tych postaci:

- Dług u Kseni Radlic, na polecenie szefowej.
- Skażony artefakt, który dzieciak z młodzieży wyniósł z podziemi.
- „Szara mysz”, asystentka Kseni, która dawała nam znaki.
- Leczenie łącza Irse i nowy sprzęt.

[![Rzut izometryczny targowiska w Szemrotach](obrazy/targowisko.png)](podsumowanie.md#mapa-targowiska)

**[Pełne podsumowanie sesji 1–4: ustalenia, ludzie, stan drużyny, otwarte wątki](podsumowanie.md)**

**[Uściślenia o świecie: Sojusz Letejski, Przelotyk, Aurum, Bezpieczna Jutrzenka](swiat.md)**

### Raporty z sesji

- [Raport zbiorczy z sesji 1–4](raporty/raport-zbiorczy-sesje-1-4.md) — cała przygoda po kolei: przebieg, rozwiązanie, wszystkie konflikty, bilans
- [Sesja 1](raporty/sesja-01.md) — 25.09.2026: samosąd pod pomnikiem, przesłuchanie Xaviera, nagrania z kamer
- [Sesja 2](raporty/sesja-02.md) — 2.10.2026: Ksenia Radlic, zgliszcza „Gulaszu”, pomnik, telefon z Centrali, stream Idy
- [Sesja 3](raporty/sesja-03.md) — 16.10.2026: podziemia pod termami, drony, Ida i mur pod „Gulaszem”
- [Sesja 4](raporty/sesja-04.md) — 19.12.2026: Ksenia w termach, posąg Sowińskiego, ucieczka i koniec sprawy

## Materiały MG

Folder [`mg/`](mg/) jest **tylko dla MG** i zawiera spoilery. Graczki, nie zaglądajcie.

## Jak powstają raporty

**Od sesji 4 raporty powstają i są poprawiane bezpośrednio w repo**, w plikach `raporty/sesja-NN.md`. Google Docs nie jest już źródłem raportów. Raport pisze się z transkryptu nagrania i zapisu żetonów, z pomocą wersji pośrednich (dziennik mechaniki, oś czasu), potem przechodzi niezależną recenzję i pytania do MG. Razem z nim aktualizuje się listę raportów, sekcję „Gdzie jesteśmy” i `podsumowanie.md`. Szczegóły kroków: CLAUDE.md, sekcja „Proces tworzenia raportu”.

Raporty z sesji 1–3 powstały jeszcze w Google Docs i przeszły do repo skryptem `narzedzia/synchronizuj_docs.py`. Skrypt, jego testy i plik `narzedzia/stan_synchronizacji.json` zostają jako archiwum tej metody; GitHub Actions uruchamia już tylko testy skryptu, bez kontroli zgodności raportów z Docs.
