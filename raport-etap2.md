# Etap 2 – Projektowanie interakcji i dialogu

**Projekt:** Głosowy doradca doboru sprzętu smart home (po polsku)

**Autorzy:** Karol Zając, Kacper Tomczyk

**Data:** 17.12.2026

Dokument opisuje projekt interakcji i dialogu głosowego doradcy smart home. Oznaczenia F… (wymagania funkcjonalne) i N… (wymagania niefunkcjonalne) odnoszą się do listy wymagań w rozdziale 8.

Rezultaty etapu:

| Rezultat | Gdzie |
|---|---|
| Projekt dialogu (model interakcji, stany, intencje, sloty, obsługa błędów) | rozdziały 1–5 |
| Scenariusze rozmów (przykładowe dialogi) | rozdział 6 |
| Makieta interfejsu (klikalny prototyp) | plik makieta.html (otwierany w przeglądarce), opis w rozdziale 7 |
| Krótka prezentacja | przedstawiona na zajęciach |

---

## 1. Model interakcji użytkownik–system

### 1.1 Charakter interakcji

- **Dialog zadaniowy z inicjatywą mieszaną.** System prowadzi rozmowę, bo zbiera wymagania potrzebne do rekomendacji. Użytkownik może jednak w każdej chwili przejąć inicjatywę: zadać pytanie poboczne („a co to jest Thread?”), zmienić wymaganie albo poprosić o rekomendację od razu.
- **Model ramkowy (frame-based / slot filling).** Stan rozmowy to *ramka wymagań*: zestaw slotów (budżet, metraż, ekosystem…). Rozmowa kończy się, gdy ramka jest wystarczająco wypełniona i użytkownik zaakceptował rekomendację. Kolejność pytań nie jest sztywna: jedna wypowiedź może wypełnić kilka slotów naraz.
- **Multimodalność:** wejście głosowe (STT) uzupełnione przyciskami szybkich odpowiedzi na ekranie, wyjście głosowe (TTS) i równolegle wizualne. Głosem podajemy to, co najważniejsze; listy, ceny, tabele zgodności i źródła trafiają na ekran.
- **Bez pola tekstowego.** Interfejs nie ma pola do wpisywania wiadomości: rozmowa ma się odbywać głosem. Gdy rozpoznawanie mowy zawodzi, użytkownik wybiera odpowiedź z przycisków pokazanych do bieżącego pytania (np. kwoty budżetu, ekosystemy, „Tak” / „Nie”) (F10).

### 1.2 Zarządzanie turami (turn-taking)

| Decyzja | Wybór | Uzasadnienie |
|---|---|---|
| Rozpoczęcie wypowiedzi | **push-to-talk**: przycisk mikrofonu lub spacja | brak fałszywych aktywacji, prosta implementacja; słowo wybudzające jest zbędne w aplikacji przy biurku |
| Koniec wypowiedzi | ponowne kliknięcie albo automatycznie po ~1,2 s ciszy (VAD) | użytkownik nie musi pamiętać o „zakończeniu” |
| Przerwanie systemu (barge-in) | naciśnięcie mikrofonu w trakcie TTS przerywa mowę | długie odpowiedzi nie blokują rozmowy |
| Sygnalizacja stanu | wskaźnik: *gotowy / słucham / myślę / mówię* + dźwięk start/stop nagrywania | użytkownik zawsze wie, czy system go słucha |
| Limit nagrania | 30 s | ochrona przed zapomnianym włączonym mikrofonem |

### 1.3 Przetwarzanie jednej tury
```
mowa ─► [STT] ─► tekst + pewność ─► [NLU] ─► intencja + sloty + pewność
                                                   │
                                                   ▼
                                    [Menedżer dialogu: stan + ramka]
                              ┌────────────┬───────┴────────┬─────────────┐
                              ▼            ▼                ▼             ▼
                      dopytanie /   wyszukiwanie RAG   filtr katalogu   sprawdzenie
                     potwierdzenie   (wiedza ogólna)   (dane JSON)      zgodności (kod)
                              └────────────┴───────┬────────┴─────────────┘
                                                   ▼
                       [NLG: LLM + szablon wypowiedzi] ─► tekst na ekran + karty
                                                   ▼
                       [Normalizacja dla TTS: liczby, jednostki, skróty] ─► [TTS] ─► mowa
```

- **NLU** – LLM z wymuszonym wyjściem strukturalnym (JSON: `intent`, `slots`, `confidence`). Dzięki temu nie trzeba trenować własnego klasyfikatora, a wynik da się walidować w kodzie.
- **Menedżer dialogu** – deterministyczny kod (maszyna stanów + ramka). Decyduje, co zrobić dalej; LLM nie zarządza stanem samodzielnie. Zachowanie da się wtedy przewidzieć i przetestować.
- **Zgodność i filtrowanie** liczy kod na danych strukturalnych; LLM tylko je opisuje. RAG służy do pytań o wiedzę (standardy, poradniki).
- **Normalizacja dla TTS** – wniosek z ćwiczenia 2 (Piper): liczby, daty, kwoty i skróty były najsłabszą kategorią. Tekst dla TTS powstaje osobno: „1 249 zł” → „tysiąc dwieście czterdzieści dziewięć złotych”, „m²” → „metrów kwadratowych”, „Zigbee 3.0” → „Zigbi trzy zero”.

### 1.4 Stany (fazy) dialogu

```mermaid
stateDiagram-v2
    [*] --> Powitanie
    Powitanie --> ZbieranieWymagan
    ZbieranieWymagan --> ZbieranieWymagan: brakuje slotu → dopytanie
    ZbieranieWymagan --> Podsumowanie: minimum wypełnione
    Podsumowanie --> ZbieranieWymagan: korekta
    Podsumowanie --> Rekomendacja: potwierdzenie
    Rekomendacja --> Dopracowanie
    Dopracowanie --> Rekomendacja: zmiana wymagań / zamiana produktu
    Dopracowanie --> Zakonczenie: „to wszystko”
    Zakonczenie --> [*]
    Powitanie --> ObslugaSkargi: skarga po wcześniejszej rozmowie
    ObslugaSkargi --> Rekomendacja: przyczyna ustalona → poprawka
    ObslugaSkargi --> Przekazanie: bramka / brak rozwiązania
    Przekazanie --> [*]

    note right of ZbieranieWymagan
      W każdym stanie dostępne są intencje globalne:
      pytanie o wiedzę (RAG), pomoc, powtórz,
      cofnij, zacznij od nowa, zakończ.
      Po pytaniu pobocznym system wraca
      do przerwanego wątku.
    end note
```

| Stan | Cel | Wyjście ze stanu |
|---|---|---|
| **Powitanie** | przedstawienie roli, informacja o prywatności (N5), zachęta do opisania potrzeb | pierwsza wypowiedź użytkownika |
| **Zbieranie wymagań** | wypełnienie slotów obowiązkowych; pytanie o jeden brakujący slot na turę | sloty obowiązkowe wypełnione lub „pokaż już coś” |
| **Podsumowanie** | jawne potwierdzenie zebranych wymagań (N3) | „tak” → rekomendacja, korekta → zbieranie |
| **Rekomendacja** | prezentacja zestawu: głosem 2–3 kluczowe elementy i suma, na ekranie pełna lista | automatycznie → dopracowanie |
| **Dopracowanie** | pytania o produkty, zgodność, zamiany, zmiany budżetu (F6, F9) | „to wszystko” / zakończ |
| **Zakończenie** | podsumowanie, lista zakupów do skopiowania/eksportu z kodem rekomendacji (F11) | koniec sesji |
| **Obsługa skargi** | wczytanie poprzedniej rekomendacji, diagnoza przyczyny (maks. 3 pytania) – zob. 5.5 | przyczyna ustalona → poprawiona rekomendacja; bramka → przekazanie |
| **Przekazanie** | przekazanie konsultantowi z podsumowaniem (F12) | koniec sesji z asystentem |

**Pytania poboczne:** gdy użytkownik w trakcie zbierania wymagań pyta np. „czym jest Matter?”, menedżer odkłada bieżący wątek na stos, odpowiada (RAG) i wraca: „Wracając do budżetu – ile chcesz przeznaczyć?”.

---

## 2. Intencje użytkownika

| Intencja | Przykładowe wypowiedzi | Dostępna w stanie | Akcja systemu |
|---|---|---|---|
| `podaj_wymagania` | „Mam mieszkanie 50 metrów, budżet do dwóch tysięcy” | wszędzie | wypełnienie slotów, potwierdzenie niejawne |
| `zacznij_od_zera` | „Chcę zacząć ze smart home”, „Od czego zacząć?” | Powitanie | przejście do zbierania wymagań |
| `poproś_o_rekomendację` | „Co mi polecasz?”, „Pokaż zestaw” | wszędzie | rekomendacja; jeśli brakuje minimum – dopytanie o najważniejszy slot |
| `sprawdź_zgodność` | „Czy czujnik Aqara zadziała z Google Home?” | wszędzie | sprawdzenie w danych strukturalnych + uzasadnienie (F6) |
| `wyjaśnij_pojęcie` | „Co to jest Thread?”, „Po co mi hub?” | wszędzie | odpowiedź z RAG ze źródłem (F7) |
| `porównaj` | „Zigbee czy Wi-Fi?”, „Hue czy IKEA?” | wszędzie | porównanie z RAG, rekomendacja w kontekście ramki |
| `zmień_wymaganie` | „Jednak mam trzy tysiące”, „Przechodzę na Apple” | wszędzie | nadpisanie slotu, potwierdzenie, przeliczenie rekomendacji (F9) |
| `optymalizuj_budżet` | „Zostało mi 500 zł, co dokupić?” | Rekomendacja, Dopracowanie | ranking dodatków wg priorytetów |
| `szczegóły_produktu` | „Opowiedz o tym termostacie”, „Ile kosztuje bramka?” | Rekomendacja, Dopracowanie | karta produktu |
| `zamień_produkt` | „Daj coś tańszego zamiast kamery” | Rekomendacja, Dopracowanie | alternatywa z katalogu z zachowaniem zgodności |
| `potwierdź` / `zaprzecz` | „Tak”, „Zgadza się” / „Nie”, „Nie o to chodziło” | po pytaniu zamkniętym | zatwierdzenie / korekta |
| `nie_wiem` | „Nie wiem”, „Obojętnie” | Zbieranie | wartość domyślna + wyjaśnienie, co z niej wynika |
| `powtórz` | „Możesz powtórzyć?”, „Co?” | wszędzie | ponowienie ostatniej wypowiedzi (krócej) |
| `pomoc` | „Co umiesz?”, „Jak to działa?” | wszędzie | krótki opis możliwości + przykłady |
| `cofnij` / `zacznij_od_nowa` | „Cofnij to”, „Zacznijmy od nowa” | wszędzie | cofnięcie ostatniej zmiany / reset po potwierdzeniu |
| `zakończ` | „Dzięki, to wszystko” | wszędzie | podsumowanie i lista zakupów |
| `poza_zakresem` | „Jaka jutro pogoda?” | wszędzie | grzeczna odmowa i powrót do tematu |
| `zgłoś_skargę` | „Polecone głowice nie działają”, „Zmarnowałem pieniądze” | wszędzie (zwykle na początku rozmowy) | sprawdzenie bramek → diagnoza albo przekazanie (5.5) |
| `poproś_o_konsultanta` | „Chcę rozmawiać z człowiekiem” | wszędzie | natychmiastowe przekazanie z podsumowaniem (F12) |

---

## 3. Wymagane informacje (sloty ramki wymagań)

| Slot | Typ / wartości | Obowiązk. | Pytanie systemu | Walidacja | Potwierdzenie |
|---|---|---|---|---|---|
| `typ_lokalu` | mieszkanie / dom | tak | „Urządzasz mieszkanie czy dom?” | – | niejawne |
| `metraz` | liczba m² | tak | „Jaki jest mniej więcej metraż?” | 15–500 m² | **jawne** (liczba z STT) |
| `budzet` | kwota w zł | tak | „Ile chcesz przeznaczyć na start?” | 100–50 000 zł | **jawne** (liczba z STT) |
| `priorytety` | lista: oświetlenie, ogrzewanie, bezpieczeństwo, energia, rolety, multimedia | tak (≥1) | „Co jest dla Ciebie najważniejsze: światło, ogrzewanie czy bezpieczeństwo?” | słownik kategorii | niejawne |
| `ekosystem` | Google Home / Apple Home / Alexa / Home Assistant / brak | tak (może być „brak”) | „Masz już jakiś system, np. Google Home albo Apple?” | słownik | niejawne |
| `posiadane_urzadzenia` | lista produktów / hub | nie | „Masz już jakieś inteligentne urządzenia?” | dopasowanie do katalogu | jawne, gdy niejednoznaczne |
| `liczba_pomieszczen` | liczba | nie (domyślnie z metrażu) | „Ile jest pomieszczeń?” | 1–20 | niejawne |
| `standard` | Zigbee / Matter-Thread / Wi-Fi / Z-Wave / obojętnie | nie (domyślnie dobiera system) | – (pytamy tylko zaawansowanych) | słownik | niejawne |
| `ograniczenia` | wynajem (bez ingerencji w instalację), brak przewodu N, brak hubu | nie | „Czy mieszkanie jest wynajmowane?” | – | niejawne |
| `lokalnosc` | lokalnie / chmura / obojętnie | nie | – (gdy użytkownik wspomni prywatność) | – | niejawne |

**Minimum do rekomendacji:** `budzet`, `priorytety`, `ekosystem` i `typ_lokalu` lub `metraz`. Jeśli użytkownik prosi o rekomendację wcześniej, system dopytuje tylko o brakujące z tej listy, a resztę uzupełnia wartościami domyślnymi i mówi o tym („Zakładam, że nie masz jeszcze żadnego hubu”).

**Kolejność dopytywania:** budżet → priorytety → ekosystem → typ lokalu / metraż → sloty opcjonalne (tylko gdy wpływają na wynik, np. `ograniczenia` przy oświetleniu podtynkowym).

**Polityka potwierdzeń (N3):**

- *Jawne potwierdzenie* – wartości liczbowe rozpoznane przez STT (budżet, metraż) oraz decyzje nieodwracalne (reset).
- *Niejawne potwierdzenie* – pozostałe sloty: system powtarza wartość w następnym pytaniu („Dobrze, Google Home. A jaki masz budżet?”), więc użytkownik może od razu poprawić.
- *Podsumowanie zbiorcze* – przed pierwszą rekomendacją.

---

## 4. Struktura wypowiedzi

### 4.1 Persona i styl systemu

- Nazwa: **„Iskra” – doradczyni smart home**. Kompetentna, życzliwa, rzeczowa, bez marketingowego tonu.
- Zwraca się per **„Ty”**. Użytkownik może przejść na „Pan/Pani” – system wtedy dostosuje formę.
- Mówi w pierwszej osobie, rodzaj żeński („sprawdziłam”), zgodnie z głosem wybranym w ćwiczeniu 2 (Piper `pl_PL-gosia-medium`). Formy rodzajowe są w szablonach, więc zmiana głosu nie wymaga zmian w logice.

### 4.2 Zasady wypowiedzi głosowej

1. **Krótko:** jedna wypowiedź TTS to maks. 2–3 zdania (~35 słów). Dłuższe treści idą na ekran z komunikatem „szczegóły masz na ekranie”.
2. **Jedno pytanie na turę**, zawsze na końcu wypowiedzi. Użytkownik wie, że teraz jego kolej.
3. **Wyliczenia głosem maks. 3 elementy**; pełne listy tylko na ekranie.
4. **Schemat tury:** `[nawiązanie / potwierdzenie] + [treść] + [pytanie lub propozycja następnego kroku]`.
   - *„Dobrze, dwa tysiące złotych. Na start polecam oświetlenie i czujniki w standardzie Zigbee. Chcesz zobaczyć konkretny zestaw?”*
5. **Liczby zaokrąglone głosem** („około tysiąca dziewięciuset złotych”), dokładnie na ekranie.
6. **Bez symboli i skrótów w tekście dla TTS** (normalizacja, p. 1.3). Nazwy obce w transkrypcji fonetycznej ze słownika wymowy (Zigbee → „zigbi”, Thread → „tred”, Matter → „mater”).
7. **Źródła:** głosem krótko („według dokumentacji Zigbee2MQTT”), na ekranie pełny odnośnik (F7).
8. **Niepewność wprost:** „nie mam tego produktu w bazie”, a nie zgadywanie (F8).

### 4.3 Wypowiedzi użytkownika – czego się spodziewamy

| Typ | Przykład | Obsługa |
|---|---|---|
| Wielosłotowa | „Mieszkanie 50 metrów, mam Google Home, do dwóch tysięcy” | NLU wyciąga wszystkie sloty naraz |
| Eliptyczna | „Dwa tysiące.” | interpretacja w kontekście ostatniego pytania (oczekiwany slot) |
| Z korektą w zdaniu | „Półtora… nie, dwa tysiące” | brana jest ostatnia wartość |
| Przybliżona | „Coś koło tysiąca”, „Nie więcej niż dwa” | zakres, górna granica |
| Potoczna / marki | „Mam takiego głośnika od Google’a”, „Hue” | normalizacja do słownika encji |
| Pytanie w trakcie odpowiedzi | „Dwa tysiące, a hub jest w tym wliczony?” | slot + pytanie poboczne |

### 4.4 Szablony kluczowych wypowiedzi systemu

| Sytuacja | Szablon |
|---|---|
| Powitanie | „Cześć, jestem Iskra, doradczyni smart home. Pomogę Ci dobrać zgodne ze sobą urządzenia. Opowiedz, co chcesz zautomatyzować, albo zapytaj o cokolwiek.” |
| Dopytanie o slot | „{nawiązanie}. {pytanie o slot}?” |
| Potwierdzenie jawne | „Dobrze rozumiem, że {slot} to {wartość}?” |
| Podsumowanie | „Podsumuję: {typ_lokalu} {metraz} metrów, budżet {budzet}, ekosystem {ekosystem}, priorytet: {priorytety}. Czy wszystko się zgadza?” |
| Rekomendacja | „Proponuję zestaw za około {suma}. Najważniejsze to {p1}, {p2} i {p3}. Całość jest zgodna z {ekosystem}. Pełną listę masz na ekranie. Chcesz coś zmienić?” |
| Zgodność – tak | „Tak, {produkt} działa z {cel} przez {standard/most}. {zastrzeżenie}.” |
| Zgodność – nie | „Nie bezpośrednio. {produkt} wymaga {wymaganie}. Możesz {rozwiązanie} albo wybrać {alternatywa}. Pokazać alternatywę?” |
| Brak wiedzy | „Nie mam pewnych informacji o {temat}. Mogę za to {co_mogę}.” |

---

## 5. Obsługa błędów, niejednoznaczności i sytuacji wyjątkowych

### 5.1 Błędy rozpoznawania mowy i rozumienia

| Sytuacja | Wykrywanie | Reakcja systemu |
|---|---|---|
| **Cisza / brak mowy** | VAD: brak mowy, `no_speech_prob` Whispera wysokie | 1. „Nic nie usłyszałam. Spróbuj jeszcze raz.” 2. kolejny raz: „Jeśli mikrofon nie działa, wybierz odpowiedź z przycisków na ekranie.” + przyciski z odpowiedziami do bieżącego pytania (F10) |
| **Niska pewność STT** | średni `avg_logprob` < próg, bardzo krótki tekst | prośba o powtórzenie z cytatem: „Usłyszałam «dwa tysiące pięćset», czy dobrze?”. Dla liczb zawsze potwierdzenie |
| **Hałas / urwana wypowiedź** | nagranie przy limicie 30 s, wiele wtrąceń | „Chyba coś przerwało nagranie. Powiedz proszę jeszcze raz, krócej.” |
| **Nierozpoznana intencja** | NLU `confidence` < próg lub `intent = brak` | eskalacja w 3 krokach: (1) ogólne dopytanie „Nie zrozumiałam, możesz powiedzieć inaczej?”, (2) dopytanie z przykładami „Możesz np. podać budżet albo zapytać o zgodność urządzeń”, (3) przyciski szybkich odpowiedzi na ekranie |
| **Korekta użytkownika** | intencja `zmień_wymaganie` / „nie, miałem na myśli…” | nadpisanie slotu, potwierdzenie nowej wartości, przeliczenie rekomendacji |
| **Wartość poza zakresem** | walidacja slotu (np. budżet 20 zł, 5000 m²) | „Pięć tysięcy metrów to bardzo dużo – chodziło o pięćdziesiąt?” |

### 5.2 Niejednoznaczności

| Przykład | Problem | Reakcja |
|---|---|---|
| „Mam Hue” | żarówki czy mostek Hue Bridge? | „Masz sam mostek Hue Bridge czy tylko żarówki podłączone przez Bluetooth?” |
| „Mam Google” | Google Home (Nest Hub), sam głośnik czy Android? | pytanie zamknięte z 2–3 opcjami |
| „Dodaj czujnik” | jaki typ: ruchu, otwarcia, temperatury, zalania? | „Jaki czujnik: ruchu, otwarcia drzwi czy temperatury?” (na ekranie przyciski) |
| „Dwa i pół” w odpowiedzi na pytanie o budżet | brak jednostki | interpretacja w kontekście slotu (2500 zł) + jawne potwierdzenie |
| „Ten tańszy” | odwołanie anaforyczne | rozwiązywanie względem ostatnio wymienionych produktów; gdy >1 kandydat – dopytanie |
| „Zigbee czy coś” | niepewna preferencja | zapis jako preferencja „miękka”, nie twarde ograniczenie |

Zasada: **pytamy tylko wtedy, gdy odpowiedź zmienia wynik.** Jeśli niejednoznaczność nie wpływa na rekomendację, system przyjmuje najbardziej prawdopodobną interpretację i potwierdza ją niejawnie.

### 5.3 Sytuacje wyjątkowe w domenie

| Sytuacja | Reakcja |
|---|---|
| **Sprzeczne wymagania** (300 zł na „całe mieszkanie”) | wskazanie konfliktu i propozycja: „Za 300 zł zrobimy dobry start, np. oświetlenie w salonie. Od którego pomieszczenia zaczynamy?” |
| **Brak produktów spełniających warunki** | rozluźnianie ograniczeń po kolei, z pytaniem: „Nie mam termostatu z Matter w tej cenie. Mogę pokazać wersję Zigbee z bramką albo trochę droższą z Matter.” |
| **Niezgodność z posiadanym sprzętem** | wyjaśnienie przyczyny i jedno lub dwa rozwiązania (most, bramka, alternatywa) |
| **Pytanie spoza bazy wiedzy** (RAG: podobieństwo < próg) | F8: „Nie mam pewnych informacji o tym modelu. Mogę sprawdzić podobne urządzenia z mojej bazy.” |
| **Pytanie spoza domeny** | „Pomagam tylko w doborze sprzętu smart home. Wróćmy do Twojego zestawu?” |
| **Bezpieczeństwo** (montaż przy instalacji 230 V) | ostrzeżenie: „Montaż przekaźnika podtynkowego wymaga pracy przy instalacji elektrycznej – zleć to elektrykowi.” |
| **Reset rozmowy** | jawne potwierdzenie: „Na pewno zacząć od nowa? Stracisz zebrane wymagania.” |

### 5.4 Błędy techniczne

| Sytuacja | Reakcja |
|---|---|
| Przekroczony czas odpowiedzi LLM/RAG (> 10 s) | komunikat podtrzymujący po ~3 s („Sprawdzam zgodność…”); po timeout: „Coś poszło nie tak, spróbuję jeszcze raz” + ponowienie |
| Błąd TTS | odpowiedź tylko na ekranie + ikona informująca o braku dźwięku |
| Brak dostępu do mikrofonu | instrukcja nadania uprawnień; do tego czasu każde pytanie ma na ekranie przyciski z odpowiedziami (F10) |
| Utrata stanu (odświeżenie strony) | ramka zapisywana w sesji; po powrocie: „Wracamy do rozmowy? Mam zapisane Twoje wymagania.” |

### 5.5 Powrót klienta ze skargą po wcześniejszej rozmowie

**Sytuacja:** użytkownik kupił zestaw według rekomendacji, a po kilku dniach wraca: „Głowice, które poleciłaś, nie działają z Google Home. Zmarnowałem pieniądze.” Trzeba rozstrzygnąć, czy przekazać go od razu konsultantowi, czy najpierw ustalić przyczynę i spróbować naprawić sytuację nową rekomendacją.

#### Porównanie strategii

| | A. Od razu do człowieka | B. Asystent diagnozuje i proponuje nową rekomendację |
|---|---|---|
| **Zalety** | klient od razu czuje, że sprawa jest traktowana poważnie; brak ryzyka, że bot pogłębi frustrację; człowiek załatwi sprawy formalne (zwrot, reklamacja) | wiele problemów da się rozwiązać od ręki (konfiguracja, brak aktualizacji, zasięg); działa całą dobę; przyczyna trafia do bazy wiedzy, więc błąd się nie powtórzy |
| **Wady** | konsultant zaczyna diagnozę od zera; koszt i czas oczekiwania (np. w nocy); system nie uczy się na swoich błędach | ryzyko „pętli z botem” i eskalacji złości; asystent nie załatwi zwrotu pieniędzy ani wadliwego egzemplarza; nowa rekomendacja bez znajomości przyczyny może powtórzyć błąd |

#### Decyzja: model hybrydowy
Zasada: **najpierw wysłuchaj, krótko diagnozuj, zawsze zostaw drogę do człowieka.** O tym, czy przekazujemy od razu, decydują jawne warunki (bramki), a nie LLM.

```mermaid
flowchart TD
    A[Skarga: intencja zgłoś_skargę] --> B{Bramka natychmiastowego przekazania?}
    B -- tak --> H[Przekazanie konsultantowi z podsumowaniem]
    B -- nie --> C[Uznanie problemu + wczytanie poprzedniej rekomendacji]
    C --> D[Diagnoza: maks. 3 pytania]
    D --> E{Przyczyna}
    E -- błąd rekomendacji --> F1[Przyznanie błędu + poprawka<br/>najmniejszym kosztem + zgłoszenie do bazy]
    E -- konfiguracja --> F2[Instrukcja krok po kroku z RAG]
    E -- nowe / nieznane wcześniej wymagania --> F3[Nowa rekomendacja bez obwiniania]
    E -- wada egzemplarza, zwrot --> H
    E -- nieustalona --> H
    F1 & F2 & F3 --> G{Czy to rozwiązuje problem?}
    G -- tak --> Z[Zamknięcie skargi]
    G -- nie --> H
```

**Bramki natychmiastowego przekazania** – system nie diagnozuje i nie przekonuje, gdy zachodzi którykolwiek warunek:

| Bramka | Przykład | Uzasadnienie |
|---|---|---|
| Wyraźna prośba o człowieka | „Chcę rozmawiać z człowiekiem” | odmowa lub namawianie to najszybsza droga do eskalacji |
| Sprawa poza kompetencją asystenta | zwrot pieniędzy, reklamacja w sklepie, gwarancja, szkoda materialna | asystent jest doradcą, nie sprzedawcą – i tak nie pomoże |
| Bezpieczeństwo | iskrzenie, przegrzewanie, zapach spalenizny | najpierw komunikat: „Odłącz zasilanie i nie używaj urządzenia”, potem człowiek lub elektryk |
| Powtórna skarga w tej samej sprawie | druga wizyta z tym samym problemem | poprzednia próba asystenta nie zadziałała |
| Silne emocje | wulgaryzmy, groźby, „mam dość tego bota” | rozpoznaje LLM (pole `nastroj` w wyniku NLU); jedno przeproszenie i przekazanie |
| Diagnoza nie dała wyniku | po 3 pytaniach przyczyna nadal nieznana | limit chroni przed pętlą |

**Gdy bramki nie zachodzą:**

1. **Uznanie bez sporu** – jedno zdanie empatii, bez tłumaczenia się: „Przykro mi, że zestaw nie działa tak, jak powinien. Sprawdzę, co poszło nie tak.” Nie mówimy „według mojej rekomendacji wszystko powinno działać”.
2. **Wczytanie historii** – poprzednia ramka wymagań i rekomendacja (po kodzie z listy zakupów, np. `ISK-4821`, lub z pamięci przeglądarki). Użytkownik nie musi opowiadać wszystkiego od nowa.
3. **Diagnoza – maks. 3 pytania zamknięte:** który produkt, jaki objaw (nie pojawia się w aplikacji / widoczny, ale nie reaguje / działa z przerwami), co już było próbowane. Po każdym pytaniu dostępny jest przycisk „Połącz z konsultantem”.
4. **Klasyfikacja przyczyny i reakcja:**

    | Przyczyna | Reakcja |
    |---|---|
    | **Błąd rekomendacji** (niezgodność, której nie było w bazie, nieaktualne dane) | przyznanie wprost („to mój błąd”); najpierw rozwiązanie bez dokupowania, potem wymiana tylko wadliwej pozycji; wpis w bazie oznaczony do weryfikacji |
    | **Konfiguracja** (parowanie, aktualizacja, zasięg) | instrukcja krok po kroku z RAG, po niej pytanie: „Czy teraz działa?” |
    | **Wymagania, o których wcześniej nie wiedzieliśmy** (np. wynajem, brak przewodu N) | bez obwiniania: „Nie wiedziałam wtedy, że…” → nowa rekomendacja |
    | **Wada egzemplarza / zwrot** | przekazanie + informacja, że reklamację składa się u sprzedawcy |

5. **Zamknięcie** – potwierdzenie, że rozwiązanie pomaga. Jeśli nie, przekazanie.

**„Udobruchanie” klienta.** Asystent nie sprzedaje, więc nie może dać rabatu. Odzyskuje zaufanie inaczej: przyznaje błąd, podaje konkretne rozwiązanie, wybiera wariant najtańszy (najlepiej bez dokupowania) i zapewnia, że błąd został zgłoszony. **Nowa rekomendacja pojawia się dopiero po ustaleniu przyczyny.** Gdyby asystent od razu zaproponował inny zestaw, mógłby powtórzyć ten sam błąd i stracić resztę zaufania.

**Przekazanie do konsultanta (handoff):**

- Użytkownik słyszy: „Przekazuję sprawę konsultantowi razem z podsumowaniem, więc nie musisz niczego powtarzać.”
- Konsultant dostaje pakiet: poprzednią ramkę i rekomendację, opis problemu, odpowiedzi z diagnozy, co już było próbowane, ocenę nastroju i powód przekazania.
- Gdy konsultant jest niedostępny (w projekcie nie ma prawdziwego konsultanta): zapisane zgłoszenie z numerem i czasem odpowiedzi, kontakt w wybranej formie. W prototypie przekazanie jest symulowane.

**Styl wypowiedzi w skardze:** empatia w jednym zdaniu na początku, bez powtarzania jej w każdej turze. Bez sporów i usprawiedliwień, zawsze konkretny następny krok. Ton spokojny, krótsze zdania niż zwykle.

**Wymagania wynikające z tej sytuacji:**

| ID | Wymaganie |
|---|---|
| F11 | System przechowuje historię rekomendacji (kod rekomendacji, za zgodą użytkownika – N5) i potrafi ją wczytać przy kolejnej rozmowie. |
| F12 | System przekazuje rozmowę konsultantowi z automatycznym podsumowaniem; użytkownik może o to poprosić w każdej chwili. |
| F13 | System rejestruje skargi z ustaloną przyczyną; błędy bazy wiedzy trafiają do weryfikacji. |

---

## 6. Scenariusze rozmów

Oznaczenia: **U** – użytkownik, **I** – Iskra, `[…]` – adnotacja (intencja, sloty, stan, akcja). Teksty dialogów służą też jako zbiór testowy dla NLU i późniejszej ewaluacji.

### Scenariusz 1 – Pierwszy zakup od zera (ścieżka główna)
> **I:** Cześć, jestem Iskra, doradczyni smart home. Pomogę Ci dobrać zgodne ze sobą urządzenia. Opowiedz, co chcesz zautomatyzować.
>
> **U:** Chcę zacząć ze smart home w mieszkaniu, mam jakieś pięćdziesiąt metrów i do dwóch tysięcy złotych.
>
> `[podaj_wymagania: typ_lokalu=mieszkanie, metraz=50, budzet≤2000 → brak: priorytety, ekosystem]`
>
> **I:** Świetnie, mieszkanie pięćdziesiąt metrów i budżet do dwóch tysięcy złotych. Co jest dla Ciebie najważniejsze: oświetlenie, ogrzewanie czy bezpieczeństwo?
>
> **U:** Światło i żeby taniej grzać.
>
> `[priorytety=[oświetlenie, ogrzewanie]]`
>
> **I:** Dobrze, oświetlenie i ogrzewanie. Masz już jakiś system, na przykład Google Home albo Apple?
>
> **U:** Mam głośnik Google Nest Mini.
>
> `[ekosystem=Google Home, posiadane=[Nest Mini]; Nest Mini nie jest hubem Zigbee/Thread → notatka dla rekomendacji]`
>
> **I:** Podsumuję: mieszkanie pięćdziesiąt metrów, budżet do dwóch tysięcy złotych, Google Home, priorytet to światło i ogrzewanie. Zgadza się?
>
> **U:** Tak.
>
> `[potwierdź → stan: Rekomendacja; filtr katalogu + sprawdzenie zgodności]`
>
> **I:** Proponuję zestaw za około tysiąc osiemset złotych. Podstawą jest bramka Zigbee, do tego sześć żarówek i trzy głowice termostatyczne. Wszystko połączysz z Google Home. Pełną listę masz na ekranie. Chcesz coś zmienić?
>
> *(ekran: karta zestawu – 1× bramka Zigbee 3.0 z obsługą Matter, 6× żarówka Zigbee E27, 3× głowica termostatyczna Zigbee, 2× czujnik otwarcia okna; ceny przykładowe; suma 1 808 zł; znaczniki zgodności; źródła)*
>
> **U:** Po co mi ta bramka?
>
> `[wyjaśnij_pojęcie → RAG]`
>
> **I:** Żarówki i głowice Zigbee nie łączą się bezpośrednio z Wi-Fi. Bramka tłumaczy ich sygnał i udostępnia je w Google Home. Dzięki niej urządzenia zużywają mniej prądu, a głowice dłużej działają na bateriach. Według dokumentacji Zigbee2MQTT jedna bramka obsłuży całe mieszkanie.
>
> **U:** Okej, to wszystko, dzięki.
>
> `[zakończ → stan: Zakończenie]`
>
> **I:** Proszę bardzo. Listę zakupów możesz skopiować albo pobrać z ekranu. Powodzenia z pierwszym smart home!

### Scenariusz 2 – Sprawdzenie zgodności i niezgodność
> **U:** Mam Apple HomePod mini. Czy czujnik ruchu Aqara P1 będzie z nim działał?
>
> `[sprawdź_zgodność: produkt=Aqara P1 (Zigbee), cel=Apple Home, posiadane=[HomePod mini (hub Thread/Matter)]]`
>
> **I:** Nie bezpośrednio. Aqara P1 działa w standardzie Zigbee, a HomePod mini obsługuje Thread i Matter. Możesz dokupić hub Aqara, który przekaże czujnik do Apple Home, albo wybrać czujnik z Matter przez Thread. Pokazać obie opcje?
>
> **U:** Pokaż.
>
> *(ekran: porównanie 2 opcji – koszt, liczba urządzeń, zalety)*
>
> **I:** Opcja z hubem kosztuje więcej, ale opłaca się, jeśli planujesz kolejne czujniki Aqara. Pojedynczy czujnik z Matter jest prostszy i tańszy. Którą wybierasz?

### Scenariusz 3 – Pytanie poboczne w trakcie zbierania wymagań (inicjatywa mieszana)
> **I:** Masz już jakiś system, na przykład Google Home albo Apple?
>
> **U:** Jeszcze nie. A właściwie czym się różni Zigbee od Matter?
>
> `[ekosystem=brak + wyjaśnij_pojęcie → odłożenie wątku na stos, RAG]`
>
> **I:** Zigbee to sprawdzony standard radiowy, który wymaga bramki. Matter to nowszy wspólny język urządzeń różnych marek – działa przez Wi-Fi albo przez sieć Thread. Bez systemu Matter daje Ci najwięcej swobody wyboru później. Wracając do Twojego zestawu: ile chcesz przeznaczyć na start?

### Scenariusz 4 – Zmiana wymagań i optymalizacja budżetu
> *(stan: Dopracowanie, rekomendacja za ok. 1 800 zł)*
>
> **U:** Jednak mam trzy tysiące, i chciałbym też coś do bezpieczeństwa.
>
> `[zmień_wymaganie: budzet 2000→3000; priorytety += bezpieczeństwo]`
>
> **I:** Rozumiem, budżet trzy tysiące złotych, dochodzi bezpieczeństwo. Dobrze zrozumiałam kwotę?
>
> **U:** Tak.
>
> **I:** Do zestawu dodałam czujnik zalania, dwa czujniki otwarcia drzwi i syrenę. Razem wychodzi około dwóch tysięcy trzystu złotych. Zostaje Ci jeszcze około siedmiuset złotych. Chcesz kamerę wewnętrzną czy zostawić zapas?
>
> **U:** Zostaw zapas.

### Scenariusz 5 – Błąd rozpoznawania mowy i potwierdzenie liczby
> **I:** Ile chcesz przeznaczyć na start?
>
> **U:** *(w hałasie)* Półtora tysiąca.
>
> `[STT: „pół tora tysiąca” – niska pewność, slot liczbowy → potwierdzenie jawne]`
>
> **I:** Usłyszałam «tysiąc pięćset złotych». Czy dobrze?
>
> **U:** Nie, dwa i pół.
>
> `[zaprzecz + korekta; „dwa i pół” bez jednostki → kontekst slotu budżet → 2500 zł]`
>
> **I:** Dwa tysiące pięćset złotych, zgadza się?
>
> **U:** Tak.
>
> *(gdyby kolejna próba też się nie udała: „Mam kłopot ze zrozumieniem kwoty. Wybierz ją z przycisków na ekranie.” + przyciski z kwotami, np. 1 000 / 1 500 / 2 000 / 2 500 / 3 000 zł)*

### Scenariusz 6 – Pytanie poza wiedzą systemu i poza domeną
> **U:** Czy Shelly Wave Pro 3 obsługuje Z-Wave Long Range?
>
> `[wyjaśnij_pojęcie; RAG: brak dokumentu powyżej progu podobieństwa]`
>
> **I:** Nie mam pewnych informacji o tym modelu, więc nie chcę zgadywać. Mogę pokazać przekaźniki Shelly, które mam w bazie, albo wyjaśnić, czym jest Z-Wave. Co wybierasz?
>
> **U:** A jaka będzie jutro pogoda?
>
> `[poza_zakresem]`
>
> **I:** Tu nie pomogę – zajmuję się tylko doborem sprzętu smart home. Wrócimy do przekaźników?

### Scenariusz 7 – Niejednoznaczna encja
> **U:** Mam już Hue, dodaj mi coś do sypialni.
>
> `[podaj_wymagania: posiadane=„Hue” – niejednoznaczne (Bridge vs żarówki BT); „coś” – brak kategorii]`
>
> **I:** Masz mostek Hue Bridge czy same żarówki sterowane przez Bluetooth?
>
> **U:** Mostek.
>
> **I:** Świetnie, mostek obsługuje urządzenia Zigbee. Co chcesz mieć w sypialni: światło, czujnik ruchu czy sterowanie roletą?

### Scenariusz 8 – Skarga po zakupie: diagnoza i poprawiona rekomendacja (5.5)
> *(nowa sesja; użytkownik wraca kilka dni po scenariuszu 1)*
>
> **U:** Kupiłem zestaw, który mi poleciłaś, i głowice w ogóle nie działają z Google Home. Zmarnowałem pieniądze.
>
> `[zgłoś_skargę · nastrój: zdenerwowany (umiarkowanie) · bramki: brak → diagnoza · wczytano rekomendację ISK-4821]`
>
> **I:** Przykro mi, że zestaw nie działa tak, jak powinien. Sprawdzę, co poszło nie tak. Widzę Twoją listę: bramka Zigbee, sześć żarówek i trzy głowice. Czy głowice w ogóle nie pojawiają się w aplikacji bramki, czy są tam widoczne, tylko nie ma ich w Google Home?
>
> **U:** W aplikacji bramki są, ale w Google Home ich nie ma.
>
> `[objaw: widoczne w bramce, brak w Google Home → dane: mostek Matter bramki nie udostępnia głowic termostatycznych → przyczyna: błąd rekomendacji]`
>
> **I:** Już wiem, w czym problem, i to mój błąd. Ta bramka przekazuje do Google Home oświetlenie i czujniki, ale nie głowice. Nie miałam tego ograniczenia w bazie. Dobra wiadomość: głowice działają w aplikacji bramki, więc harmonogram ogrzewania ustawisz tam już dziś, bez dopłat. Jeśli chcesz sterować nimi głosem, pokażę głowice zgodne z Google Home. Którą opcję wybierasz?
>
> **U:** Pokaż, ale nie chcę znowu dużo wydawać.
>
> **I:** Wymieniamy tylko głowice, reszta zestawu zostaje. Różnica to około trzystu złotych. Jeśli obecne głowice były kupione przez internet, zwykle można je zwrócić w ciągu czternastu dni. Szczegóły masz na ekranie. Czy takie rozwiązanie Ci odpowiada?
>
> *(ekran: lista z oznaczeniem „zamiana” przy głowicach, różnica kosztu, przycisk „Połącz z konsultantem”)*
>
> **U:** Tak, może być.
>
> `[potwierdź · skarga zamknięta · przyczyna: błąd danych (ograniczenie mostka Matter) → wpis do weryfikacji w bazie (F13)]`
>
> **I:** Zaktualizowałam listę – zmienione pozycje są oznaczone. Zgłosiłam też ten błąd, żeby nie powtórzył się u innych. Gdyby nowe głowice sprawiały kłopot, powiedz – połączę Cię z konsultantem.

### Scenariusz 9 – Skarga z natychmiastowym przekazaniem do konsultanta (5.5)
> **U:** To już drugi raz! Te czujniki znowu nie działają. Chcę zwrotu pieniędzy i rozmowy z człowiekiem.
>
> `[zgłoś_skargę + poproś_o_konsultanta · bramki: prośba o człowieka ✓, zwrot pieniędzy ✓, powtórna skarga ✓ → przekazanie bez diagnozy]`
>
> **I:** Rozumiem i przepraszam, że znowu masz z tym kłopot. Przekazuję sprawę konsultantowi razem z podsumowaniem naszych rozmów, więc nie musisz niczego powtarzać. Zwrot pieniędzy załatwia sklep, w którym kupione były czujniki – konsultant pomoże Ci go przygotować.
>
> `[handoff: ramka + rekomendacja ISK-4821 + historia skarg (1 poprzednia) + nastrój: wysoka frustracja + powód: prośba o człowieka, zwrot]`
>
> **I:** Zgłoszenie ma numer S-1027. Konsultant odpowiada w dni robocze w ciągu 24 godzin. Wolisz kontakt mailowy czy telefoniczny?
>
> **U:** Mailowy.
>
> **I:** Dobrze, konsultant odpisze mailem. Podsumowanie sprawy masz na ekranie.

---

## 7. Makieta interfejsu

Makieta (plik makieta.html) to klikalny prototyp. Działa offline, w samej przeglądarce, bez serwera. Pokazuje docelowy układ i przebieg scenariuszy z rozdziału 6: odtwarza je krok po kroku, aktualizuje panel wymagań i odczytuje odpowiedzi głosem przeglądarki (Web Speech API, `pl-PL`), jeśli przeglądarka go udostępnia. To makieta: nie ma prawdziwego STT ani LLM.

Układ ekranu:

1. **Pasek górny** – nazwa, wskaźnik stanu (*gotowy / słucham / myślę / mówię*), przełącznik głosu (wł./wył.), przycisk „Zacznij od nowa”.
2. **Kolumna rozmowy (lewa, główna)** – historia tur. Wypowiedzi użytkownika z ikoną źródła (🎤 głos / 👆 przycisk). Gdy STT ma niską pewność, wypowiedź jest podkreślona. Odpowiedzi Iskry mają odnośniki do źródeł. Pod spodem przyciski szybkich odpowiedzi (np. „Tak” / „Nie” / opcje do wyboru).
3. **Pasek wejścia** – duży przycisk mikrofonu (push-to-talk, spacja); pola tekstowego nie ma. Ponieważ makieta nie ma prawdziwego STT, obok mikrofonu widać kwestię użytkownika z bieżącego scenariusza. Kliknięcie jej, mikrofonu albo spacji odtwarza ją jak nagraną wypowiedź.
4. **Panel „Twoje wymagania” (prawa kolumna)** – sloty ramki z oznaczeniem: wypełniony / domyślny / brakujący. Kliknięcie ✎ przy wartości rozpoczyna jej korektę: Iskra prosi o podanie nowej wartości głosem (F9).
5. **Panel „Rekomendacja”** – lista urządzeń z ceną, standardem i znacznikiem zgodności z ekosystemem; suma vs budżet (pasek); źródła.

Uzasadnienie układu: panel wymagań pokazuje stan dialogu, więc błąd STT widać od razu i można go wskazać do poprawki, a rekomendacja na ekranie zwalnia TTS z czytania długich list (zasada 4.2).

---

## 8. Wymagania i ich realizacja

| ID | Wymaganie | Gdzie w projekcie |
|---|---|---|
| F1 | System przyjmuje wypowiedzi głosowe w języku polskim i zamienia je na tekst (STT). | 1.2, 1.3 |
| F2 | System odpowiada głosem po polsku (TTS), a treść odpowiedzi widać równolegle na ekranie. | 1.3, 4.2 |
| F3 | System prowadzi dialog wieloturowy i pamięta podane wymagania w trakcie sesji. | 1.1 (ramka), 3 |
| F4 | System dopytuje o brakujące informacje (budżet, metraż, ekosystem, standard). | 3 (kolejność dopytywania, minimum) |
| F5 | System generuje rekomendację zestawu urządzeń z uzasadnieniem. | 1.4 (stan Rekomendacja), 4.4, scen. 1 |
| F6 | System weryfikuje zgodność wybranych urządzeń (standard, hub, ekosystem). | 2 (`sprawdź_zgodność`), 5.3, scen. 2 |
| F7 | Odpowiedzi merytoryczne bazują na wyszukanych fragmentach bazy wiedzy (RAG) i wskazują źródło. | 1.3 (RAG), 4.2 p. 7, scen. 1 i 3 |
| F8 | System informuje, gdy nie ma wiedzy, zamiast zgadywać. | 4.2 p. 8, 5.3, scen. 6 |
| F9 | Użytkownik może poprawić wcześniej podane wymagania i uzyskać zaktualizowaną rekomendację. | 2 (`zmień_wymaganie`), 7 (korekta slotów), scen. 4 |
| F10 | Gdy STT zawiedzie, użytkownik może kontynuować rozmowę, wybierając odpowiedź z przycisków na ekranie. | 1.1, 5.1, 5.4, scen. 5 |
| F11 | System przechowuje historię rekomendacji i potrafi ją wczytać przy kolejnej rozmowie. | 5.5, scen. 8 i 9 |
| F12 | System przekazuje rozmowę konsultantowi z automatycznym podsumowaniem. | 5.5, scen. 9 |
| F13 | System rejestruje skargi z ustaloną przyczyną; błędy bazy wiedzy trafiają do weryfikacji. | 5.5, scen. 8 |
| N3 | Odporność na błędy STT: istotne wartości (np. budżet) są potwierdzane. | 3 (polityka potwierdzeń), 5.1, scen. 5 |
| N5 | Prywatność: jasna informacja, które dane trafiają do usług zewnętrznych. | 1.4 (powitanie), 5.5 (zgoda na zapis historii) |
