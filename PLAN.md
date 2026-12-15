# SafeFrame – stan i plan

Narzędzie do podglądu pionowych shortów 1080×1920: wideo albo obraz w tle, animowany tytuł, napisy z pliku SRT/VTT, strefy bezpieczne YouTube Shorts / TikTok / Reels z ostrzeżeniami.
Zadanie domowe z Product Lab AI, lekcja 1 (4.11.2026).

## 06.12.2026 – design system v2 (index.html, poprzednia: index_v8.html)
- Nowy wygląd z Figmy „Kurs – SafeFrame”, strona `Design system v2 (06.12)`: niebieski = akcja, czerwony = problemy, tryby jasny/ciemny, Space Grotesk + JetBrains Mono w `fonts/`.
- Audytor: Upload → Run check → raport Pass / Needs fixes z problemami w czasie, Checklist, Rules, „Try a sample Short”, „Download report”, widok na telefonie.
- Edycja została jako zwinięte karty „Edit the Short” pod raportem.
- Strefy YouTube/TikTok/Reels wyrównane do ramki 250/340/90 (poprzednia: index_v9.html).

## Co już jest (index.html = najnowsza wersja)
- Tło: obraz albo wideo (MP4, MOV, WebM), dźwięk domyślnie wyciszony (klawisz M).
- Tytuł: treść, font (też własny plik), rozmiar, grubość, kolor, wyróżnienie słów, wyrównanie, interlinia, odstęp liter, wielkie litery, szerokość pola, tło pod tekstem, cień, obrys.
- Animacja wejścia: przenikanie, wsunięcie z dołu / z boku, powiększenie. Czas, opóźnienie, 5 easingów z podglądem krzywej.
- Napisy z SRT/VTT, zsynchronizowane z wideo, z własnym stylem, cieniem i obrysem.
- Strefy bezpieczne: klikany wiersz platformy włącza nakładkę, status na platformę, spokojne ostrzeżenie (szary tekst + pomarańczowa kropka).
- Wygląd SafeFrame (czarne tło, karty, pigułki, limonka #E6F25C) – zapisany w CLAUDE.md.
- Wersje: index_v1 … index_vN (zasada w CLAUDE.md).

## Do zrobienia przy zadaniu domowym
- Post na #Rozmowy (społeczność kursu): co zbudowałam, co działa, co do poprawy. Zrzut z neutralnym filmem (np. góry z Pexels), bez materiałów z pracy. Wątek: zaczęłam od animacji tytułu, a wartość okazała się w podglądzie całego shorta ze strefami; część rzeczy pokrywa się z Figmą.

## Do poprawy / sprawdzenia
- Oś czasu: licznik i znacznik kiedyś się rozjeżdżały – sprawdzić.
- Przecinek vs kropka w liczbach (0,80 vs 1.00).
- Poziomy film (1920×1080) w pionowym kadrze: dodać „przytnij / dopasuj” i przesuwanie kadru.
- Strefy platform są orientacyjne – porównać ze zrzutem z telefonu.

## Kolejne wersje (w tej kolejności)
1. **Eksport ustawień do JSON** – most do skryptu, który składa shorty (najważniejsze).
2. **Kilka napisów (warstwy)** z kaskadą – lista warstw po lewej stronie kadru, jak w Figmie.
3. Animacje wyjścia, pisanie litera po literze.
4. Zapisane style (np. „tytuł serii CKEditor”), przełącznik ciemna / jasna.
5. Kierunek cienia (nie tylko w dół).
6. Dwa podglądy obok siebie (np. ciemna i jasna wersja).

### Gotowy prompt – warstwy (v2)
> Let me add more than one text layer. Show a list of layers on the left side of the frame, with "Add text", duplicate, delete and drag to reorder. Each layer has its own text settings, animation and timing. Selecting a layer on the frame or in the list shows its settings in the panel. On the timeline, show each layer as its own bar, so I can see when each one starts. Add a "Stagger" option: when I play, each next layer starts a set time after the previous one.

## Pomysł do sprawdzenia
Figma ma animacje (Smart Animate, nowsze narzędzia ruchu). Może projekt ruchu da się robić w Figmie i odczytać go do skryptu – wtedy SafeFrame zostaje głównie do podglądu stref i napisów.
