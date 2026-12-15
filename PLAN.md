# SafeFrame – stan i plan

Stan na 15.12.2026 wieczorem. Spisane z kodu (`index.html`), z raportów testów z 15.12 (`przeglad-funkcji.md`, `przeglad-funkcji-2.md` w notatkach sesji „kurs-landingi”) i z własnego testu na żywej stronie.

SafeFrame sprawdza pionowy Short (9:16, 1080 × 1920) przed publikacją: czy napisy i nagłówek mieszczą się w ramce 250 / 340 / 90 px, czy bloki napisów są krótkie i czytelne, czy plansza końcowa stoi dość długo. Wynik to werdykt **Pass** albo **Needs fixes** i lista problemów z sekundą każdego.

Ważne: SafeFrame czyta tekst z pliku napisów (.srt, .vtt) i z nagłówka, który sam rysuje. Nie widzi tekstu wtopionego w film. Sprawdza więc napisy, **zanim** zostaną wtopione w film.

Praca na zaliczenie kursu Product Lab AI (poziom Freestyle). Termin: 16.12.2026, 23:59. Plan zaliczenia: `~/Kurs-ProductLab/ZALICZENIE.md`.

## Gdzie co jest

- Aplikacja: jeden plik `index.html`, fonty w `fonts/`, zdjęcie przykładu w `sample/`.
- Kopie starych wersji: `index_v1.html` … `index_v26.html`. Następna wolna: `index_v27.html`.
- Landing: `landing/index.html` (osobna strona marki).
- Repo: prywatne `HannaDab-design/safeframe` na GitHubie, gałąź `main`.
- Strona: https://safeframe-vert.vercel.app (każdy push na `main` ją aktualizuje). `.vercelignore` ukrywa `CLAUDE.md`, `PLAN.md`, `index_vN.html`, `test-napisy.srt`.
- Zasady wyglądu i wersji: `CLAUDE.md`. Reguły Hanny (ok. 80): `~/Kurs-ProductLab/REGULY-SHORTY.md`.
- Figma: plik „Kurs – SafeFrame”, strona `Design system v2 (06.12)`.

## Co aplikacja umie (sprawdzone)

### Ekran powitalny
- Pokazuje się, gdy nic nie jest wczytane, i po „New check”.
- „Start a check” i karta „Drop a vertical video” otwierają wybór filmu. Plik można też upuścić w dowolnym miejscu.
- „Try a sample Short” wczytuje przykład.
- Logo w aplikacji wraca na ten ekran i zostawia sprawdzenie. Przycisk mówi wtedy „Back to your check”.
- Na telefonie i poniżej 1024 px: jedna kolumna, bez karty upuszczania.

### Wczytanie
- Film MP4, MOV albo WebM. Obraz tylko przez kartę Background (w edycji) i w przykładzie.
- Napisy .srt albo .vtt: polskie znaki, CRLF i BOM, tagi `<v>` w VTT. Pusty albo zły plik: „No subtitles found in that file”, poprzednie napisy zostają.
- Nowy film zaczyna nowe sprawdzenie: znikają napisy, nagłówek, plansza i ptaszki z poprzedniego (commit `6e2431d`, sprawdzone na żywo 15.12). Napisy dodane przed pierwszym filmem zostają.
- Uszkodzony film: raport znika, komunikat „This browser cannot play that video” zostaje.
- Film, napisy, ustawienia i raport zostają po odświeżeniu (film w IndexedDB, reszta w localStorage). Za duży film: „Video is too large to keep after reload”.

### Sprawdzenie (Run check) – reguły automatyczne
| Grupa | Reguła | Problem w raporcie |
| --- | --- | --- |
| File | Film 9:16 | „Video is horizontal”, „Video is not 9:16” |
| File | Film co najmniej 1080 px szerokości | „Video resolution too low” |
| File | Żaden blok nie zaczyna się po końcu filmu | „Subtitle after the video ends” |
| Safe zones | Nagłówek w ramce 250 / 340 / 90 px | „Headline under top bar”, „Headline below safe frame”, „Headline too close to the edge” |
| Safe zones | Każdy blok napisów w ramce | „Subtitle outside safe frame” |
| Safe zones | Nagłówek nie zasłania napisów | „Headline covers subtitles” |
| Safe zones | Tekst 24 px lub większy (ustawiony rozmiar) | „Headline / Subtitles text too small” |
| Subtitles | Blok 3–8 słów | „Block too long”, „Block too short” |
| Subtitles | Blok do 3 linii | „Too many lines” |
| Subtitles | Są napisy | „No subtitles” (klik otwiera wybór pliku) |
| End card | Plansza 1,5 s lub dłużej (początek zaznacza użytkownik w Edit → Timing) | „End card too short” |

Informacje (szare, nie problemy): długość filmu, „Over 3 min: too long for YouTube Shorts”, „End card not marked”.

### Raport
- Werdykt Pass / Needs fixes, liczba problemów i zaliczonych reguł, długość filmu.
- Lista problemów w grupach. Klik: skok do sekundy, czerwona ramka i etykieta z liczbą na kadrze, zaznaczony wiersz. Na telefonie strona przewija się do kadru.
- Czerwone kropki problemów na osi czasu.
- Pasek u góry: „Covered: …” (tylko aplikacje, które zasłaniają tekst), „Outside safe frame” albo „Safe zones clear: YouTube, TikTok, Reels”.
- Przycisk główny: przy Pass „Open checklist”, w przykładzie „Load fixed version”, w innych przypadkach „Check again”.
- „Download report”: plik `safeframe-report.txt` z wynikiem, problemami, regułami, informacjami i checklistą.

### Przykład
- Zdjęcie gór, 24 s napisów, nagłówek „How I plan my week in 5 minutes”, plansza od 21,9 s.
- 3 celowe problemy: nagłówek za wysoko, blok z 11 słowami, blok z 4 liniami.
- „Load fixed version” wczytuje poprawione napisy i niższy nagłówek: Pass. Sprawdzone na żywo 15.12.

### Checklist
- „From the report”: 4 punkty Auto (ramka, 24 px, bloki 3–8 słów, plansza).
- „Check yourself”: 5 punktów (literówki, fakty, obejrzane na telefonie, licencja muzyki, pierwsze słowo nieucięte). Ptaszki zapamiętane.

### Rules („Short Standard”)
- 6 grup, 20 reguł: Safe zones, Subtitles, Opening, Pace, File, End card. Oznaczenie Auto (sprawdza SafeFrame) albo Manual (sprawdzasz Ty). 8 reguł Auto, 12 Manual.

### Strefy platform
- Nakładki YouTube Shorts, TikTok, Reels (pasek u góry, przyciski z prawej, opis na dole). Klik w wiersz pokazuje nakładkę i mówi, co jest zasłonięte.
- Strefy leżą poza ramką 250 / 340 / 90. Tekst w ramce jest więc czysty na każdej platformie. Liczby są orientacyjne (nie porównane ze zrzutami z telefonu).

### Edycja (zwinięte karty pod raportem)
- Background: zmiana filmu lub obrazu, dźwięk (klawisz M).
- Text: nagłówek, domyślnie wyłączony. Treść, font (też własny plik), rozmiar, grubość, kolor, wyróżnienie słów, wyrównanie, odstępy, tło, cień, obrys. Strzałki przesuwają zaznaczony nagłówek.
- Subtitles: plik napisów i ich styl (font, rozmiar, kolor, pozycja Y, szerokość, tło, cień, obrys).
- Animation: wejście nagłówka (przenikanie, wsunięcie, powiększenie), czas, opóźnienie, 5 krzywych.
- Timing: „End card starts at”.
- „Reset settings” (zostawia film i napisy).
- Na telefonie notka: „Editing text and animation works best on a computer.”

### Wygląd i inne
- Design system v2: ciemny granat i jasny ciepły, przełącznik słońce / księżyc, start według ustawień systemu. Fonty Geist (interfejs), JetBrains Mono (liczby), Space Grotesk (nazwa marki), wszystkie jako pliki.
- Klawisze: Spacja (odtwarzanie), L (pętla), M (dźwięk), Esc (odznacz).
- Telefon 375 px: kadr na całą szerokość, raport pod spodem, bez przewijania w bok.

## Czy to ma sens – ocena (15.12.2026)

**Pomysł się trzyma.** Teksty w aplikacji mówią to samo co kod: „Check your subtitles before you burn them in”, „reads text from the subtitle file, not from the picture”. Werdykt jest uczciwy: bez napisów nie ma Pass, uszkodzony plik czyści raport, film poziomy i za mały to problem.

**Największa luka: Pass dotyczy stylu napisów w SafeFrame, nie w montażu.** Ramkę, 24 px i liczbę linii aplikacja liczy dla napisów narysowanych w swoim stylu (karta Subtitles: rozmiar, pozycja Y, szerokość). Jeśli w CapCut albo Premiere napisy dostaną inny rozmiar lub pozycję, Pass przestaje być prawdą. Raport tego nie mówi. Propozycja: raport i „Export for editing” podają liczby stylu, które trzeba powtórzyć w montażu (rozmiar w px, dół bloku na y, szerokość, font).

**Niespójności (małe, ale widoczne):**
1. Checklist odhacza „Text inside safe frame” i „Text 24 px or larger”, gdy nie ma żadnego tekstu (sprawdzone: film bez napisów, „2 of 9”).
2. Grupa File nie ma punktu w Checklist.
3. Plansza: w Rules i Checklist reguła „Auto”, a nieoznaczona plansza to tylko szara informacja. Pass i Checklist mówią wtedy co innego. **Decyzja Hanny:** problem czy informacja.
4. Obraz: ekran powitalny przyjmuje tylko film, karta Background też obraz. Obraz nie ma sprawdzenia 9:16, a raport mówi „video 0:24”.
5. „Check again” przy własnym filmie nic nie robi (raport odświeża się sam).
6. „Headline under top bar”: chodzi o ramkę 250 px, nie o pasek platformy.
7. Rozmiar „24 px” jest w Rules w grupie Subtitles, a w raporcie w grupie Safe zones.
8. Manual w Rules i „Check yourself” w Checklist to dwie różne listy („First subtitle starts with the first word” kontra „First word not cut off”).
9. Czasy w raporcie są ucinane do pełnej sekundy (problem w 0:00,9 pokazuje „0:00”).
10. Karta Animation (wejście nagłówka) zostaje z czasów edytora. Audytowi nie pomaga, ale nie przeszkadza, bo jest schowana.

**Brakujące reguły z plików napisów** (już w planie): dwa bloki naraz, blok krótszy niż ok. 1 s, zepsuty blok pominięty bez słowa, film bez zapisanej długości (część WebM) wyłącza regułę „po końcu filmu”.

## Repo i strona – stan

- `main` lokalnie jest **2 commity przed GitHubem** (`bdc3cbe` i `42cdad7`, landing). Dlatego landingu nie ma na Vercelu (`/landing/` daje 404).
- Bez commita: font Geist i nowy opis „Video resolution too low” w `index.html`, zasady fontów w `CLAUDE.md`, poprawki nagłówka na landingu, pliki Geist, `index_v25.html` i `index_v26.html`.
- Poza repo (robocze): `przeglad-wizualny/`, `landing/figma-export/`, `test/`.
- Commit i push tylko za zgodą Hanny.

## Do zrobienia przed oddaniem (kolejność)

Punkty 2–4 zmieniają ten sam plik, więc po kolei, nie równolegle. Przed każdą zmianą kopia `index_vN.html`.

1. Commit i push zmian bez commita (po zgodzie Hanny). Sprawdzić landing na Vercelu.
2. Reguły z pliku napisów: „Blocks overlap”, „Block too short to read” (krócej niż ok. 1 s), „1 block skipped”.
3. Obraz: sprawdzenie 9:16 / 1080 × 1920 także dla obrazu.
4. „Export for editing” obok „Download report”: oczyszczony `.srt` i `safeframe.json` (napisy z czasami, styl napisów, nagłówek, plansza, wynik). Zdanie w aplikacji: „SafeFrame does not change your video. It checks it.” Dodać liczby stylu (patrz ocena wyżej).
5. Drobne: decyzja o planszy, komunikat po upuszczeniu PDF na ekranie powitalnym, „Check again”, WebM bez długości, Checklist bez tekstu, poprawki z przeglądu wizualnego (przed edycją `index.html` napisać do sesji „SafeFrame: wizualny przegląd”).
6. Pełny przebieg: przykład → Load fixed version → Pass, własny film + SRT, film bez SRT, telefon 375 px, konsola czysta.
7. Film 3–5 min i formularz Airtable (`ZALICZENIE.md`).

## Później (po zaliczeniu)

- Tempo czytania napisów (znaki na sekundę), kontrast napisu z tłem, pusta pierwsza klatka i okładka, cisza na starcie, głośność.
- Pomiar nagłówka w trakcie animacji (co 0,25 s).
- Wiele bloków w jednym wierszu raportu: rozwijana lista czasów.
- Własne limity reguł, raport do druku.
- Przytnij / dopasuj dla filmu poziomego.
- Strefy platform porównane ze zrzutami z telefonu.
- Z dawnego planu edytora (warstwy tekstu, animacje wyjścia, pisanie litera po literze, zapisane style, dwa podglądy): odłożone. To kierunek edytora, nie audytora.
- Ekran powitalny: puste miejsce pod treścią na wysokim ekranie (najpierw projekt w Figmie).

## Historia

- 04.11.2026: zadanie domowe z lekcji 1. Podgląd Shorta z animowanym tytułem, napisami i strefami platform.
- 06.12.2026: kierunek „audytor jakości”, design system v2, raport Pass / Needs fixes, Checklist, Rules.
- 15.12.2026: repo na GitHubie, Vercel, uczciwy werdykt, grupa File, przykład z „Load fixed version”, ekran powitalny, kolory granat / ciepły jasny, font Geist (bez commita).
