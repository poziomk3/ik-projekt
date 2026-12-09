# Etap 1 – Analiza problemu i określenie wymagań

**Projekt:** Głosowy doradca doboru sprzętu smart home (po polsku)
**Autorzy:** Karol Zając, Kacper Tomczyk
**Status:** wstępna wersja robocza – do uzgodnienia i zatwierdzenia

---

## 1. Koncepcja projektu

### 1.1 Problem
Rynek smart home jest rozdrobniony: wiele standardów komunikacji (Zigbee, Z-Wave, Matter/Thread, Wi-Fi, Bluetooth), wiele ekosystemów (Google Home, Apple Home, Amazon Alexa, Home Assistant, Tuya) i setki produktów o niejasnej kompatybilności. Początkujący użytkownik często kupuje urządzenia, które nie współpracują ze sobą lub z jego hubem, albo przepłaca za funkcje, których nie potrzebuje. Porównywanie produktów wymaga czytania wielu stron i poradników.

### 1.2 Cel interfejsu
Stworzenie **głosowego asystenta konwersacyjnego w języku polskim**, który w rozmowie:
1. zbiera wymagania użytkownika (typ i wielkość mieszkania, budżet, potrzeby, posiadane urządzenia i ekosystem),
2. dopytuje o brakujące informacje,
3. proponuje zestaw urządzeń wraz z uzasadnieniem,
4. weryfikuje zgodność (standard, hub, ekosystem) i wskazuje ryzyka,
5. odpowiada na pytania uzupełniające, opierając się na bazie wiedzy (RAG), a nie na „pamięci" modelu.

### 1.3 Komponenty techniczne (wymagane w poleceniu)
| Komponent | Rola w projekcie |
|---|---|
| **STT** (speech-to-text) | rozpoznawanie polskiej mowy użytkownika |
| **Moduł dialogowy (LLM)** | prowadzenie rozmowy, zarządzanie stanem wymagań, wywoływanie wyszukiwania |
| **RAG** | wyszukiwanie w bazie wiedzy o produktach, standardach i poradnikach |
| **TTS** (text-to-speech) | odczytywanie odpowiedzi polskim głosem |

Przepływ: `mowa → STT → dialog + RAG → odpowiedź tekstowa → TTS → mowa` (równolegle odpowiedź tekstowa widoczna w interfejsie).

---

## 2. Grupa docelowa i potrzeby

### 2.1 Grupy użytkowników
- **Początkujący** – osoby planujące pierwsze urządzenia smart home, bez wiedzy o standardach.
- **Osoby urządzające/remontujące mieszkanie** – chcą zaplanować instalację przed wykończeniem.
- **Średniozaawansowani** – mają część urządzeń i chcą rozbudować system bez problemów ze zgodnością.
- **Osoby starsze lub z ograniczeniami manualnymi** – dla nich interfejs głosowy jest szczególnie wygodny.

### 2.2 Potrzeby
- uzyskać konkretną rekomendację dopasowaną do budżetu i mieszkania,
- zrozumieć różnice między standardami w prostym języku,
- mieć pewność, że urządzenia będą ze sobą współpracować,
- obsługa po polsku, bez konieczności czytania zagranicznych poradników,
- możliwość prowadzenia rozmowy „na głos", bez klawiatury.

---

## 3. Analiza istniejących rozwiązań i technologii

> *Do uzupełnienia o dalszy research – poniżej stan na podstawie wstępnego przeglądu.*

### 3.1 Istniejące rozwiązania
- **Home Assistant Assist** – lokalny asystent głosowy sterujący domem (STT: Whisper, TTS: Piper). Służy do *sterowania* urządzeniami, nie do *doboru* sprzętu.
- **Asystenci producentów** (Google Assistant, Alexa, Siri) – sterowanie urządzeniami; brak niezależnego doradztwa zakupowego.
- **Poradniki, fora i porównywarki internetowe** – wiedza rozproszona, bez dialogu i personalizacji.
- **Badania:** w literaturze LLM+RAG w smart home dotyczy głównie sterowania i orkiestracji (np. HomeBench, prace o RAG+OSGi). Nie znaleziono rozwiązania doradzającego w doborze sprzętu – wskazuje to na lukę, którą projekt adresuje.

### 3.2 Technologie
| Obszar | Kandydaci | Uwagi |
|---|---|---|
| STT (pl) | Whisper (większe modele / polskie fine-tuny, np. whisper-small-pl), faster-whisper, ElevenLabs Scribe (chmura) | Whisper najlepszy wśród open-source dla polskiego; małe modele słabe |
| TTS (pl) | Piper (polskie głosy), alternatywy: Kokoro, Chatterbox, usługi chmurowe | jakość polskich głosów do sprawdzenia odsłuchowo |
| LLM | API chmurowe vs. model lokalny | do decyzji: jakość po polsku vs. koszt/prywatność |
| RAG | embeddingi wielojęzyczne + baza wektorowa (np. Chroma/FAISS) | wymagane wsparcie polskiego w modelu embeddingów |
| Interfejs | aplikacja webowa (np. Streamlit/Gradio/web) | nagrywanie z mikrofonu + odtwarzanie audio |

### 3.3 Baza wiedzy (do zebrania)
Karty katalogowe i opisy produktów, opisy standardów (Zigbee, Matter, Thread, Z-Wave, Wi-Fi), tabele kompatybilności hubów i ekosystemów, poradniki doboru, orientacyjne ceny. Źródła i licencja danych do ustalenia.

---

## 4. Zakres funkcjonalny

### 4.1 W zakresie (MVP)
- rozmowa głosowa i tekstowa po polsku,
- zbieranie wymagań w dialogu wieloturowym z dopytywaniem,
- rekomendacja zestawu urządzeń z uzasadnieniem i szacunkowym kosztem,
- sprawdzanie zgodności urządzeń/standardów/hubów,
- odpowiedzi na pytania o standardy i produkty z cytowaniem źródeł z bazy wiedzy,
- wyświetlanie transkrypcji i odpowiedzi tekstowej obok głosu.

### 4.2 Poza zakresem (opcjonalne rozszerzenia)
- sterowanie realnymi urządzeniami (integracja z Home Assistant),
- aktualne ceny i dostępność z internetu,
- zakup/zamówienie produktów,
- wiele języków.

---

## 5. Wymagania

### 5.1 Funkcjonalne
| ID | Wymaganie |
|---|---|
| F1 | System przyjmuje wypowiedzi głosowe w języku polskim i zamienia je na tekst (STT). |
| F2 | System odpowiada głosem po polsku (TTS) oraz tekstowo. |
| F3 | System prowadzi dialog wieloturowy i pamięta podane wymagania w trakcie sesji. |
| F4 | System dopytuje o brakujące informacje (budżet, metraż, ekosystem, standard). |
| F5 | System generuje rekomendację zestawu urządzeń z uzasadnieniem. |
| F6 | System weryfikuje zgodność wybranych urządzeń (standard, hub, ekosystem). |
| F7 | Odpowiedzi merytoryczne bazują na wyszukanych fragmentach bazy wiedzy (RAG) i wskazują źródło. |
| F8 | System informuje, gdy nie ma wiedzy, zamiast zgadywać. |
| F9 | Użytkownik może poprawić wcześniej podane wymagania i uzyskać zaktualizowaną rekomendację. |
| F10 | Użytkownik może przełączyć się na wprowadzanie tekstowe (np. gdy STT zawiedzie). |

### 5.2 Niefunkcjonalne
| ID | Wymaganie |
|---|---|
| N1 | Całość interakcji w języku polskim. |
| N2 | Akceptowalne opóźnienie odpowiedzi (cel: kilka sekund do rozpoczęcia odpowiedzi). |
| N3 | Odporność na błędy STT (potwierdzanie istotnych wartości, np. budżetu). |
| N4 | Rozszerzalność bazy wiedzy bez zmian w kodzie. |
| N5 | Prywatność: jasna informacja, które dane trafiają do usług zewnętrznych. |

---

## 6. Wstępna lista scenariuszy użycia

1. **Pierwszy zakup od zera** – „Chcę zacząć ze smart home w mieszkaniu 50 m², budżet 2000 zł." Asystent dopytuje o priorytety (oświetlenie, ogrzewanie, bezpieczeństwo) i proponuje zestaw startowy.
2. **Rozbudowa istniejącego systemu** – użytkownik ma hub/ekosystem i pyta, jakie czujniki lub żarówki będą zgodne.
3. **Sprawdzenie zgodności** – „Czy ten czujnik zadziała z moim hubem?"
4. **Porównanie standardów** – „Czym różni się Zigbee od Matter i co wybrać?"
5. **Optymalizacja budżetu** – „Zostało mi 500 zł, co dokupić najpierw?"
6. **Zmiana wymagań w trakcie** – użytkownik zmienia budżet lub ekosystem, asystent aktualizuje propozycję.
7. **Pytanie poza wiedzą systemu** – asystent przyznaje brak informacji i proponuje, co może zrobić.
8. **Błąd rozpoznawania mowy** – asystent prosi o potwierdzenie lub powtórzenie niejasnej wartości.

---

## 7. Otwarte kwestie do ustalenia
- Wybór LLM (chmura vs. lokalnie) i budżet na API.
- Zakres i źródła bazy wiedzy (ile produktów, skąd dane, licencja).
- Wybór modeli STT/TTS po testach jakości dla polskiego.
- Sposób oceny działania (np. zestaw pytań testowych, WER dla STT, trafność wyszukiwania RAG).
- Podział pracy między autorów i plan na 7 zajęć.
