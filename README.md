# Design skills

Zestaw skilli do pracy nad wyglądem produktu: od researchu i moodboardu, przez iteracje prototypów z właścicielem, po ruch, design system i Figmę.

Skille są niezależne od stacku i nie używają Reacta ani bibliotek do niego (Motion, `AnimatePresence` itd.). Przykłady kodu są w czystym CSS i Web Animations API, a tam, gdzie platforma nie ma odpowiednika (przejścia współdzielonych elementów, śledzenie wyjść), opisana jest technika (FLIP, trzymanie elementu do końca animacji wyjścia). Zostały: skrypty Node/Playwright/Python w `extract-design-md` i `visual-direction-research` (to narzędzia, nie framework UI) oraz Sonner/Vaul jako przykłady dobrze zaprojektowanych komponentów.

## Instalacja

Claude Code ładuje skille z `.claude/skills/` w projekcie albo z `~/.claude/skills/` (wszędzie). Skopiuj lub podlinkuj tam foldery z `skills/`, np.:

```bash
ln -s "$PWD/skills/design-iteration" ~/.claude/skills/design-iteration
```

## Skille

| Skill | Do czego |
|---|---|
| `visual-direction-research` | Research stron, moodboard HTML z kierunkami, pogłębienie wybranego |
| `extract-design-md` | Wyciąga styl z podanych stron do `DESIGN.md` z dowodami |
| `learn-taste` | Zamienia poprawki właściciela w reguły z uzasadnieniem |
| `animate` | Jedna animacja od zera: czy w ogóle, krzywa, czas, przerwanie, wyjście |
| `choreograph` | Kilka elementów w ruchu naraz: kolejność, nakładanie, stagger |
| `review-animations` | Recenzja kodu animacji (wysoka poprzeczka) |
| `emil-design-eng` | Detale i polish komponentów (hover, press, popover, przejścia) |
| `design-iteration` | Pętla z właścicielem: iteracje statycznych prototypów HTML, sprawdzenie zrzutami, zapis decyzji w `direction-notes.md` |
| `build-ui` | Tokeny, motywy, ruch, układ desktop/telefon - w dowolnym stacku |
| `build-figma-library` | Biblioteka tokenów i komponentów w Figmie |
| `document-design-system-components` | Dokumentacja komponentów dla designerów ze zrzutów |
| `poster-people-ui` | Konkretny styl: plakatowy UI + rysowane postacie (Gumroad + Work With Indies) |

Licencje (MIT): `EMIL-SKILLS-LICENSE` (animate, choreograph, review-animations, emil-design-eng), `SUPERHERO-SKILLS-LICENSE` (reszta z paczki Superhero Skills).

## Kolejność pracy

1. **Kierunek:** `visual-direction-research` (moodboard) i `extract-design-md` (`DESIGN.md` ze stron-wzorów).
2. **Iteracje:** `design-iteration` - patrz niżej.
3. **Ruch:** `animate`, `choreograph`, `emil-design-eng`, `review-animations`.
4. **Reguły:** `learn-taste` - poprawki właściciela trafiają do `DESIGN.md`.
5. **Do produktu:** `build-ui`, `build-figma-library`, `document-design-system-components`.

## Pętla iteracji (w skrócie; pełna wersja w `skills/design-iteration`)

1. Przeczytaj `direction-notes.md` - raz ustalone rzeczy nie wracają.
2. Nowy folder `prototypes/<data>-<temat>-vN/`: kilka wariantów w HTML + `index.html` do porównania.
3. Strony generuje `.work/build.py`, który importuje poprzednią iterację i zmienia tylko to, o co prosił właściciel.
4. `notes.md` - każda uwaga właściciela i co z nią zrobiono. `progress.md` - gdzie skończono, żeby dało się wznowić.
5. Przed pokazaniem: przeglądarka headless - zero błędów JS, zrzuty każdego stanu (ciemny/jasny, desktop/telefon) do `screens/`, obejrzane samemu.
6. Uwagi właściciela po rundzie -> nowa sekcja w `direction-notes.md`.

Zasady, które się sprawdziły: kolory pokazujemy na próbnikach, nie w hex; kolor wchodzi na końcu, na gotowym ekranie; logo marek i nazwy ustawień providerów bez zmian, zgodnie z zasadami marki.
