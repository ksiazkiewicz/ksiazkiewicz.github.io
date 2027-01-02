# ksiazkiewicz.com

## Nowy wpis
1. Wejdź do folderu `_posts` i kliknij **Add file > Create new file**.
2. Nazwij plik według wzoru `RRRR-MM-DD-nazwa.md`, na przykład `2028-01-01-filmy-2027.md`. Nazwę pisz bez polskich znaków i spacji. Powstanie z niej adres: ksiazkiewicz.com/filmy-2027/
3. Skopiuj zawartość pliku `szablon-wpisu.md` i podmień treść.
4. Kliknij **Commit changes**. Strona zaktualizuje się sama, zwykle w ciągu kilku minut.

## Poprawka we wpisie
Otwórz plik w `_posts`, kliknij ikonę ołówka, popraw i kliknij **Commit changes**.

## Wpis z listą seriali i plakatami
Dane są w folderze `_data`, na przykład `_data/seriale-2026.yml`. Żeby pokazać listę we wpisie, dodaj na jego początku linię `zestawienie: seriale-2026`. Ścieżki plakatów z TMDB są w `_data/plakaty.yml`.

## Zdjęcia
Wgraj plik do `assets/obrazy`, a we wpisie dodaj `![Opis](/assets/obrazy/plik.jpg)`.

## Tytuł strony
W pliku `_config.yml` wpisz go w linii `title: ""`.
