Welcome to the ibm SCAMP/5100/5110 wiki!



Temat / Zagadnienie | Opis (Oryginalny system IBM 5100/SCAMP)
-- | --
[Historia Projektu SCAMP](https://github.com/retrotruestory/ibm/wiki/SCAMP) | Informacje o prototypie "Special Computer APL Machine Portable" (SCAMP I), jego koncepcji jako komputera osobistego w walizce, wadze (~23 kg) i ewolucji w produkt IBM 5100.
[Architektura PALM](https://github.com/retrotruestory/ibm/wiki/PALM) | Szczegóły procesora "Put All Logic in Microcode". Unikalna konstrukcja sterowana mikrokodem, pełniąca rolę uniwersalnego kontrolera, a nie typowego CPU.
[Topologia "Memory-to-Memory"](https://github.com/retrotruestory/ibm/wiki/Memory%E2%80%90to%E2%80%90Memory) | Kluczowa cecha architektury: procesor nie posiadał własnych rejestrów wewnętrznych. Wszystkie operacje odbywały się bezpośrednio na pierwszych 256 bajtach pamięci RAM.
[Organizacja Rejestrów (R0-R15)](https://github.com/retrotruestory/ibm/wiki/R0%E2%80%90R15) | Mapowanie rejestrów procesora na adresy pamięci fizycznej (0x0000-0x00FF). Adresy te zmieniały się w zależności od aktywnego poziomu przerwania.
[Poziomy Przerwań (Interrupt Levels)](https://github.com/retrotruestory/ibm/wiki/Interrupt-Levels) | System obsługiwał 4 sprzętowe poziomy przerwań (0-3). Każdy poziom miał własny "bank" rejestrów w pamięci RAM, co pozwalało na szybkie przełączanie kontekstu bez stosu.
Logika Skoków Warunkowych | Specyficzna implementacja instrukcji skoku: modyfikatory instrukcji od 0x8 do 0xF powodowały skok, gdy warunek był fałszywy (tzw. "Jump on False").
Zestaw Instrukcji (ISA) | Lista oryginalnych instrukcji procesora PALM (m.in. MOVE, ADD, JUMP, GETB, PUTB) wraz z opisem ich działania na poziomie bitowym.
Instrukcja GETB (Opcode E) | Unikalna, dwufunkcyjna instrukcja: służyła do obsługi Wejścia/Wyjścia (gdy adres urządzenia ≠ 0) lub do operacji przesunięć bitowych/rotacji (gdy adres = 0).
Adresowanie I/O | Wykorzystanie techniki Memory-Mapped I/O. Urządzenia zewnętrzne (klawiatura, taśma) były dostępne pod sztywnymi adresami w przestrzeni pamięci (np. 0x00A0).
Emulacja Innych Architektur | IBM 5100 nie wykonywał BASICa/APL bezpośrednio. Uruchamiał emulatory dużych systemów (IBM System/3 dla BASIC, System/360 dla APL) napisane w mikrokodzie PALM.
Podział Pamięci ROS (ROM) | Rozróżnienie na "Executable ROS" (kod natywny procesora PALM, np. jądro, sterowniki) i "Non-Executable ROS" (dane interpretowane, np. kod APL).
Mechanizm "Cycle Stealing" | Sposób współdzielenia pamięci RAM między procesorem a kartą wideo. Układ wideo miał priorytet i mógł wstrzymać procesor, aby pobrać dane do wyświetlenia.
Obsługa Wyświetlacza | Organizacja pamięci wideo (VRAM) w głównej pamięci RAM. Przewijanie ekranu realizowane było programowo (kopiowanie pamięci) przez procesor, a nie sprzętowo.
System Plików i Taśma | Format zapisu danych na taśmach magnetycznych QIC (Quarter Inch Cartridge), struktura nagłówków plików (512 bajtów) oraz obsługa błędów (CRC).
Diagnostyka (DCP) | Wbudowany, ukryty program diagnostyczny (Diagnostic Control Program) pozwalający inżynierom na bezpośrednią kontrolę sprzętu i pamięci ("God Mode").
Klawiatura i Kody Skanowania | Sposób działania oryginalnej klawiatury, mapowanie klawiszy na specyficzne kody (np. obsługa znaków APL) oraz obsługa przerwań od klawiatury.
Matematyka i Arytmetyka | Sposób realizacji operacji zmiennoprzecinkowych i macierzowych. Wykorzystanie algorytmów (np. Hornera) i specyficznych instrukcji (Decimal Adjust) dla precyzji obliczeń.
Plany Rozwoju (SCAMP II/III) | Wzmianki o planowanych, ale niezrealizowanych w tej formie następcach, które miały wykorzystywać nowszy procesor GEM i dyski twarde.
Koszty Historyczne | Dane z lat 70. dotyczące kosztów produkcji poszczególnych modułów (np. klawiatury, pamięci) oraz szacowane ceny rynkowe urządzenia.
Zmienne Współdzielone (Shared Variables) | Mechanizm komunikacji między interpreterem APL a sprzętem, zastępujący tradycyjne instrukcje I/O w języku wysokiego poziomu.
[Magistrala Systemowa](https://github.com/retrotruestory/ibm/wiki/Data-BUS) | Opis oryginalnej 18-bitowej szyny danych (16 bitów danych + 2 bity parzystości) oraz sygnałów sterujących.
Parts | [Identification of parts based on numbers](https://github.com/retrotruestory/ibm/wiki/Identification-of-parts-based-on-numbers), Identification of parts based on historical records.

