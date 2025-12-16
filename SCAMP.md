Oto szczegółowe, wierne historycznie podsumowanie projektu **SCAMP** oraz jego ewolucji w komputer IBM 5100, opracowane bezpośrednio na podstawie informacji technicznych i notatek inżynierskich.

---

#Historia i Geneza Projektu SCAMP#
1. Definicja i Cel Projektu **SCAMP** to akronim od **Special Computer APL Machine Portable**. Był to rewolucyjny projekt inżynieryjny IBM z wczesnych lat 70., którego celem było stworzenie „osobistego” komputera przenośnego, zdolnego do obsługi zaawansowanego języka programowania APL (A Programming Language). W tamtych czasach APL wymagał potężnych maszyn typu mainframe (jak System/360), więc pomysł zamknięcia takiej mocy obliczeniowej w „walizce” był radykalny.

SCAMP nie był produktem komercyjnym, lecz **demonstratorem technologii** (proof-of-concept), który miał udowodnić zarządowi IBM, że stworzenie przenośnego komputera jest technicznie wykonalne.

2. Wyzwania Inżynieryjne i "Szukanie Oszczędności"Dokumenty ujawniają fascynujące szczegóły dotyczące kompromisów, na jakie musieli iść inżynierowie (w tym wymieniany w notatkach Joe George), aby projekt się powiódł. Kluczowym wyzwaniem była miniaturyzacja i koszty.

* **Problem "Wspólnego Zegara" (Flickering):**
Jednym z najciekawszych technicznych smaczków wyciągniętych z dokumentacji jest wyjaśnienie zachowania ekranu. W prototypie SCAMP (i później w 5100) obraz na ekranie drgał lub zanikał w momencie uruchamiania napędu taśmowego.
* **Przyczyna:** Aby zaoszczędzić na kosztach komponentów, inżynierowie zdecydowali się na użycie **jednego wspólnego oscylatora kwarcowego** (zegara bazowego) zarówno dla układów wideo, jak i dla silnika napędu taśmowego.
* **Skutek:** Start silnika powodował zakłócenia w stabilności zegara, co bezpośrednio wpływało na układ generowania obrazu. Była to „genialna oszczędność kosztów” (jak to określono w dokumentach), ale kosztem komfortu wizualnego podczas operacji I/O.


* **Mechanizm "Cycle Stealing" (Kradzież Cykli):**
Ze względu na ograniczenia sprzętowe, zastosowano architekturę, w której kontroler wideo nie posiadał własnej pamięci ani niezależnego dostępu do szyny. Miał on jednak priorytet nad procesorem. Gdy układ wideo potrzebował danych do wyświetlenia znaku, „kradł” cykl procesorowi (zatrzymując go sygnałem HOLD), pobierał dane z głównej pamięci RAM i dopiero wtedy oddawał kontrolę. Sprawiało to, że wydajność komputera spadała w zależności od tego, co działo się na ekranie, ale pozwalało drastycznie uprościć budowę płyty głównej.

3. Architektura PALM i Ewolucja Pamięci Projekt SCAMP położył podwaliny pod unikalną architekturę procesora, która w dokumentach nazywana jest **PALM (Put All Logic in Microcode)**.

* **Brak Rejestrów Sprzętowych:** Zgodnie z analizą dokumentów, SCAMP (i jego następca 5100) nie posiadał typowych rejestrów wewnątrz procesora. Zastosowano topologię **Memory-to-Memory**. Rejestry (R0-R15) były jedynie zarezerwowanym obszarem w pierwszych 256 bajtach pamięci RAM. Procesor musiał nieustannie odwoływać się do pamięci operacyjnej, nawet aby wykonać proste dodawanie czy skok.
* **Adresowanie i "Address Mirroring":** Dokumentacja wspomina o wykorzystaniu „niepełnego dekodowania adresów”. Ponieważ procesor obsługiwał 16-bitową przestrzeń adresową (64KB), a fizycznej pamięci było mniej (np. 16KB w podstawowej wersji), inżynierowie sprawili, że te same komórki pamięci były widoczne pod różnymi adresami (np. $0000 i $8000). Ułatwiało to programowanie buforów wejścia/wyjścia bez konieczności stosowania skomplikowanej logiki zarządzania pamięcią.

4. Oprogramowanie i Emulacja SCAMP nie był „zwykłym” komputerem. Jego sercem (a później sercem IBM 5100) był mikrokod, który emulował inne architektury.

* Aby uruchomić język APL, SCAMP emulował podzbiór instrukcji wielkiego systemu **IBM System/360**.
* Aby uruchomić BASIC (w późniejszym modelu 5100), emulowano architekturę **System/3**.
Oznacza to, że SCAMP był w istocie mikrokodowanym emulatorem mainframe'a, zamkniętym w przenośnej obudowie.

5. Od SCAMP do IBM 5100 
Projekt SCAMP zakończył się sukcesem jako prototyp ("SCAMP I"), co doprowadziło do "uzbrojenia" projektu w formę komercyjną – **IBM 5100**, wydanego w 1975 roku.

* **Waga i Forma:** 
Mimo nazwy „przenośny”, urządzenie ważyło około 23-25 kg. Dokumenty inżynieryjne zwracają uwagę na solidność konstrukcji i konieczność stosowania precyzyjnej terminacji szyn (drabinki rezystorowe), aby uniknąć odbić sygnałów wewnątrz ciasno upakowanej obudowy.
* **Koszty:** Notatki inżynierskie zawierają zestawienia kosztów komponentów z lat 70., pokazując, jak drogim przedsięwzięciem była budowa takiej maszyny (ceny pamięci RAM były wówczas astronomiczne).

Podsumowanie Projekt SCAMP był technologicznym majstersztykiem swoich czasów. Inżynierowie IBM, tacy jak Paul Friedl (pomysłodawca) i Joe George (inżynier), musieli rozwiązać sprzeczne wymagania: przenieść moc obliczeniową mainframe'a do urządzenia przenośnego, zachowując akceptowalną cenę. Osiągnięto to dzięki nietypowym trikom inżynieryjnym (wspólne zegary, emulacja w mikrokodzie, pamięć zamiast rejestrów), które zostały szczegółowo opisane w analizowanych dokumentach.