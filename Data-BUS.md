1. Szerokość szyny: 18 bitów

Oryginalna szyna danych (Data Bus) w IBM 5100 fizycznie składała się z 18 linii. Nie była to jednak standardowa szyna 18-bitowa w sensie przetwarzania liczb 18-bitowych, lecz 16-bitowa szyna danych z zabezpieczeniem.

Struktura słowa maszynowego wyglądała następująco:

    16 bitów danych: Podzielone na dwa bajty (Górny Bajt / Dolny Bajt).

    2 bity parzystości (Parity Bits): Każdy bajt posiadał własny, niezależny bit kontroli parzystości.

        1 bit parzystości dla górnego bajtu.

        1 bit parzystości dla dolnego bajtu.

2. Cel takiego rozwiązania

IBM 5100 był projektowany jako komputer inżynierski i naukowy (APL, statystyka), gdzie integralność danych była kluczowa. W tamtych czasach pamięci RAM bywały zawodne.

    Dzięki dwóm bitom parzystości system mógł natychmiast wykryć błąd odczytu z pamięci ("Memory Check") i zatrzymać maszynę, zamiast pozwolić na wykonywanie obliczeń na uszkodzonych danych.

    Jest to rozwiązanie zaczerpnięte z dużych maszyn mainframe IBM (seria System/370), które przeniesiono do tego komputera przenośnego.

3. Sygnały sterujące i "Cycle Stealing"

Wspomniałeś o sygnałach sterujących. Weryfikacja potwierdza, że są one nierozerwalnie związane z tą 18-bitową szyną ze względu na unikalny mechanizm Cycle Stealing (kradzieży cykli), o którym wspominają dokumenty:

    Karta wideo w IBM 5100 nie miała własnej pamięci. Korzystała z głównej pamięci RAM (przez tę właśnie 18-bitową szynę).

    Układ wideo miał wyższy priorytet niż procesor. Używając sygnałów sterujących, "zatrzymywał" procesor, przejmował kontrolę nad szyną, pobierał 18-bitowe słowo (znaki do wyświetlenia + parzystość) i oddawał sterowanie. Działo się to całkowicie sprzętowo, bez udziału oprogramowania.

Informacja ta pochodzi z oficjalnego dokumentu technicznego IBM zatytułowanego "IBM 5100 Portable Computer Design" (opublikowanego w styczniu 1977 roku).

W tym dokumencie (dostępnym m.in. w archiwach Bitsavers) znajduje się dokładny opis architektury, który w oryginale brzmi:

    "The microprocessor can fetch instructions from either executable ROM or read/write storage via a 16-bit (plus 2 bits of parity) data path."

    "The display also has a 16-bit (plus 2 bits of parity) data path from read/write storage to the display logic."

Dodatkowo, szczegółowe schematy potwierdzające fizyczne istnienie 18 linii na magistrali (oznaczanych jako Data Bus Bits 0-7, 8-15 oraz Parity High/Low) znajdują się w manualu serwisowym: IBM 5100 Maintenance Information Manual (numer publikacji SY31-0405).

Podsumowując, źródłami są:

    IBM 5100 Portable Computer Design (opis architektury i idei "16+2").

    IBM 5100 Maintenance Information Manual (schematy elektryczne i mapy sygnałów).