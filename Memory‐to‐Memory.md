Oto szczegółowe, techniczne podsumowanie **Topologii „Memory-to-Memory”** w kontekście architektury IBM PALM (5100/5110/SCAMP), oparte na analizie przesłanych dokumentów.

---

Topologia "Memory-to-Memory" w IBM PALM Większość współczesnych procesorów (i wiele historycznych, jak Z80 czy 6502) działa w architekturze rejestrowej. Oznacza to, że dane z pamięci są ładowane do szybkich wewnętrznych rejestrów (np. Akumulatora), tam przetwarzane, a wynik jest odsyłany do pamięci.

Architektura PALM (użyta w IBM 5100 i SCAMP) jest to **maszyna bez rejestrów sprzętowych**.

1. Rejestry jako Adresy Pamięci W procesorze PALM nie ma fizycznych przerzutników krzemowych dla rejestrów ogólnego przeznaczenia. Zamiast tego, inżynierowie IBM „zmapowali” rejestry bezpośrednio na początek fizycznej pamięci operacyjnej (SRAM).

* **Obszar RWS (Read/Write Storage):** Pierwsze 256 bajtów pamięci RAM (adresy `0x0000` do `0x00FF`) pełni funkcję „pliku rejestrów”.
* **Wskaźnik Instrukcji (Program Counter):** Nawet licznik rozkazów (PC), który w innych procesorach jest świętością ukrytą głęboko w krzemie, tutaj jest po prostu parą bajtów w pamięci RAM (zazwyczaj w Rejestrze 0). Procesor musi go „odczytać” z pamięci, aby wiedzieć, skąd pobrać kolejną instrukcję.

2. Cykl Rozkazowy i Obciążenie MagistraliTa decyzja architektoniczna ma ogromne konsekwencje dla wydajności i sposobu działania magistrali systemowej. Każda, nawet najprostsza operacja, generuje lawinę ruchu na szynie danych.

Przykładowy cykl dodawania dwóch liczb (`ADD R1, R2`):

1. **Fetch (Pobranie):** Procesor odczytuje z RAM (z adresu R0) wartość licznika rozkazów.
2. **Read Opcode:** Procesor pobiera instrukcję z adresu wskazanego przez R0.
3. **Decode & Operand Fetch:** Procesor dekoduje, że ma dodać R1 do R2.
4. **Read Source:** Procesor wystawia na magistralę adres R2 (w RAM), odczytuje daną.
5. **Read Destination:** Procesor wystawia na magistralę adres R1 (w RAM), odczytuje daną.
6. **Execute:** ALU wykonuje dodawanie (jedyny moment, gdy dane są „wewnątrz” procesora).
7. **Write Back:** Wynik jest natychmiast odsyłany magistralą z powrotem pod adres R1 w RAM.

W typowym procesorze kroki 4, 5 i 7 odbywałyby się wewnątrz układu scalonego. W PALM wszystko to dzieje się na zewnętrznej magistrali.

3. Kontekstowość i Bankowanie (Interrupt Levels) Topologia Memory-to-Memory umożliwiła eleganckie rozwiązanie obsługi przerwań bez skomplikowanego sprzętu.

* Skoro rejestry to tylko obszar pamięci, to zmiana zestawu rejestrów (np. przy przerwaniu od klawiatury) polega jedynie na dodaniu stałej wartości (offsetu) do adresów generowanych przez procesor.
* **Poziom 0:** Rejestry R0-R15 → Adresy RAM `0x0000 - 0x001F`
* **Poziom 1:** Rejestry R0-R15 → Adresy RAM `0x0020 - 0x003F`
* Dzięki temu każdy poziom przerwań ma swoje „prywatne” rejestry w pamięci, a procesor nie musi tracić czasu na zrzucanie ich stanu na stos.

4. "Adres 0x0000" i Dziwne ZjawiskaDokumenty („rozne dane.odt”) wspominają o specyficznym zachowaniu adresu `0x0000`. W wielu systemach jest to adres wektora resetu. W PALM, ze względu na topologię Memory-to-Memory, komórka pod adresem 0 jest intensywnie używana jako element Rejestru 0 (część licznika rozkazów).
W notatkach inżynieryjnych repliki pojawia się ostrzeżenie: *"Konieczność ciągłego odczytu/zapisu adresu 0x0000 dla pobrania licznika rozkazów determinuje cykl rozkazowy"*. Oznacza to, że każda próba podglądu działania maszyny (np. analizatorem stanów logicznych) pokaże ciągłe „dobijanie się” do adresu zero.

Podsumowanie Topologia Memory-to-Memory w IBM PALM to kompromis podyktowany chęcią uproszczenia struktury wewnętrznej układu scalonego (koszt tranzystorów w 1973 r.) kosztem obciążenia magistrali pamięci. Sprawiło to, że procesor był wolniejszy niż mógłby być, ale znacznie tańszy w produkcji i bardziej elastyczny w obsłudze wielozadaniowości (przerwań) niż konkurencja z tamtych lat.