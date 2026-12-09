# Zasoby do RAG i bazy wiedzy

Projekt: głosowy doradca doboru sprzętu smart home (po polsku). Lista robocza – część informacji (licencje, formaty eksportu) **nie została zweryfikowana** i wymaga sprawdzenia przed użyciem.

## 1. Frameworki RAG

| Framework | Uwagi |
|---|---|
| **LlamaIndex** | najmniej kodu do działającego RAG nad własnymi danymi; proponowany na start |
| **LangChain + LangGraph** | lepszy do wieloetapowej orkiestracji dialogu; uwaga: stare tutoriale bywają nieaktualne (importy embeddingów przeniesione do osobnych pakietów) |
| **Haystack** | alternatywa, pipeline jako główny obiekt aplikacji |

Porównania:
- https://dev.to/jangwook_kim_e31e7291ad98/llamaindex-vs-langchain-vs-haystack-rag-framework-comparison-2026-29o9
- https://www.nutrient.io/blog/llamaindex-vs-langchain-vs-haystack/
- https://techsy.io/pl/blog/najlepszy-framework-rag-2026 (po polsku)

> Benchmark z dev.to o różnicy dokładności/latencji ma niejasną metodologię – nie traktować jako wiarygodnego.

## 2. Embeddingi (polski)

- **BGE-M3** – najlepiej udokumentowany model wielojęzyczny: https://arxiv.org/pdf/2504.03616
- **multilingual-e5** – druga opcja, brak bezpośredniego porównania z BGE-M3.
- Nie znaleziono benchmarku dla polskiego → zrobić własny test na ok. 30 polskich pytaniach.
- Polski RAG (generatory Bielik, PLLuM): https://aclanthology.org/2026.lrec-1.211/
- Wielojęzyczny RAG (ogólnie): https://arxiv.org/pdf/2407.01463

## 3. Źródła danych o urządzeniach

| Źródło | Zawartość | Link |
|---|---|---|
| Zigbee2MQTT | ok. 3,5 tys. urządzeń, 415 producentów; generowane z `zigbee-herdsman-converters` | https://www.zigbee2mqtt.io/supported-devices |
| blakadder Zigbee DB | ok. 2,7 tys. urządzeń; kompatybilność z ZHA, deCONZ, Z2M, Tasmota; repo MIT/EPL-2.0 | https://zigbee.blakadder.com/ |
| Matter Database | lista urządzeń Matter w JSON, open source | https://github.com/matterdatabase |
| mattercatalog.com | API + eksport CSV/JSON, ok. 3,5 tys. rekordów, 522 marki; zawiera też niezweryfikowane wpisy | https://mcpservers.org/servers/mattercatalog-com-developers |
| CSA (oficjalna baza Matter) | certyfikowane produkty; brak potwierdzonego eksportu zbiorczego | https://csa-iot.org/csa_product/my-end-product/ |
| NextPit – przegląd marek Matter | opis wsparcia po markach, materiał na poradniki | https://www.nextpit.com/best-products/matter-devices-brand-support-overview |

Dodatkowo (do zebrania ręcznie):
- dokumentacja standardów i hubów (Home Assistant, Matter, Zigbee),
- poradniki doboru sprzętu,
- polskie opisy i ceny ok. 50–100 popularnych produktów z polskich sklepów.

## 4. Powiązane badania (kontekst do raportu)

- AI-driven smart spaces – przegląd: https://arxiv.org/pdf/2412.14708
- HomeBench (LLM w smart home, RAG do skracania promptu): https://arxiv.org/pdf/2505.19628
- RAG + OSGi w smart home (Future Internet): https://www.mdpi.com/1999-5903/17/5/198
- Home Assistant – RAG w integracjach LLM: https://community.home-assistant.io/t/wth-would-we-not-add-rag-to-llm-integrations/806113
- Home Assistant – „So You Want to AI in Home Assistant": https://community.home-assistant.io/t/so-you-want-to-ai-in-home-assistant/1021777/7

## 5. STT / TTS (polski) – dla kompletu

- Jakość ASR dla polskiego (Whisper najlepszy wśród open-source, ElevenLabs Scribe najlepszy ogółem): https://arxiv.org/html/2603.02246v1
- whisper-small-pl (CT2): https://huggingface.co/Dymino/ct2_whisper-small_pl
- Polskie modele Piper: https://huggingface.co/WitoldG/polish_piper_models
- Whisper a język w Home Assistant: https://community.home-assistant.io/t/whisper-and-assist-language/691587

## 6. Proponowana architektura wiedzy

1. **Dane strukturalne (JSON)** – urządzenie, standard, kategoria, cena, kompatybilność; filtrowanie i sprawdzanie zgodności robi kod (pewność wyniku).
2. **Dokumenty tekstowe** – standardy i poradniki pocięte na fragmenty w bazie wektorowej (Chroma / FAISS).
3. **Hybryda** – LLM pyta bazę wektorową o wiedzę, a o zgodność pyta dane strukturalne.

## 7. Do sprawdzenia

- [ ] licencje i format eksportu: Zigbee2MQTT, mattercatalog, Matter Database
- [ ] czy da się pobrać dane z CSA hurtowo
- [ ] źródło polskich cen i opisów produktów
- [ ] test BGE-M3 vs multilingual-e5 na polskim zbiorze pytań
