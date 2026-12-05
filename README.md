<!-- header:start -->
<h1 align="center">OpenDTP</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opendtp"><img src="docs/readme/icon.png" alt="OpenDTP" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Edytor tekstu i program do składu dla Windows – tekst w dowolnych kształtach z węzłów, opływanie, kolumny, wykresy, generowanie dokumentów przez AI i eksport do Worda i PDF.</strong><br>
  <em>A word processor and page layout program for Windows – text in any shape drawn with nodes, text wrapping, columns, charts, AI document generation and export to Word and PDF.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opendtp"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenDTP?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Tekst wpisany w gwiazdę i opływający jej kontur, karta Kształty tekstu" width="860">
</p>
<!-- header:end -->

Edytor tekstu i program do składu dokumentów dla Windows 10 i 11. Natywny program w Rust ze Slint i własnym silnikiem składu: tekst w dowolnych kształtach, opływanie, kolumny, wykresy, generowanie dokumentów przez AI i eksport 1:1 do Worda i PDF.

## Najważniejsze

- **Kształty tekstu** – rysujesz kontur węzłami (proste i krzywe) albo wybierasz gotowy kształt; tekst wypełnia jego wnętrze, a treść strony opływa go z ustawionym odstępem. Otwory w kształcie (np. pierścień) – tekst przeskakuje na drugą stronę.
- **Skład** – kolumny, łańcuchy ramek, inicjały, siatka bazowa, polskie sierotki, nagłówki i stopki z polami.
- **Obiekty** – obrazy (kontur z przezroczystości), kształty z gradientem i cieniem, wykresy z edytowalnymi danymi, tekst na ścieżce, operacje logiczne na kształtach, przyciąganie do marginesów i innych obiektów.
- **AI** – opisujesz dokument, a wybrany model (OpenRouter, OpenAI, Anthropic, Gemini, Mistral, Groq, DeepSeek, xAI, Ollama, własny serwer) pisze go i składa z formatowaniem.
- **Pisownia** – polski (SJP.PL) i angielski, na bieżąco, ze słownikiem użytkownika.
- **Pliki** – własny `.odtp`; eksport DOCX, ODT, RTF, PDF (z zakładkami i łączami), EPUB, HTML, Markdown, TXT, PNG; import DOCX, ODT, RTF, HTML, TXT, Markdown.
- **Recenzja i narzędzia** – śledzenie zmian, komentarze, porównywanie dokumentów, inspektor dokumentu, kontrola dostępności, cytowania i bibliografia (APA, MLA, Chicago, IEEE; import BibTeX i RIS), spis ilustracji, korespondencja seryjna i etykiety z CSV, sortowanie i sumy w tabelach.
- **Interfejs** – wstążka, paleta poleceń, motywy AMOLED / grafit / jasny, własny akcent, polski i angielski (kolejne języki to pliki `.po` w `lang/`).

## Instalacja

Program pobierzesz z [redzikowski.com](https://redzikowski.com): instalator (Program Files) albo wersja przenośna ZIP. Kolejne wersje program pobiera i instaluje sam.

## Budowa programu

| Moduł | Zawartość |
|---|---|
| `crates/base` | tłumaczenia, ścieżki, bezpieczny zapis plików, dziennik, wersja |
| `crates/doc` | model dokumentu, style, geometria kształtów, edycja |
| `crates/text` | czcionki, kształtowanie tekstu, dzielenie wyrazów, pisownia |
| `crates/format` | format `.odtp`, tekst i Markdown, WMF/EMF, biblioteka elementów |
| `crates/render` | silnik składu, rysowanie, renderer, preflight, szablony |
| `crates/io` | DOCX, ODT i RTF (import i eksport), PDF, EPUB, import HTML |
| `crates/ai` | generowanie dokumentów przez modele językowe |
| `crates/update` | aktualizacje |
| `crates/tools` | cytowania i bibliografia, korespondencja seryjna, etykiety, porównywanie, inspektor, dostępność, tabele |
| `crates/core` | wspólne wejście do wszystkich modułów dla interfejsu |
| `app` | interfejs (Slint) |

Bezpieczny zapis, dziennik awarii i narzędzia dokumentu powstały na wzór WordCraft i DesignCraft (ArtCraft, MIT/Apache-2.0).

## Budowanie

Wydania buduje GitHub Actions po wypchnięciu tagu `v*` (np. `v0.1.0`): instalator Inno Setup i wersja przenośna.

---

Pomysł i wykonanie: Adam Rędzikowski · [redzikowski.com](https://redzikowski.com) · [Postaw kawę](https://buycoffee.to/adamredzikowski) · [PayPal](https://paypal.me/AdamRedzikowski)

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/windows.png" alt="OpenDTP – Windows" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/opendtp">redzikowski.com/portfolio/opendtp</a></p>
<!-- posters:end -->
