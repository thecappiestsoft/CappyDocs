# CappyDocs

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyDocs na CappySoft.pl](https://cappysoft.pl/2026/12/26/cappydocs/)

Dokumenty do szkoły: referat, sprawozdanie, karta pracy, pismo. Otwierasz `index.html` albo jeden plik `dist/CappyDocs.html` i pracujesz bez instalacji, konta i internetu. Część serii CappyOffice.

**Aplikacja:** https://app.cappysoft.pl/CappyDocs/ · **Cały zbiór:** https://app.cappysoft.pl/CappyOffice/

## Co potrafi

- Style, 6 wyglądów całego dokumentu, listy, tabele ze scalaniem, obrazy z tekstem obok, wzory matematyczne, symbole.
- Przypisy dolne, lista źródeł, odwołania `[1]` albo (autor, rok), bibliografia, spis treści, numerowane podpisy i nagłówki – wszystko numeruje się samo.
- „Sprawdź pracę”: podwójne spacje, cudzysłowy, myślniki, pojedyncze litery na końcu wiersza, pomijane poziomy nagłówków, brak źródeł, opis obrazów, kontrast. Większość uwag ma przycisk poprawki.
- Konspekt z przenoszeniem rozdziałów, cel liczby słów, podział na strony widoczny podczas pisania, podgląd, PDF i druk.
- Odczyt i zapis DOCX (style, przypisy, źródła i równania zostają edytowalne), odczyt TXT, MD i HTML, wklejanie z Worda i Dokumentów Google, własny format `.cdocs`.
- Czytanie na głos wyłącznie głosami zainstalowanymi w komputerze.
- 4 wzory dokumentów, cztery układy ekranu, tryb jasny i ciemny, obsługa klawiaturą, polski i angielski, autozapis w przeglądarce.

## Czego nie ma

Śledzenia zmian, komentarzy, kolumn, plików ODT i starego DOC. Dokument ma jedne ustawienia strony. Po otwarciu DOCX aplikacja wypisuje, czego nie wczytała. Pisownię podkreśla przeglądarka.

## Testy

`python tools/test_przegladarka.py`, `python tools/test_uklady.py`, `python tools/test_docx.py` (potrzebne: Playwright i Edge, python-docx, pypdf, pypdfium2, lxml, LibreOffice). Plików DOCX **nie sprawdzono w prawdziwym programie Word** – tylko w LibreOffice i python-docx. Nie sprawdzono też czytnika ekranu ani czytania na głos ze słuchu.

Uwaga: LibreOffice przy ciemnym motywie Windows eksportuje wzory z DOCX do PDF białą czcionką. Dotyczy to także plików z innych programów.

Pliki wspólne z innymi aplikacjami (`uklady`, `rama`, `tekst`, `paczka`, `ikony`) zmienia się w folderze `CappyWspolne` i kopiuje skryptem.

## In English

Offline document editor for school: footnotes, sources and bibliography, table of contents, formulas, page preview and a checker that fixes common mistakes. Reads and writes DOCX. DOCX files were not tested in real Word.

Licencja / licence: MIT. © 2026 [CappySoft.pl](https://cappysoft.pl)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyDocs/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
