# farmia.org

Strona Farmii (siedlisko w Stękinach na Warmii). Statyczna strona w Jekyllu,
oparta na motywie Bootstrap „Touche” 3.1.0 (Bootstrap 5.3), hostowana na GitHub Pages.

## Uruchomienie lokalne

```sh
brew install ruby@3.4
export PATH="/opt/homebrew/opt/ruby@3.4/bin:$PATH"   # nie systemowy Ruby 2.6 ani Ruby 4 z `brew install ruby`
bundle config set --local path 'vendor/bundle'
bundle install
bundle exec jekyll serve --livereload                  # http://127.0.0.1:4000/pl/
```

Gem `github-pages` (także najnowszy, 232) wymaga Ruby poniżej 4.0, bo zależy od commonmarker 0.23.
Sam GitHub Pages buduje strony na Ruby 3.3, więc lokalnie trzymamy się wersjonowanej formuły `ruby@3.4`.

Sam build bez serwera: `bundle exec jekyll build` (wynik w `_site/`, ignorowany przez git).

## Struktura

- `_layouts/default.html` – wspólny layout: `<head>` (meta, Open Graph, Google Analytics,
  Facebook Pixel, GoatCounter), navbar z przełącznikiem języka, treść strony, formularz
  rezerwacji, mapa, stopka.
- `pl/*.html`, `en/*.html` – jedna strona na język. Każdy plik to tylko front matter
  (`lang`, `title`, `permalink`, `img`, `desc`) plus `{% include ... %}`.
- `_includes/*.html` – szablony sekcji, wspólne dla obu języków. `common.html` obsługuje
  strony Spotkania / Warsztaty / Pracowakacje, reszta ma własny include.
- `_data/*.yml` – wszystkie teksty strony, w jednym pliku pod kluczami `pl:` i `en:`.
  Ceny są w `_data/offer.yml` w PLN; wersja EN przelicza je na EUR kursem `eurpln`
  (`_includes/price.html`).
- `assets/css`, `assets/js` – gotowe bundle motywu (bez źródeł SCSS). `assets/img` – zdjęcia,
  galerie w podkatalogach (`rooms`, `barn`, `food`, …) opisanych w `_data/galleries.yml`.
- `index.html` – `/` przekierowuje na https://r.farmia.org/, który odsyła na `/pl/`.
  Ten sam serwis dostarcza kalendarz rezerwacji (`https://r.farmia.org/cal`) do FullCalendar
  w zakładce Oferta.

## Decyzje techniczne

- **Bootstrap zostaje.** Motyw Touche jest dostarczony jako skompilowane bundle CSS/JS, bez
  procesu budowania SCSS. Nowe elementy składamy z komponentów i klas utility Bootstrapa 5.3
  (motyw ma m.in. style akordeonu). Własny CSS tylko w ostateczności, w osobnym małym pliku.
- **Strona jest dwujęzyczna (pl/en) i tak zostaje.** Każda nowa treść powstaje w obu językach
  naraz, w tym samym pliku `_data/*.yml` pod kluczami `pl` / `en`. Pracujemy po polsku,
  tłumaczenie angielskie proponowane równolegle.
- **Teksty wyłącznie w `_data`, nie w HTML.** Szablony w `_includes` są wspólne i czytają
  teksty przez `site.data.<plik>[page.lang]`.
- **Nowa strona = para plików `pl/<slug>.html` i `en/<slug>.html` z permalinkami
  `/pl/<slug>` i `/en/<slug>`.** Przełącznik języka w navbarze podmienia tylko prefiks
  `/pl/` ↔ `/en/`, więc slug musi być identyczny w obu wersjach. Linki w navbarze są
  względne (`href="offer"`), co działa dzięki permalinkom bez końcowego ukośnika.
- **Gemfile.lock służy tylko lokalnemu buildowi.** GitHub Pages (tryb „Deploy from a branch”)
  ignoruje Gemfile i Gemfile.lock i buduje stronę przypiętym zestawem gemów z github-pages 231.
  Lockfile trzymamy zgodny z `ruby@3.4` z Homebrew; `bundle install` systemowym Rubym 2.6
  cofa nokogiri do starej wersji i rozjeżdża lockfile, a na Ruby 4 w ogóle nie przechodzi.
- **Strona główna ma własną kopię HTML sekcji Oferta.** Sekcja została skopiowana z
  `_includes/offer.html` do `_includes/index.html` (bez nagłówka hero), a nie włączona przez
  `include`, żeby można ją było rozwijać niezależnie od podstrony Oferta. Teksty nadal pochodzą
  z `_data/offer.yml`, więc dublowana jest tylko struktura HTML.
- **Zmiany wprowadzamy małymi krokami**, jedna rzecz na raz, z lokalnym buildem przed commitem.
