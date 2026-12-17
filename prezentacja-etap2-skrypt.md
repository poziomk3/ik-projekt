# Skrypt wypowiedzi – prezentacja Etapu 2

Plik `prezentacja-etap2.pptx`, 11 slajdów. Ten sam tekst jest w notatkach pod slajdami. Czas: ok. 10–11 minut (ok. 1 minuta na slajd). Wypowiedzi w nawiasach kwadratowych to wskazówki dla prowadzącego, nie tekst do mówienia.

## Slajd 1 – Głosowy doradca doboru sprzętu smart home

Dzień dobry, nazywamy się Karol Zając i Kacper Tomczyk. W pierwszym etapie przedstawiliśmy koncepcję głosowego doradcy, który po polsku pomaga dobrać sprzęt smart home. Zbiera wymagania, takie jak metraż, budżet i posiadany ekosystem, i proponuje zestaw zgodnych ze sobą urządzeń. Dziś pokażemy drugi etap, czyli projekt samej rozmowy: model interakcji, przebieg dialogu, intencje i sloty, strukturę wypowiedzi, obsługę błędów, przykładowy scenariusz i makietę interfejsu.

## Slajd 2 – Dialog zadaniowy z inicjatywą mieszaną

To dialog zadaniowy z inicjatywą mieszaną. Stan rozmowy opisujemy ramką wymagań, czyli zestawem slotów: budżet, metraż, ekosystem i tak dalej. Jedna wypowiedź może wypełnić kilka slotów naraz, więc kolejność pytań nie jest sztywna. System dopytuje o brakujące informacje, ale użytkownik w każdej chwili może zapytać o coś innego, zmienić zdanie albo poprosić o wynik.

Ważna decyzja projektowa: model językowy tylko rozumie wypowiedź, czyli zamienia ją na JSON z intencją i slotami, a potem formułuje odpowiedź. Stan dialogu i zgodność urządzeń liczy zwykły, deterministyczny kod. Dzięki temu zachowanie systemu da się przewidzieć i przetestować.

Na dole widać przetwarzanie jednej tury: mowa, rozpoznawanie mowy w faster-whisper, rozumienie, menedżer dialogu, akcje, czyli RAG, katalog i sprawdzanie zgodności, a na końcu synteza mowy w Piperze z normalizacją tekstu. Po prawej zarządzanie turami: użytkownik zaczyna mówić przyciskiem albo spacją. Koniec wypowiedzi wyznacza kliknięcie albo ok. 1,2 sekundy ciszy wykrytej przez VAD, czyli detektor aktywności głosowej. Mówiącą Iskrę można przerwać, a wskaźnik zawsze pokazuje, czy system słucha. Gdy rozpoznawanie mowy zawodzi, użytkownik wybiera odpowiedź z przycisków na ekranie.

## Slajd 3 – Sześć faz i intencje globalne

Główna ścieżka rozmowy ma sześć faz: powitanie, zbieranie wymagań, podsumowanie, rekomendację, dopracowanie i zakończenie. Podczas zbierania wymagań pytamy o jeden brakujący slot na turę. Przed pierwszą rekomendacją jest jawne podsumowanie. Jeśli użytkownik coś w nim poprawi, wracamy do zbierania. Z dopracowania wracamy do rekomendacji, gdy zmienia się budżet albo użytkownik chce wymienić produkt.

Niezależnie od fazy działają intencje globalne: pytanie o wiedzę, pomoc, powtórz, cofnij, zacznij od nowa i zakończ. Pytanie poboczne odkłada bieżący wątek na stos. System odpowiada i wraca do przerwanego pytania.

Po prawej jest minimum potrzebne do rekomendacji: budżet, priorytety, ekosystem oraz typ lokalu lub metraż. Jeśli użytkownik chce wyniku wcześniej, dopytujemy tylko o to minimum, a resztę uzupełniamy wartościami domyślnymi i mówimy o tym na głos. Poza główną ścieżką jest jeszcze obsługa skargi. Pokażemy ją na osobnym slajdzie.

## Slajd 4 – 21 intencji: 11 dziedzinowych, 10 sterujących

Zdefiniowaliśmy 21 intencji. Jedenaście dotyczy dziedziny. W tabeli są najważniejsze: podanie wymagań, prośba o rekomendację, sprawdzenie zgodności, wyjaśnienie pojęcia, porównanie, zmiana wymagania, optymalizacja budżetu i zamiana produktu. Pozostałe trzy to rozpoczęcie od zera, szczegóły produktu i zgłoszenie skargi.

Dziesięć intencji steruje rozmową: potwierdzenie i zaprzeczenie, „nie wiem”, powtórz, pomoc, cofnij, zacznij od nowa, zakończ, pytanie spoza zakresu i prośba o konsultanta.

Intencje rozpoznaje model językowy z wymuszonym wyjściem JSON: intencja, sloty i pewność. Nie musimy trenować własnego klasyfikatora, a wynik i tak sprawdza kod. Przy niskiej pewności system dopytuje.

## Slajd 5 – Ramka wymagań i polityka potwierdzeń

Ramka ma dziesięć slotów. Cztery z nich są obowiązkowe i oznaczyliśmy je gwiazdką. Dla każdego slotu mamy gotowe pytanie i regułę walidacji, na przykład budżet musi mieścić się między stoma a pięćdziesięcioma tysiącami złotych. Dopytujemy w kolejności: budżet, priorytety, ekosystem, lokal. O sloty opcjonalne pytamy tylko wtedy, gdy wpływają na wynik.

Potwierdzenia mają trzy poziomy. Jawne stosujemy przy liczbach z rozpoznawania mowy, bo tam błędy są najczęstsze, oraz przy decyzjach nieodwracalnych, takich jak reset. Niejawne polega na tym, że system powtarza wartość w następnym pytaniu, więc użytkownik może ją od razu poprawić. Zbiorcze to podsumowanie przed pierwszą rekomendacją.

## Slajd 6 – Krótko, jedno pytanie, szczegóły na ekranie

Każda tura Iskry ma ten sam schemat: nawiązanie do tego, co powiedział użytkownik, potem treść, a na końcu jedno pytanie albo propozycja następnego kroku. Dzięki temu użytkownik wie, że teraz jego kolej.

Iskra to rzeczowa doradczyni. Mówi do użytkownika na „Ty” i używa form żeńskich, bo taki jest głos Pipera wybrany w ćwiczeniu drugim. Wypowiedź głosowa ma najwyżej dwa–trzy zdania, czyli ok. 35 słów, a na głos wymieniamy najwyżej trzy elementy. Ze słuchu nie da się zapamiętać więcej, dlatego pełna lista jest na ekranie. Liczby podajemy głosem w zaokrągleniu, a dokładne wartości pokazujemy na ekranie. Gdy czegoś nie ma w bazie, Iskra mówi to wprost zamiast zgadywać.

Po prawej widać normalizację tekstu przed syntezą. W ćwiczeniu drugim liczby i skróty wypadły w Piperze najsłabiej, więc kwoty, jednostki i nazwy standardów zamieniamy na słowa, zanim trafią do syntezatora.

## Slajd 7 – Wykryj, nazwij problem, daj wyjście

Obsługę błędów opieramy na jednej zasadzie: wykryj problem, nazwij go i daj użytkownikowi wyjście. Ciszę wykrywa VAD i Whisper. Za pierwszym razem prosimy o powtórzenie, a za drugim podpowiadamy, co powiedzieć, i pokazujemy przyciski z odpowiedziami. Przy niskiej pewności rozpoznania cytujemy, co usłyszeliśmy, i prosimy o potwierdzenie. Gdy nie rozumiemy intencji, reagujemy w trzech krokach: prośba o przeformułowanie, przykłady, a na końcu przyciski.

Dalej są sytuacje w samej dziedzinie: wartość poza zakresem, niejednoznaczna nazwa urządzenia, sprzeczne wymagania, brak informacji w bazie i pytania spoza tematu. Przy błędach technicznych system wysyła komunikat podtrzymujący i ponawia próbę. Jeśli zawiedzie synteza mowy, odpowiedź zostaje na ekranie. Ogólna zasada: o niejednoznaczność pytamy tylko wtedy, gdy odpowiedź zmienia rekomendację.

## Slajd 8 – Powrót klienta ze skargą

Osobno rozważyliśmy sytuację, w której klient wraca po zakupie i mówi, że polecony sprzęt nie działa. Porównaliśmy dwie strategie: od razu przekazać sprawę człowiekowi albo pozwolić asystentowi zdiagnozować problem. Wybraliśmy model hybrydowy.

Najpierw sprawdzamy bramki natychmiastowego przekazania. To wyróżnione wiersze tabeli: prośba o człowieka, zwrot lub reklamacja, zagrożenie bezpieczeństwa, powtórna skarga albo silne emocje. O bramkach decyduje kod, nie model językowy. Gdy któraś zachodzi, Iskra nie przekonuje, tylko przekazuje sprawę konsultantowi razem z podsumowaniem, żeby klient nie musiał niczego powtarzać.

Jeśli żadna bramka nie zachodzi, Iskra wczytuje poprzednią rekomendację i zadaje najwyżej trzy pytania. Reakcja zależy od przyczyny. Przy błędzie rekomendacji Iskra przyznaje się do niego i proponuje najtańszą poprawkę. Przy problemie z konfiguracją podaje instrukcję. Przy nowych wymaganiach przygotowuje nową rekomendację. Nową rekomendację proponujemy dopiero po ustaleniu przyczyny, a przycisk połączenia z konsultantem jest dostępny cały czas. Z tej sytuacji wynikły trzy nowe wymagania, F11–F13.

## Slajd 9 – Błąd rozpoznawania mowy i korekta kwoty

Przykładowy scenariusz to błąd rozpoznawania mowy. Iskra pyta o budżet, użytkownik mówi w hałasie „półtora tysiąca”, a rozpoznawanie mowy zwraca „pół tora tysiąca” z niską pewnością. Ponieważ to liczba, system zawsze potwierdza ją jawnie: „Usłyszałam tysiąc pięćset złotych. Czy dobrze?”.

Użytkownik poprawia: „Nie, dwa i pół”. Nie podaje jednostki, ale system wie, że pytał o budżet, więc rozumie to jako dwa tysiące pięćset złotych i znów potwierdza. Gdyby i to się nie udało, Iskra pokazałaby przyciski z kwotami do wyboru.

W raporcie jest dziewięć pełnych scenariuszy z adnotacjami intencji i slotów, w tym obie ścieżki skargi.

## Slajd 10 – Klikalny prototyp: makieta/index.html

Makieta to statyczna strona HTML, która działa offline w przeglądarce. Na górze jest wskaźnik stanu i pasek faz dialogu. W środku widać rozmowę: przy każdej wypowiedzi użytkownika zaznaczamy, czy pochodzi z transkrypcji, czy z przycisku, a wypowiedzi o niskiej pewności rozpoznania są wyróżnione. Pod rozmową są przyciski szybkich odpowiedzi i mikrofon.

Makieta nie ma prawdziwego rozpoznawania mowy. Dlatego obok mikrofonu pokazujemy kwestię, którą użytkownik mówi w scenariuszu, a kliknięcie odtwarza ją jak nagraną wypowiedź. Po prawej jest panel „Twoje wymagania”, czyli aktualny stan ramki, oraz rekomendacja ze zgodnością urządzeń i sumą w porównaniu z budżetem. Makieta odtwarza wszystkie dziewięć scenariuszy z raportu i czyta odpowiedzi głosem przeglądarki.

[Jeśli jest czas: krótki pokaz scenariusza 1 w przeglądarce.]

## Slajd 11 – Podsumowanie i etap III

Podsumowując: mamy model ramkowy z sześcioma fazami i inicjatywą mieszaną, 21 intencji, dziesięć slotów i trzy poziomy potwierdzeń. Zaprojektowaliśmy obsługę błędów, niejednoznaczności i skarg. Przygotowaliśmy dziewięć scenariuszy, które posłużą też jako zbiór testowy, oraz makietę.

W trzecim etapie zaimplementujemy menedżer dialogu i rozumienie wypowiedzi na modelu językowym, a scenariusze posłużą jako testy. Podłączymy faster-whisper i Pipera z normalizacją tekstu. Zbudujemy bazę wiedzy: ok. 50 produktów i dokumenty o standardach. Dodamy też zapis historii rekomendacji i symulowane przekazanie do konsultanta. Do decyzji zostaje wybór modelu językowego, w chmurze albo lokalnie, oraz kalibracja progów pewności.

Dziękujemy, chętnie odpowiemy na pytania.
