Oto szczegółowe, techniczne podsumowanie tematu **Poziomy Przerwań (Interrupt Levels)** w architekturze IBM PALM (5100/5110/SCAMP), oparte na analizie dokumentacji technicznej.

---

Poziomy Przerwań (Interrupt Levels) w IBM PALMArchitektura IBM PALM implementuje unikalny, sprzętowy system obsługi przerwań, zaprojektowany z myślą o minimalizacji opóźnień (latency) przy jednoczesnym braku klasycznego stosu sprzętowego. System ten opiera się na mechanizmie **przełączania banków rejestrów** w pamięci RAM.

1. Sprzętowa Obsługa 4 Poziomów Procesor PALM obsługuje **4 priorytetowe poziomy przerwań**, oznaczone numerami od 0 do 3.
Każdy poziom stanowi odrębny kontekst wykonawczy. Procesor posiada wejścia sprzętowe (linie *Interrupt Request*), które aktywują odpowiedni poziom w zależności od zgłaszającego się urządzenia.

2. Mechanizm Przełączania Kontekstu (Banked Registers) W typowych procesorach (jak 8080 czy Z80), obsługa przerwania wymaga zapisania obecnego stanu rejestrów na stosie pamięci, co zajmuje wiele cykli zegara.
W PALM zastosowano rozwiązanie "zerowego narzutu czasowego":

* Ponieważ rejestry R0-R15 są mapowane w pamięci RAM, zmiana poziomu przerwania polega wyłącznie na zmianie **offsetu adresowego** generowanego przez jednostkę AGU (Address Generation Unit).
* Procesor nie musi niczego zapisywać. Po prostu zaczyna traktować inny fragment pamięci jako swoje rejestry bieżące.

3. Mapa Pamięci dla Poziomów (Low Core) Pierwsze 128 bajtów pamięci RAM (`0x0000` – `0x007F`) jest sztywno podzielone na cztery banki rejestrów, po 32 bajty każdy (16 rejestrów \times 2 bajty).

| Poziom (Level) | Rejestry | Zakres Adresów Fizycznych RAM | Typowe Przeznaczenie (IBM 5100) |
| --- | --- | --- | --- |
| **Level 0** | R0 – R15 | `0x0000` – `0x001F` | **Normal Operation:** Wykonywanie głównego programu (Interpreter APL/BASIC). |
| **Level 1** | R0' – R15' | `0x0020` – `0x003F` | **Keyboard / High Priority:** Obsługa skanowania klawiatury i krytycznych zdarzeń systemowych. |
| **Level 2** | R0'' – R15'' | `0x0040` – `0x005F` | **Tape / Printer / Disk:** Obsługa pamięci masowej i drukarki (wymaga precyzyjnego timingu). |
| **Level 3** | R0''' – R15''' | `0x0060` – `0x007F` | **Communications:** Obsługa portu szeregowego i adaptera komunikacyjnego. |

4. Priorytetyzacja System działa w trybie wywłaszczania (preemptive).

* Jeśli procesor wykonuje kod na **Poziomie 0** (program użytkownika) i nadejdzie zgłoszenie od napędu taśmowego (**Poziom 2**), procesor natychmiast zawiesza wykonywanie Poziomu 0.
* Przełącza się na rejestry z zakresu `0x0040-0x005F`.
* Wykonuje mikrokod obsługi taśmy.
* Po zakończeniu (instrukcja powrotu), wraca do Poziomu 0 dokładnie w to samo miejsce, bo rejestry Poziomu 0 (w `0x0000-0x001F`) pozostały nienaruszone.

5. Konsekwencje Inżynieryjne z analizy schematów wynika kilka istotnych szczegółów implementacyjnych:

* **Brak Instrukcji CLI/STI:** W przeciwieństwie do x86, sterowanie przerwaniami odbywa się często poprzez manipulację maskami w specyficznych rejestrach sprzętowych I/O, a nie tylko jedną instrukcją procesora.
* **Ochrona "Low Core":** Programiści i inżynierowie musieli uważać, aby pod żadnym pozorem nie używać pierwszych 128 bajtów pamięci RAM jako ogólnego bufora danych, ponieważ nadpisanie tego obszaru zniszczyłoby zawartość rejestrów innych poziomów przerwań (np. "zabijając" obsługę klawiatury).
* **Adresowanie Pośrednie:** Dzięki temu, że rejestry przerwań są w RAM, jeden poziom może (teoretycznie i przy odpowiednim adresowaniu) odczytać lub zmodyfikować rejestry innego poziomu, co było wykorzystywane w diagnostyce (DCP - Diagnostic Control Program) do podglądu stanu maszyny.

Podsumowanie System poziomów przerwań w IBM 5100 to rozwiązanie, które przenosi złożoność zarządzania procesami z oprogramowania (oszczędność cykli) na architekturę pamięci. Dzięki sztywnemu przypisaniu obszarów RAM do zadań sprzętowych (Klawiatura, Taśma, Program), komputer mógł responsywnie obsługiwać peryferia, mimo niskiej częstotliwości taktowania (ok. 1.9 MHz).