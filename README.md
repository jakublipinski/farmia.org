# farmia.org

Strona Farmii (siedlisko w Stękinach na Warmii). Statyczna strona w Jekyllu,
oparta na motywie Bootstrap „Touche” 3.1.0 (Bootstrap 5.3), hostowana na GitHub Pages.

## Uruchomienie lokalne

```sh
brew install ruby
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"   # Ruby 3.4 z Homebrew, nie systemowy 2.6
bundle config set --local path 'vendor/bundle'
bundle install
bundle exec jekyll serve --livereload              # http://127.0.0.1:4000/pl/
```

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
  Lockfile trzymamy zgodny z Ruby 3.4 z Homebrew; `bundle install` systemowym Rubym 2.6
  cofa nokogiri do starej wersji i rozjeżdża lockfile.
- **Zmiany wprowadzamy małymi krokami**, jedna rzecz na raz, z lokalnym buildem przed commitem.
