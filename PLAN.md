# SafeFrame – stan i plan

Stan na 16.12.2026 (po poprawkach 0–7 i zmianach ekranu powitalnego). Spisane z kodu (`index.html`), z raportów testów z 15.12 (`przeglad-funkcji.md`, `przeglad-funkcji-2.md` w notatkach sesji „kurs-landingi”) i z własnego testu na żywej stronie.

SafeFrame sprawdza pionowy Short (9:16, 1080 × 1920) przed publikacją: czy napisy i nagłówek mieszczą się w ramce 250 / 340 / 90 px, czy bloki napisów są krótkie i czytelne, czy plansza końcowa stoi dość długo. Wynik to werdykt **Pass** albo **Needs fixes** i lista problemów z sekundą każdego.

Ważne: SafeFrame czyta tekst z pliku napisów (.srt, .vtt) i z nagłówka, który sam rysuje. Nie widzi tekstu wtopionego w film. Sprawdza więc napisy, **zanim** zostaną wtopione w film.

Praca na zaliczenie kursu Product Lab AI (poziom Freestyle). Termin: 16.12.2026, 23:59, przesunięty na 17.12.2026 (godzina do potwierdzenia). Plan zaliczenia: `~/Kurs-ProductLab/ZALICZENIE.md`.

## Gdzie co jest

- Aplikacja: jeden plik `index.html`, fonty w `fonts/`, zdjęcie przykładu w `sample/`.
- Kopie starych wersji: `index_v1.html` … `index_v50.html` (v50 zrobiła inna sesja przed v48 i v49). Następna wolna: `index_v51.html`.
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
- Logo (znak + „SafeFrame”) jest takie samo i w tym samym miejscu co na landingu: znak 15 × 24 w kolorze tekstu, Geist 600, pasek 64 px, 72 / 40 / 20 px od lewej (commit `bb47fc0`).
- Na telefonie i poniżej 1024 px: jedna kolumna, bez karty upuszczania.
- Nagłówek jak na landingu: Geist 500, 64 px, wysokość linii 1,04, odstęp liter −4,5% (było Space Grotesk 700). Telefon: 40 px (16.12).
- Stopka jak na landingu: „Safe zones for vertical Shorts.”, link „About SafeFrame” do landingu (`landing/`), „Made in the Product Lab AI course · 2026”. Logo w aplikacji dalej prowadzi do ekranu powitalnego, nie do landingu (decyzja Hanny 16.12).

### Wczytanie
- Film MP4, MOV albo WebM. Obraz tylko przez kartę Background (w edycji) i w przykładzie. Obraz z dysku ma to samo sprawdzenie 9:16 / 1080 × 1920 co film (przykład nie, bo jego zdjęcie 446 × 792 zastępuje film 1080 × 1920).
- Plik, którego SafeFrame nie czyta (np. PDF): komunikat „SafeFrame cannot read „…”. Use an MP4, MOV or WebM video, or an .srt or .vtt subtitle file.” Na ekranie powitalnym w miejscu notki pod przyciskami, w aplikacji na pasku u góry. Ekran się nie zmienia.
- WebM bez zapisanej długości (np. nagranie ekranu): SafeFrame sam odczytuje prawdziwą długość, więc reguła „po końcu filmu” działa.
- Napisy .srt albo .vtt: polskie znaki, CRLF i BOM, tagi `<v>` w VTT. Pusty albo zły plik: „No subtitles found in that file”, poprzednie napisy zostają. Blok z końcem przed początkiem albo z nieczytelnym czasem nie znika bez słowa: raport pokazuje „1 block skipped” z sekundą.
- Nowy film zaczyna nowe sprawdzenie: znikają napisy, nagłówek, plansza i ptaszki z poprzedniego (commit `6e2431d`, sprawdzone na żywo 15.12). Napisy dodane przed pierwszym filmem zostają.
- Uszkodzony film: raport znika, komunikat „This browser cannot play that video” zostaje.
- Film, napisy, ustawienia i raport zostają po odświeżeniu (film w IndexedDB, reszta w localStorage). Za duży film: „Video is too large to keep after reload”.

### Sprawdzenie (Run check) – reguły automatyczne
| Grupa | Reguła | Problem w raporcie |
| --- | --- | --- |
| File | Film lub obraz 9:16 | „Video / Image is horizontal”, „Video / Image is not 9:16” |
| File | Film lub obraz co najmniej 1080 px szerokości | „Video / Image resolution too low” |
| File | Żaden blok nie zaczyna się po końcu filmu | „Subtitle after the video ends” |
| Safe zones | Nagłówek w ramce 250 / 340 / 90 px | „Headline above safe frame”, „Headline below safe frame”, „Headline too close to the edge” |
| Safe zones | Każdy blok napisów w ramce | „Subtitle outside safe frame” |
| Safe zones | Nagłówek nie zasłania napisów | „Headline covers subtitles” |
| Safe zones | Tekst 24 px lub większy (ustawiony rozmiar) | „Headline / Subtitles text too small” |
| Subtitles | Blok 3–8 słów | „Block too long”, „Too few words” |
| Subtitles | Blok do 3 linii | „Too many lines” |
| Subtitles | Jeden blok naraz (z pliku) | „Blocks overlap” |
| Subtitles | Blok na ekranie 1 s lub dłużej (z pliku) | „On screen too briefly” |
| Subtitles | Są napisy | „No subtitles” (klik otwiera wybór pliku) |
| End card | Plansza 1,5 s lub dłużej (początek zaznacza użytkownik w Edit → Timing) | „End card too short” |

Informacje (szare, nie problemy): długość filmu, „Over 3 min: too long for YouTube Shorts”, „End card not marked” (decyzja Hanny 15.12: zostaje informacją), „N blocks skipped”.

Każdy problem ma jedno zdanie „jak poprawić”, np. „Move the headline down 45 px in Edit → Text.”, „Split it into two blocks of 3–8 words.”, „Export it again at 1080 × 1920.”. Liczby (px, s) są wyliczone z wyniku.

### Raport
- Werdykt Pass / Needs fixes, liczba problemów i zaliczonych reguł, długość („video 0:24” albo „image 0:12”). Przy Pass: „Ready for the checklist” (nie „Ready to post”, bo Pass to tylko reguły Auto). Pod werdyktem linia „Checked with subtitles in …, 52 px, bottom edge at y 1560, 800 px wide. Use the same in your editor.” (też w pobranym raporcie; bez napisów jej nie ma). Obraz nie ma własnej długości: liczy się koniec napisów, a bez napisów długości nie ma (16.12).
- Lista problemów w grupach, pod każdym podpowiedź „jak poprawić”. Klik: skok do sekundy, czerwona ramka i etykieta z liczbą na kadrze, zaznaczony wiersz. Na telefonie strona przewija się do kadru.
- Czerwone kropki problemów na osi czasu (podpowiedź z dziesiątą: „Block too long · 0:11.0”).
- Pasek u góry: „Covered: …” (tylko aplikacje, które zasłaniają tekst), „Outside safe frame” albo „Safe zones clear: YouTube, TikTok, Reels”. Bez napisów i bez nagłówka pasek jest pusty (nic nie zostało zmierzone).
- Przycisk główny: przy Pass „Open checklist”, w przykładzie „Load fixed version”, w innych przypadkach „Check again” (po kliknięciu na chwilę „Checked”, żeby było widać, że sprawdzenie poszło).
- Czasy problemów z dziesiątą częścią sekundy: „0:00.9”, nie „0:00”.
- „Download report”: plik `safeframe-report.txt` z wynikiem, problemami (z linią „Fix: …”), regułami, informacjami i checklistą.
- „Export for editing” (pod przyciskami wyniku): pobiera `safeframe.json` i oczyszczony `<napisy>-clean.srt` (bloki po kolei, nowe numery, bez tagów i bez pominiętych bloków). JSON: ramka i strefa 250 / 340 / 90, plik (nazwa, wymiary, długość), wynik (werdykt, problemy z podpowiedzią i sekundami, zaliczone, informacje), napisy z czasami, styl napisów z liczbami (font, grubość, rozmiar px, kolor, dół bloku y, szerokość, tło, cień, obrys), nagłówek z animacją, plansza. Pod przyciskiem zdanie „SafeFrame does not change your video. It checks it.” Film bez napisów: tylko JSON.

### Przykład
- Zdjęcie gór, 24 s napisów, nagłówek „How I plan my week in 5 minutes”, plansza od 21,9 s.
- 3 celowe problemy: nagłówek za wysoko, blok z 11 słowami, blok z 4 liniami.
- „Load fixed version” wczytuje poprawione napisy i niższy nagłówek: Pass. Sprawdzone na żywo 15.12.

### Checklist
- „From the report”: 6 punktów Auto: plik 9:16 / 1080 × 1920, ramka, 24 px, bloki 3–8 słów i do 3 linii, jeden blok naraz i 1 s+, plansza.
- Punkt Auto jest odhaczony tylko wtedy, gdy raport naprawdę go sprawdził i nie znalazł problemu. Film bez napisów: 0 of 11 (było 2 of 9). Bez oznaczonej planszy punkt „End card 1.5 s or longer” ma dopisek „Not marked” i odhaczasz go sama; po oznaczeniu planszy wraca do Auto.
- „Check yourself”: 5 punktów (literówki, fakty, obejrzane na telefonie, licencja muzyki, pierwsze słowo nieucięte). Ptaszki zapamiętane.

### Rules („Short Standard”)
- 6 grup, 23 reguły: Safe zones, Subtitles, Opening, Pace, File, End card. Oznaczenie Auto (sprawdza SafeFrame) albo Manual (sprawdzasz Ty). 11 reguł Auto, 12 Manual. Nowe 15.12: „One block on screen at a time”, „Each block on screen 1 s or longer”, „No blocks with a broken time” (od 16.12 to issue, było tylko info); plansza „(mark its start in Timing)”.

### Strefy platform
- Nakładki YouTube Shorts, TikTok, Reels (pasek u góry, przyciski z prawej, opis na dole). Klik w wiersz pokazuje nakładkę i mówi, co jest zasłonięte.
- Wąska strefa przycisków z prawej (90 px) ma etykietę jako mały poziomy znacznik u góry strefy, który wchodzi w kadr. Wcześniej napis był ucięty, a pionowy byłby nieczytelny (16.12).
- Strefy leżą poza ramką 250 / 340 / 90. Tekst w ramce jest więc czysty na każdej platformie. Liczby są orientacyjne (nie porównane ze zrzutami z telefonu).

### Edycja (zwinięte karty pod raportem)
- Background: zmiana filmu lub obrazu, dźwięk (klawisz M).
- Text: nagłówek, domyślnie wyłączony. Treść, font (też własny plik), rozmiar, grubość, kolor, wyróżnienie słów, wyrównanie, odstępy, tło, cień, obrys. Strzałki przesuwają zaznaczony nagłówek.
- Subtitles: plik napisów i ich styl (font, rozmiar, kolor, pozycja Y, szerokość, tło, cień, obrys).
- Animation: wejście nagłówka (przenikanie, wsunięcie, powiększenie), czas, opóźnienie, 5 krzywych.
- Timing: na górze „End card starts at”, pod nim grupa „Headline animation” (od 16.12).
- „Reset settings” (zostawia film i napisy).
- Na telefonie notka: „Editing text and animation works best on a computer.”

### Wygląd i inne
- Design system v2: ciemny granat i jasny ciepły, przełącznik słońce / księżyc, start według ustawień systemu. Fonty Geist (interfejs i nazwa w logo), JetBrains Mono (liczby), Space Grotesk (tylko jako font do wyboru dla nagłówka filmu), wszystkie jako pliki.
- Klawisze: Spacja (odtwarzanie), L (pętla), M (dźwięk), Esc (odznacz).
- Telefon 375 px: kadr na całą szerokość, raport pod spodem, bez przewijania w bok.

## Czy to ma sens – ocena (15.12.2026)

**Pomysł się trzyma.** Teksty w aplikacji mówią to samo co kod: „Check your subtitles before you burn them in”, „reads text from the subtitle file, not from the picture”. Werdykt jest uczciwy: bez napisów nie ma Pass, uszkodzony plik czyści raport, film poziomy i za mały to problem.

**Największa luka: Pass dotyczy stylu napisów w SafeFrame, nie w montażu.** (15.12: „Export for editing” podaje te liczby w `safeframe.json`; raport sam jeszcze tego nie mówi.) Ramkę, 24 px i liczbę linii aplikacja liczy dla napisów narysowanych w swoim stylu (karta Subtitles: rozmiar, pozycja Y, szerokość). Jeśli w CapCut albo Premiere napisy dostaną inny rozmiar lub pozycję, Pass przestaje być prawdą. Raport tego nie mówi. Propozycja: raport i „Export for editing” podają liczby stylu, które trzeba powtórzyć w montażu (rozmiar w px, dół bloku na y, szerokość, font).

**Niespójności (małe, ale widoczne):**
1. ~~Checklist odhacza punkty bez tekstu~~ – poprawione 15.12 (`b0c034c`).
2. ~~Grupa File nie ma punktu w Checklist~~ – poprawione 15.12 (`b0c034c`).
3. ~~Plansza Auto kontra szara informacja~~ – decyzja Hanny: informacja; Rules i Checklist mówią „once you mark it” (`b0c034c`).
4. ~~Obraz bez sprawdzenia 9:16~~ – poprawione 15.12 (`d8b2394`). Ekran powitalny nadal przyjmuje tylko film.
5. ~~„Check again” nic nie robi~~ – 16.12: przycisk na chwilę pokazuje „Checked”.
6. ~~„Headline under top bar”~~ – 16.12: „Headline above safe frame” (paski platform kończą się na 120–200 px, chodzi o ramkę 250 px).
7. Rozmiar „24 px” jest w Rules w grupie Subtitles, a w raporcie w grupie Safe zones.
8. Manual w Rules i „Check yourself” w Checklist to dwie różne listy („First subtitle starts with the first word” kontra „First word not cut off”).
9. ~~Czasy ucinane do pełnej sekundy~~ – 16.12: „0:00.9”.
10. Karta Animation (wejście nagłówka) zostaje z czasów edytora. Audytowi nie pomaga, ale nie przeszkadza, bo jest schowana.
11. ~~„Block too short” i „Block too short to read” brzmią prawie tak samo~~ – decyzja Hanny 15.12: „Too few words” i „On screen too briefly”.

**Uwagi z przeglądu 16.12 (sesja analizy), do decyzji później:** A – opis eksportu i JSON obiecują „copy in your editor” (lepiej „settings SafeFrame checked”); linia „Checked with: …” ze stylem napisów w raporcie; D – w JSON pole `direction` tylko przy wsunięciu z boku; E – podpowiedź przy „No subtitles”; F – eksport wyłączony bez napisów. Zrobione: B („Ready to check.”), C (długość obrazu), 16.12 też A (linia „Checked with”, opis eksportu „the settings SafeFrame checked”) i E (podpowiedź przy „No subtitles”). Zostały D i F.

**Analiza przed oddaniem (16.12):** pełna lista w notatkach sesji analizy (`side-session-notes/local_9266b5fd-…/analiza-2026-12-16.md`). Zrobione punkty 3–7: „Ready for the checklist”, „Checked with”, ekran powitalny mówi o pliku napisów („Text burned into the video is not checked.”), pusty pasek bez tekstu, „Headline above safe frame”. Zrobione też drobne 8–15: kropki na osi z dziesiątą („0:00.2”), karta „Check a Short” bez długości obrazu bez napisów (było „0:02” z animacji), „Info only, not an issue”, plansza „Visible 2.1 s, minimum 1.5 s”, pytanie przed zastąpieniem własnego pliku przykładem (ekran powitalny), „What gets checked” z 6 punktami, README z regułami czasu i zdaniem o stylu napisów, Rules: „23 rules from my Short Standard (about 80 rules from 10 published Shorts)”. Zrobione też 16 (plansza na górze karty Timing) i 17 (przykład: „video 0:24” i „Video format · 1080 × 1920 · 9:16 (sample)” w zaliczonych). Potem niezależny test na żywej stronie (`side-session-notes/local_c0f75ac5-…/test-niezalezny-2026-12-16.md`) i jego 5 poprawek: zły plik filmu nic nie kasuje (najpierw próba odczytu w ukrytym odtwarzaczu), uszkodzony czas w SRT (`00:00:xx,000`) jest pomijany, a nie zamieniany na 0:00, blok z uszkodzonym czasem to issue (Needs fixes), New check pyta przed usunięciem, za szeroki tekst (długie słowo) dostaje radę „Break long words or make the text smaller”. Ponowny test potwierdził 1–5; dwa drobiazgi z niego też poprawione („Block timing” nie zalicza się przy uszkodzonym bloku, „1 issue” w raporcie .txt). Zostało repo prywatne (prowadzący go nie otworzy) i uwagi „po zaliczeniu” z testu.

**Reguły z plików napisów:** dwa bloki naraz, blok krótszy niż 1 s i pominięty blok są zrobione 15.12 (`5e0cb96`). WebM bez długości: poprawione 16.12.

## Repo i strona – stan

- 15.12 wszystko wypchnięte: `da773b0` (Geist, PLAN, README), `bb47fc0` (logo), `edca206` (nagłówek landingu z Figmy), `5e0cb96` (reguły napisów), `d8b2394` (obraz), `b0c034c` (Checklist). `/landing/` działa na Vercelu.
- Poza repo (robocze): `przeglad-wizualny/`, `landing/figma-export/`, `test/`, `.claude/`.
- Commit i push tylko za zgodą Hanny.

## Do zrobienia przed oddaniem (kolejność)

Punkty 1–2 zmieniają ten sam plik, więc po kolei, nie równolegle. Przed każdą zmianą kopia `index_vN.html`.

Zrobione 15.12: commit i push, logo jak na landingu, reguły z pliku napisów, obraz 9:16, uczciwa Checklist, podpowiedź „jak poprawić” przy każdym problemie, nowe nazwy „Too few words” / „On screen too briefly”, „Export for editing”.

1. Drobne zrobione 16.12 (PDF, „Check again”, WebM bez długości, dziesiąte części sekundy). Zostały poprawki z przeglądu wizualnego (przed edycją `index.html` napisać do sesji „SafeFrame: wizualny przegląd”).
2. ~~Pełny przebieg~~ – zrobiony 16.12 na żywej stronie po commicie `98d59f3`: przykład → Load fixed version → Pass; `test/elevenlabs.mp4` bez napisów (2 problemy), z `test-napisy.srt` (3) i z `test/reguly-czasu.srt` (3 + 1 pominięty blok), wyniki zgodne z plikami; telefon 375 px ciemny i jasny, bez przewijania w bok; konsola czysta. Drobne do decyzji: kropki na osi czasu pokazują pełne sekundy („0:01”), raport dziesiąte („0:01.2”); bez napisów pasek u góry mówi „Safe zones clear”, choć werdykt to Needs fixes.
2a. Zrobione 16.12: czytelna etykieta wąskiej strefy, nagłówek i stopka ekranu powitalnego jak na landingu.
3. Film 3–5 min i formularz Airtable (`ZALICZENIE.md`).

## Później (po zaliczeniu)

- Tempo czytania napisów (znaki na sekundę), kontrast napisu z tłem, pusta pierwsza klatka i okładka, cisza na starcie, głośność.
- Pomiar nagłówka w trakcie animacji (co 0,25 s).
- Wiele bloków w jednym wierszu raportu: rozwijana lista czasów.
- Własne limity reguł, raport do druku.
- Przytnij / dopasuj dla filmu poziomego.
- Strefy platform porównane ze zrzutami z telefonu.
- Edytor: osobny plan niżej („Edytor – plan po zaliczeniu”).
- Ekran powitalny: puste miejsce pod treścią na wysokim ekranie (najpierw projekt w Figmie).

## Edytor – plan po zaliczeniu

Decyzja Hanny 16.12.2026: docelowo SafeFrame ma być edytorem, nie tylko audytorem. Przed zaliczeniem żadnych funkcji edytora.

### Pomysł

Sprawdzenie zostaje sercem aplikacji. Edytor poprawia to, co znalazło sprawdzenie. Tego nie ma CapCut ani Premiere: tam montujesz, ale nikt Ci nie mówi, co jest źle i w której sekundzie. Kolejność pracy: wczytaj → sprawdź → popraw jednym kliknięciem albo ręcznie → sprawdź jeszcze raz → pobierz.

### Co już jest

- Podgląd 9:16 z napisami i nagłówkiem, strefy platform, oś czasu.
- Styl tekstu: font (też własny plik), rozmiar, grubość, kolor, wyróżnienie słów, tło, cień, obrys.
- Wejście nagłówka: 4 rodzaje, czas, opóźnienie, 5 krzywych.
- Raport z sekundą każdego problemu i zdaniem „jak poprawić”.
- Export for editing: oczyszczony `.srt` i `safeframe.json` z liczbami stylu.

### Etapy (po kolei, każdy działa sam)

1. **Edycja napisów w aplikacji.** Lista bloków: zmiana tekstu, początku i końca, dodanie i usunięcie bloku, podział i złączenie. Klik w blok przewija film do jego sekundy. Raport liczy się od nowa po każdej zmianie. Pobierz poprawiony `.srt`. Bez pliku napisów: wpisz napisy od zera.
2. **Przyciski „Fix” w raporcie.** Przy problemie przycisk, który go poprawia:
   - „Block too long” → podział na dwa bloki po 3–8 słów;
   - „Too few words” → złączenie z następnym blokiem;
   - „Blocks overlap” → koniec bloku przed startem następnego;
   - „On screen too briefly” → dłuższy blok albo złączenie;
   - „Subtitle / Headline outside safe frame” → przesunięcie tekstu do ramki;
   - „Text too small” → 24 px;
   - „Subtitle after the video ends” → usunięcie albo przycięcie bloku.
   Każda poprawka da się cofnąć (Undo).
3. **Więcej tekstu i animacji.** Kilka warstw tekstu (hook, dopisek, CTA na planszy), animacja wyjścia, pisanie litera po literze, słowo po słowie jak w napisach na TikToku, zapisane style do ponownego użycia.
4. **Plansza końcowa w aplikacji.** Tekst i przycisk CTA na końcu filmu, długość od razu sprawdzana (1,5 s i więcej).
5. **Zapis filmu.** Film z wtopionymi napisami, nagłówkiem i animacją, 1080 × 1920, MP4.

### Co od czego zależy

- Etap 2 potrzebuje etapu 1: przyciski „Fix” zmieniają te same bloki, które edytuje lista.
- Etapy 3 i 4 nie zależą od 1–2, ale korzystają z cofania (Undo) z etapu 2.
- Etap 5 potrzebuje stylów i animacji z etapów 3–4, żeby było co wtopić.
- Przed etapem 1: podział `index.html` na mniejsze pliki (styl, sprawdzenie, edycja, raport). Jeden plik ma już prawie 4000 linii i każda zmiana jest ryzykowna.
- Każdy nowy ekran najpierw w Figmie (design system v2), potem w kodzie.

### Co jest trudne albo ryzykowne

- **Zapis filmu w przeglądarce (etap 5).** Najtrudniejszy etap. Nagrywanie obrazu z przeglądarki działa wolno i różnie w Chrome, Safari i Firefoxie. Dźwięk trzeba złożyć osobno. Możliwe drogi: nagrywanie podglądu (proste, gorsza jakość) albo biblioteka do kodowania wideo w przeglądarce (lepsza jakość, duży plik do pobrania). Najpierw mała próba na krótkim filmie, potem decyzja.
- **Dzielenie bloków (etap 2).** Gdzie przeciąć zdanie i jak podzielić czas, żeby brzmiało naturalnie. Zacząć od prostej zasady: po połowie słów, czas proporcjonalnie do liczby znaków. Użytkownik może potem poprawić ręcznie.
- **Zakres.** Edytor łatwo rozrasta się w drugiego CapCuta. Zasada: dodajemy tylko to, co naprawia problem z raportu albo reguły ze standardu Shortów (`REGULY-SHORTY.md`).
- **Telefon.** Edycja na telefonie jest dziś schowana. Lista bloków i przyciski „Fix” powinny działać na telefonie, zaawansowany styl i animacje mogą zostać na komputerze.
- **Duże filmy.** Dziś film jest zapisany w przeglądarce (IndexedDB). Przy zapisie filmu (etap 5) potrzeba więcej pamięci, długie filmy mogą nie przejść.

### Kiedy etap jest gotowy

- Działa na komputerze i telefonie, w trybie jasnym i ciemnym, konsola czysta.
- Raport liczy się od nowa po każdej zmianie, a werdykt dalej jest uczciwy.
- Wygląd zgodny z `CLAUDE.md` (kolory, przyciski, fonty).

## Historia

- 04.11.2026: zadanie domowe z lekcji 1. Podgląd Shorta z animowanym tytułem, napisami i strefami platform.
- 06.12.2026: kierunek „audytor jakości”, design system v2, raport Pass / Needs fixes, Checklist, Rules.
- 15.12.2026: repo na GitHubie, Vercel, uczciwy werdykt, grupa File, przykład z „Load fixed version”, ekran powitalny, kolory granat / ciepły jasny, font Geist.
- 15.12.2026 w nocy: logo jak na landingu, reguły czasu z pliku napisów, sprawdzenie obrazu, uczciwa Checklist, podpowiedzi „jak poprawić”, Export for editing.
- 16.12.2026: PDF i inne nieznane pliki, „Check again”, WebM bez długości, dziesiąte części sekundy, długość obrazu z napisów. Poziomy znacznik „Action buttons”, nagłówek i stopka ekranu powitalnego jak na landingu.
