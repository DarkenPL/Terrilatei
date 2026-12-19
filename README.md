# Terrilatei
Raporty z sesji

## Spalony Gulasz w Szemrotach

Jesteśmy lokalną komórką Terriletei, agencji, która ubezpiecza i odbudowuje tereny po wojnie i zajmuje się anomaliami „niższego sortu”. Przyjechałyśmy do Szemrot po anonimowym cynku, że pomnik Sowińskiego chodzi nocą do spalonego baru „Gulasz u Mamy”.

### Gdzie jesteśmy po sesji 3

Bar podpalono celowo, żeby zasypać zejście do podziemi. Ida, córka właścicielki, żyje i próbuje rozebrać mur pod pomnikiem i „Gulaszem”. Według niej za murem jest dowód, że jej matka zamurowała ludzi. Za każdym razem, gdy Ida próbuje się przebić, przychodzi Sowiński, a ubytki wypełnia twardy „brąz”.

Stoimy przy tym murze pod ziemią, z Idą i przestraszonym dzieciakiem z młodzieży. Irse nie ma sprzętu, a Fafik uciekł w panice przed czymś, czego nikt inny nie usłyszał. Centrala dała nam 3 dni, zostało ok. 2,5.

Najpilniejsze:

- Co z murem: otwierać teraz czy wrócić przygotowanymi?
- Wyprowadzić Idę i dzieciaka na powierzchnię.
- Porozmawiać z Wiesławą o zamurowanych ludziach.
- Rano: kontener medyczny, wyniki próbek, sprzęt do podziemi.

[![Rzut izometryczny targowiska w Szemrotach](obrazy/targowisko.png)](podsumowanie.md#mapa-targowiska)

**[Pełne podsumowanie sesji 1–3: ustalenia, ludzie, stan drużyny, otwarte wątki](podsumowanie.md)**

**[Uściślenia o świecie: Sojusz Letejski, Przelotyk, Aurum, Bezpieczna Jutrzenka](swiat.md)**

### Raporty z sesji

- [Sesja 1](raporty/sesja-01.md) — 25.09.2026: samosąd pod pomnikiem, przesłuchanie Xaviera, nagrania z kamer
- [Sesja 2](raporty/sesja-02.md) — 2.10.2026: Ksenia Radlic, zgliszcza „Gulaszu”, pomnik, telefon z Centrali, stream Idy
- [Sesja 3](raporty/sesja-03.md) — 16.10.2026: podziemia pod termami, drony, Ida i mur pod „Gulaszem”
- [Sesja 4](raporty/sesja-04.md) — 19.12.2026: Ksenia w termach, posąg Sowińskiego, ucieczka i koniec sprawy

## Materiały MG

Folder [`mg/`](mg/) jest **tylko dla MG** i zawiera spoilery. Graczki, nie zaglądajcie.

## Jak powstają raporty

**Od sesji 4 raporty powstają i są poprawiane bezpośrednio w repo**, w plikach `raporty/sesja-NN.md`. Google Docs nie jest już źródłem raportów. Raport pisze się z transkryptu nagrania i zapisu żetonów, a potem commituje razem z wpisem na liście raportów w tym README.

Raporty z sesji 1–3 powstały jeszcze w Google Docs i przeszły do repo skryptem `narzedzia/synchronizuj_docs.py`. Skrypt, jego testy i plik `narzedzia/stan_synchronizacji.json` zostają jako archiwum tej metody; GitHub Actions uruchamia już tylko testy skryptu, bez kontroli zgodności raportów z Docs.
