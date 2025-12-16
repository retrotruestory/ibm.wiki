Oto obszerne i szczegółowe podsumowanie techniczne architektury **PALM**, opracowane na podstawie dostarczonych dokumentów inżynieryjnych.

---

#Architektura PALM (Put All Logic in Microcode)
1. Filozofia i Nazwa**PALM** to akronim od **Put All Logic in Microcode** (Umieść Całą Logikę w Mikrokodzie). Nazwa ta doskonale oddaje filozofię inżynierów IBM z początku lat 70. Zamiast tworzyć skomplikowany sprzętowo procesor z setkami bramek logicznych realizujących sztywne instrukcje, zdecydowano się na prosty, uniwersalny kontroler, którego "osobowość" i zestaw instrukcji są definiowane programowo (przez mikrokod zapisany w pamięci ROS).
W dokumentach technicznych (np. *Maintenance Information Manual*) układ ten często nie jest nawet nazywany procesorem (CPU), lecz **Kontrolerem (Controller)**, co podkreśla jego rolę jako zarządcy przepływu danych, a nie tylko jednostki obliczeniowej.

2. Topologia "Memory-to-Memory" (Bezrejestrowa) To najbardziej unikalna i szokująca dla współczesnych inżynierów cecha architektury PALM, wielokrotnie podkreślana w dokumentacji repliki (*IBM 5100 PALM in TTL*).

* **Brak Wewnętrznych Rejestrów:** Procesor PALM fizycznie **nie posiada** wewnątrz krzemu rejestrów ogólnego przeznaczenia (takich jak AX, BX w x86). Nie ma tam przerzutników przechowujących dane obliczeniowe.
* **Rejestry w Pamięci RAM:** Wszystkie operacje, które w klasycznym procesorze odbywają się na rejestrach, w PALM odbywają się bezpośrednio na pierwszych 256 bajtach pamięci operacyjnej (adresy `0x0000` – `0x00FF`).
* **Konsekwencje:** Każda "prosta" instrukcja (np. dodawanie) wymaga ciągłego odwoływania się do magistrali pamięci – najpierw, aby pobrać instrukcję, potem, aby pobrać dane z "rejestru" (czyli z RAM), i wreszcie, by zapisać wynik (znowu do RAM). Wymusza to bardzo specyficzny, gęsty ruch na magistrali danych.

3. Sprzętowe Poziomy Przerwań i Bankowanie Rejestrów System obsługuje **4 sprzętowe poziomy przerwań (Interrupt Levels)**, oznaczone jako 0, 1, 2, 3. Architektura wspiera szybkie przełączanie kontekstu bez konieczności mozolnego zapisywania stanu procesora na stosie.

* **Banki Rejestrów:** Ponieważ rejestry są w RAM, zmiana poziomu przerwania polega po prostu na zmianie "bazy" adresowej dla rejestrów.
* Poziom 0 używa adresów `0x0000` – `0x001F`.
* Poziom 1 używa adresów `0x0020` – `0x003F`.
* I tak dalej (offsety co `0x20`).


* Dzięki temu, gdy np. nastąpi przerwanie od klawiatury lub taśmy, procesor natychmiast "widzi" nowy, czysty zestaw rejestrów i może zacząć pracę bez ryzyka nadpisania danych programu głównego.

4. Specyfika Listy Rozkazów (ISA) i Anomalie w Dokumentacji *IBM 5100/5110/SCAMP* ujawnia kilka krytycznych detali (często błędnie opisanych w oficjalnych manualach z lat 70.), które są kluczowe dla zrozumienia działania maszyny:

* **Logika "Jump on False":** W przeciwieństwie do większości procesorów, gdzie skok następuje, gdy warunek jest spełniony (np. "Skocz, jeśli Zero"), PALM posiada instrukcje (modyfikatory `0x8` - `0xF`), które wykonują skok, gdy warunek jest **FAŁSZYWY**. Wymaga to w sprzęcie dodatkowej bramki XOR na ścieżce warunków.
* **Instrukcja GETB (Opcode E):** To "szwajcarski scyzoryk" tej architektury.
* Jeśli adres urządzenia jest różny od 0: służy do komunikacji I/O (np. odczyt klawiatury).
* Jeśli adres urządzenia to 0: zmienia swoje działanie na **operację logiczną na bitach** (przesunięcia, rotacje). Jest to dowód na ekstremalną optymalizację mikrokodu – oszczędzono jeden opcode, łącząc dwie funkcje w jednej instrukcji.



5. Emulacja jako Podstawa Działania PALM sam w sobie nie rozumie języka APL ani BASIC. Jest on jedynie silnikiem do uruchamiania **emulatorów**.

* Komputer IBM 5100 zawiera w pamięci ROM (ROS) napisane w mikrokodzie PALM emulatory innych, dużych architektur IBM.
* **APL** jest uruchamiany na emulowanym procesorze **System/360**.
* **BASIC** jest uruchamiany na emulowanym procesorze **System/3**.
Oznacza to, że użytkownik piszący program w APL na IBM 5100, w rzeczywistości komunikuje się z wirtualną maszyną mainframe'a, która jest symulowana przez mały procesor PALM, operujący bezpośrednio na pamięci RAM.

6. Mechanizm Cycle Stealing (Kradzież Cykli)Ze względu na rolę "kontrolera", procesor PALM jest podporządkowany systemowi wideo. Karta graficzna nie posiada własnej pamięci. Gdy musi wyświetlić znak, sprzętowo zatrzymuje procesor (sygnał `HOLD`), przejmuje kontrolę nad magistralą, pobiera dane z głównej pamięci RAM i oddaje kontrolę. Architektura PALM została zaprojektowana tak, aby być "przeźroczystą" na takie zatrzymania – stan procesora jest stabilny w każdym cyklu zegara.

Podsumowanie Historyczne Architektura PALM to przykład genialnego minimalizmu. W czasach, gdy tranzystory były drogie, inżynierowie IBM przenieśli złożoność ze sprzętu (hardware) do oprogramowania (mikrokod). Stworzyli procesor, który nie miał prawie nic "w środku" (brak rejestrów), a mimo to był w stanie udawać potężne maszyny obliczeniowe System/360, umożliwiając inżynierom i naukowcom posiadanie "własnego mainframe'a" na biurku.