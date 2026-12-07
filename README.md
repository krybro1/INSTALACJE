# Nakładka INSTALACJE dla ZWCAD

Bezpłatna nakładka do ZWCAD do projektowania technologii instalacji wodnych i ściekowych: rurociągi z rzędnymi, armatura i kształtki z biblioteki, widoki z boku i przekroje, opisy, numeracja pozycji i zestawienia materiałów.

**Autor:** Krystian Broda (KB PROJEKT)

## Pobieranie

Najnowszy instalator jest w zakładce **[Releases](../../releases/latest)** – plik `INSTALACJE_v…_ZWCAD_instalator.exe`.

## Instalacja

1. Zamknij ZWCAD i uruchom instalator (uprawnienia administratora nie są potrzebne).
   Windows może pokazać ostrzeżenie „System Windows ochronił ten komputer” – instalator nie jest podpisany certyfikatem. Kliknij **Więcej informacji** → **Uruchom mimo to**.
2. Uruchom ZWCAD i przeciągnij plik `INSTALUJ.lsp` z folderu nakładki (domyślnie `C:\NAKŁADKI\INSTALACJE`) na okno rysunku. Robisz to tylko raz.
3. Na wstążce pojawi się karta **INSTALACJE**. Instrukcja: przycisk **Instrukcja** w panelu „O nakładce” albo polecenie `INST_INSTRUKCJA`.

## Co potrafi

- rury z automatycznymi kolanami i trójnikami (90° i 45°), piony, spadki, redukcje
- armatura i kształtki: stal nierdzewna, stal, żeliwo, PE; zmiana materiału elementu
- połączenia kołnierzowe różnych materiałów
- zakrywanie na rzucie (wyższe elementy zasłaniają niższe)
- widoki z boku na żywo i przekroje A–A z posadzką i ścianami
- numeracja pozycji, opisy z automatycznym rozmieszczaniem, tabela i zestawienie CSV
- schemat technologiczny z symbolami wg PN-EN ISO 10628-2
- własne urządzenia (pompy, zestawy) z króćcami

## Wymagania

ZWCAD 2018 lub nowszy, Windows. Opracowana i sprawdzana w ZWCAD; w innych programach CAD z obsługą LISP może działać, ale nie była testowana.

## Wsparcie

Nakładka jest bezpłatna. Dobrowolne wsparcie jej rozwoju jest mile widziane – wpłata nie daje dodatkowych funkcji:

- rachunek: **75 2490 0005 0000 4000 2291 6493**
- odbiorca: Krystian Broda
- tytuł: Darowizna – nakładka INSTALACJE

## Warunki użycia

Nakładkę wolno bezpłatnie używać, także w pracy zawodowej. Bez zgody autora nie wolno jej sprzedawać ani rozpowszechniać zmienionych wersji. Udostępniana bez gwarancji – za rozwiązania projektowe odpowiada projektant.

## Zgłaszanie błędów

Zakładka **Issues** – opisz, co robiłeś, i wklej linie z wiersza poleceń ZWCAD (najlepiej także plik z polecenia `INST_DIAG`).
