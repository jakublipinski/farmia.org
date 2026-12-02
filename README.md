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
  (`_includes/price.html`). Cena za noc zależy od tego, która to noc pobytu (noce 1–2, 3–4,
  5 i kolejne), stąd po trzy wartości: `main_building`, `main_building2`, `main_building3` itd.
  Nie ma już cen sezonowych. Sauna i drewno są liczone za sztukę.
- `assets/css`, `assets/js` – gotowe bundle motywu (bez źródeł SCSS). `assets/img` – zdjęcia,
  galerie w podkatalogach (`barn`, `food`, …) opisanych w `_data/galleries.yml`, media pokoi w
  `rooms/<key>/` opisane w `_data/rooms.yml`.
- `index.html` – `/` przekierowuje na https://r.farmia.org/, który odsyła na `/pl/`.
  Ten sam serwis dostarcza kalendarz rezerwacji (`https://r.farmia.org/cal`) do FullCalendar
  w zakładce Oferta.

## Decyzje techniczne

- **Bootstrap zostaje.** Motyw Touche jest dostarczony jako skompilowane bundle CSS/JS, bez
  procesu budowania SCSS. Nowe elementy składamy z komponentów i klas utility Bootstrapa 5.3
  (motyw ma m.in. style akordeonu). Własny CSS tylko w ostateczności, w jednym małym pliku
  `assets/css/custom.css`, z komentarzem przy każdej regule, po co jest.
- **Strona jest dwujęzyczna (pl/en) i tak zostaje.** Każda nowa treść powstaje w obu językach
  naraz, w tym samym pliku `_data/*.yml` pod kluczami `pl` / `en`. Pracujemy po polsku,
  tłumaczenie angielskie proponowane równolegle.
- **Teksty wyłącznie w `_data`, nie w HTML.** Szablony w `_includes` są wspólne i czytają
  teksty przez `site.data.<plik>[page.lang]`.
- **Nowa strona = para plików `pl/<slug>.html` i `en/<slug>.html` z permalinkami
  `/pl/<slug>` i `/en/<slug>`.** Przełącznik języka w navbarze podmienia tylko prefiks
  `/pl/` ↔ `/en/`, więc slug musi być identyczny w obu wersjach. Linki w navbarze są
  względne (`href="gallery"`), co działa dzięki permalinkom bez końcowego ukośnika.
- **Gemfile.lock służy tylko lokalnemu buildowi.** GitHub Pages (tryb „Deploy from a branch”)
  ignoruje Gemfile i Gemfile.lock i buduje stronę przypiętym zestawem gemów z github-pages 231.
  Lockfile trzymamy zgodny z `ruby@3.4` z Homebrew; `bundle install` systemowym Rubym 2.6
  cofa nokogiri do starej wersji i rozjeżdża lockfile, a na Ruby 4 w ogóle nie przechodzi.
- **Oferta jest sekcją strony głównej, nie osobną podstroną.** HTML sekcji jest w
  `_includes/index.html`, teksty i ceny w `_data/offer.yml` (osobny plik, żeby nie mieszać ich
  z tekstami menu i powitania w `index.yml`). Pliki `pl/offer.html` i `en/offer.html` zostały
  tylko jako przekierowania (`redirect_to`) ze starych adresów na `/pl/#offer` i `/en/#offer`.
- **Formularz rezerwacji na stronie głównej stoi między cennikiem a kalendarzem.** Layout dokleja
  `contact_form.html` na końcu każdej strony, więc `pl/index.html` i `en/index.html` mają
  `no_contact_form: true`, a formularz jest włączany wprost w `_includes/index.html`. Include
  nadpisuje zmienną `c`, dlatego zaraz po nim jest ponowne `assign c`.
- **Formularz rezerwacji podpowiada termin.** Skrypt w `_includes/contact_form.html` pobiera
  rezerwacje z `https://r.farmia.org/cal` (ten sam adres co kalendarz) i wpisuje najbliższy wolny
  weekend, od piątku do niedzieli. Gdy kalendarz się nie wczyta, pola dat zostają puste.
- **Formularz rezerwacji jest też kalkulatorem ceny.** Skrypt w `_includes/contact_form.html`
  liczy szacunkową cenę z cen w `_data/offer.yml` (te same wartości co tabela cennika), więc
  ceny zmienia się tylko tam. Główny budynek jest zawsze w cenie; apartamenty, wyżywienie
  (goście × doby), sauna i drewno są doliczane według pól formularza. W wersji EN każda cena
  jednostkowa jest najpierw przeliczana na pełne euro, tak jak w tabeli. Teksty podsumowania są
  w `_data/contact_form.yml` (klucze `sum_*`; formy liczby mnogiej rozdzielone znakiem `|`).
- **Pokoje nazywamy kolorem, z kwiatem w nawiasie**, np. „Biały (Rumianek)”, bo tak mówią o nich
  goście i gospodarze. Katalogi z mediami pokoi mają angielskie nazwy kolorów:
  `assets/img/rooms/<white|orange|yellow|red|green|blue|purple>/`. Mapowanie: white = Rumianek
  (parter), orange = Nasturcja, yellow = Słonecznik, red = Mak, green = Mięta, blue = Chaber,
  purple = Bez. Pomieszczenia wspólne parteru: hallway (przedpokój), kitchen, salon (jadalnia i
  salon), sauna, massage. Przedpokój, kuchnia i salon to trzy osobne galerie, ale film z salonu
  przechodzi przez wszystkie trzy, więc każda zaczyna się od niego: medium w `_data/rooms.yml` może
  mieć pole `dir` wskazujące katalog innego pokoju, dzięki czemu plik nie jest kopiowany. Apartamenty na poddaszu domu: sunrise = Wschodni, sunset = Zachodni.
  Zdjęcia i filmy pokoju leżą razem w jego katalogu; filmy trafiają do gita już
  skompresowane (H.264, 30 kl./s, bez ścieżki dźwiękowej, bez metadanych), bo każda wersja
  zostaje w historii. Uwaga na slow motion z DJI: plik 24 kl./s o podejrzanie długim czasie to
  zwykle nagranie 60 kl./s odtwarzane w 24 (2,5× wolniej); sprawdzamy to porównując średnią
  różnicę między kolejnymi klatkami z normalnym filmem i przyspieszamy przy kodowaniu
  (`setpts=PTS/2.5`). Zdjęcia: JPEG, dłuższy bok 1922 px, jakość 82, progresywny, bez EXIF,
  nazwy `1.jpg`, `2.jpg`…; oryginały (HEIC, RAW) nie trafiają do repozytorium: po przetworzeniu
  usuwamy je (kopie źródłowe ma właściciel poza projektem).
- **Galerie obsługuje GLightbox** (CDN, przypięta wersja 3.3.0) zamiast bs5-lightbox, bo potrafi
  mieszać zdjęcia i filmy MP4 w jednej galerii. Filmy odtwarza przez Plyr 3.7.8 z cdn.plyr.io.
  Element galerii to `<a class="glightbox" data-gallery="…">`, bez `data-title`, bo galerie są
  bez podpisów. Lightbox jest skonfigurowany pod filmy pionowe 9:16 (`videosWidth: '50vh'`,
  `plyr.config.ratio: '9:16'`), bo GLightbox ignoruje szerokość per slajd przy resize i liczy
  wysokość z globalnej proporcji. Film poziomy wymagałby osobnej instancji GLightbox z innym
  selektorem. Skróty klawiszowe Plyr są wyłączone, żeby strzałki przełączały slajdy.
- **Mapki pokoi są interaktywne bez zmian w SVG.** Mapki z Google Slides zostają obrazkami; nad
  nimi szablon `_includes/room_map.html` nakłada przezroczyste, klikalne prostokąty pokoi z pozycjami
  w procentach, liczonymi ze współrzędnych prostokątów w SVG (viewBox 960x540). Bez przycisków
  i podpisów: kliknięcie pokoju otwiera galerię na cały ekran. Dane pokoi, współrzędne i lista
  mediów są w `_data/rooms.yml`.
- **Lewa część menu to kotwice do sekcji strony głównej**: Oferta (`#offer`), Cennik (`#pricing`),
  Rezerwuj (`#reservation`). Linki mają postać `/<lang>/#kotwica`, więc działają też z podstron.
  Identyfikatory siedzą w `_includes/index.html` (oferta, cennik) i `_includes/contact_form.html`
  (formularz). Podstrony Spotkania, Warsztaty i Pracowakacje oraz sekcja „Wybierz swoją Farmię”
  zostały usunięte; stare adresy (`/<lang>/meetings`, `workshops`, `workation`) przekierowują na
  stronę główną w tym samym języku przez `redirect_from` w `pl/index.html` i `en/index.html`.
  GitHub Pages nie potrafi zwrócić HTTP 301, więc jekyll-redirect-from generuje stronę z
  `meta refresh`, `rel=canonical` i `noindex`, którą wyszukiwarki traktują jak trwałe
  przekierowanie. Na telefonie rozwinięte menu zamyka się po
  kliknięciu linku (skrypt w layoucie), bo kotwica nie przeładowuje strony.
- **Napis „Farmia” w menu na desktopie jest pozycjonowany absolutnie** na środku kontenera
  (`position-absolute top-50 start-50 translate-middle`), a menu po bokach rozpycha `ms-lg-auto`.
  Dzięki temu napis jest na środku strony niezależnie od długości etykiet i języka. Wcześniej
  centrował się w wolnym miejscu między menu, a korygowały to twarde spacje w linku.
- **Strona Zdjęcia pokazuje pomieszczenia z `_data/rooms.yml`**, w sekcjach: parter i poddasze
  głównego budynku (pokoje w kolejności numerów z mapki) oraz apartamenty w domu (`floor: house`).
  To te same dane i te same galerie co na mapkach, więc zdjęcie dodaje się raz. Medium z polem `dir`
  (pożyczony film) jest tam pomijane, żeby film z salonu nie powtarzał się trzy razy. Dawne sekcje
  „Pokoje”, „Przestrzeń wspólna”, „SPA” i „Apartamenty” zniknęły, a ich zdjęcia trafiły do katalogów
  pokoi. Pozostałe sekcje (stodoła, obejście, jedzenie, remont, historia) nadal opisuje
  `_data/galleries.yml`. Kotwice: `#rooms`, `#attic`, `#apts` oraz klucz pokoju, np. `#sauna`.
  Kafelek filmu ma znak „play”
  (inline SVG pozycjonowany klasami Bootstrapa); na mapkach znaku nie ma.
- **Zmiany wprowadzamy małymi krokami**, jedna rzecz na raz, z lokalnym buildem przed commitem.
- **Nazwy pomieszczeń w listach pokoi są linkami do galerii.** W tekstach `_data/offer.yml` link ma
  postać `[Pokój Biały (Rumianek)](#){: .text-reset data-room-open="room-white-open"}` (składnia
  atrybutów kramdown); kliknięcie przekazuje ten sam skrypt co obszary na mapce. Styl: szary tekst
  jak reszta listy plus podkreślenie (`text-reset`), bez pomarańczowego koloru linków motywu.
  Podstrona Oferta używa tych samych klikalnych mapek, żeby linki miały tam cel.
- **Sekcja „Pytania i odpowiedzi” (`#faq`) jest na stronie głównej pod kalendarzem.** Treść trzyma
  `_data/faq.yml` (grupy pytań, osobno `pl` i `en`, w tej samej kolejności), a wyświetla ją
  `_includes/faq.html` jako akordeon Bootstrapa, osobny dla każdej grupy. Pytanie z pustą
  odpowiedzią (`a: ""`) nie jest wyświetlane, więc niedokończone odpowiedzi nie trafiają na stronę.
  Każde pytanie ma stałe `id` (wspólne dla `pl` i `en`); link do pytania to `/pl/#faq-<id>`, a skrypt
  w `faq.html` rozwija wskazaną odpowiedź. Nie zmieniamy `id` istniejących pytań.
  Linki do pytań z innych miejsc: formularz (`/{{ page.lang }}/#faq-booking`, pełny adres, bo formularz
  jest też na podstronach) i opis głównego budynku w `offer.yml` („19 miejsc do spania” → `#faq-capacity`).
  Odpowiedzi przechodzą przez `markdownify`, więc linki zapisujemy w Markdownie: `[tekst](#dates)`
  do sekcji strony głównej, `[tekst](contact)` do podstrony (adres względny, wspólny dla obu języków).
  Kwoty w odpowiedziach są wpisane ręcznie i nie pochodzą z `offer.yml` – po zmianie cennika trzeba
  je sprawdzić. Komentarze „DO POTWIERDZENIA” i „DO UZUPEŁNIENIA” w pliku oznaczają treści z dawnych
  maili (`faq_report.md`), których gospodarze jeszcze nie zatwierdzili.
- **Lewa część menu ma pięć kotwic:** `#offer`, `#pricing`, `#reservation`, `#dates` (kalendarz)
  i `#faq`. Na szerokości 992–1199 px odstępy między pozycjami są zmniejszone w `custom.css`,
  żeby ostatnia pozycja nie nachodziła na wyśrodkowane logo.
- **Formularz podpowiada, ale nie blokuje.** Nad wyliczeniem ceny (`#form-hints`) pojawiają się, w jasnopomarańczowych ramkach (`alert alert-primary`), uwagi do
  wpisanych danych: ponad 15 osób bez apartamentu, za mało apartamentów na daną liczbę osób, ponad 27
  osób, termin nachodzący na rezerwację z kalendarza, błędne daty. Teksty to klucze `hint_*`
  w `_data/contact_form.yml`, a liczby miejsc (15, 19, 4) są stałymi w skrypcie kalkulatora
  w `_includes/contact_form.html`. Podpowiedzi nie trafiają do wysyłanego zgłoszenia.
