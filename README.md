# kie-generate

Skill dla Claude Code do generowania grafik i wideo AI przez [Kie.ai](https://kie.ai).

- **Grafiki** (Nano Banana 3 domyślnie, na życzenie GPT Image 2.5 Sunburst, GPT Image 2.5 Flare, Nano Banana 2 / Nano Banana Pro) — generowanie od zera, edycja, kompozycja, usuwanie tła
- **Nano Banana 3 na gotowych grafikach** — zmiana jednego miejsca (maska), wycinanie obiektów do przezroczystych PNG, rozbicie na warstwy, powiększanie do 8K, grafika na podstawie filmu z YouTube, przezroczyste tło
- **Odzysk po przerwaniu** — `--task-file` zapisuje id zadania przed odpytywaniem, komenda `recover` ściąga gotowy wynik bez płacenia drugi raz
- **Wideo** (Kling 3.0 / Seedance 2.0 / Seedance 2.5 / MiniMax H3) — text-to-video, image-to-video z klatką początkową i końcową, seamless loopy

## Instalacja

Skopiuj folder `skills/kie-generate/` do katalogu `.claude/skills/` w swoim workspace:

```bash
cp -r skills/kie-generate ~/.claude/skills/
# lub do projektu:
cp -r skills/kie-generate .claude/skills/
```

## Konfiguracja

W Claude Code odpal:

```
skonfiguruj kie-generate
```

Claude przeprowadzi Cię przez onboarding — sprawdzi Pythona, zainstaluje zależności, poprosi o klucze API i zapyta o Twój brand.

### Klucze API (potrzebne podczas onboardingu)

- **Kie.ai** → [kie.ai](https://kie.ai) → Dashboard → API Keys. Doładuj konto (~$5, obrazek w Nano Banana 3 ≈ $0.02–0.09 zależnie od rozdzielczości). Wideo jest dużo droższe — klip 5 s w jakości standard ≈ 135 kredytów
- **ImgBB** → [imgbb.com](https://imgbb.com) + [api.imgbb.com](https://api.imgbb.com) → darmowy, bez karty. Potrzebny do trybów z obrazem wejściowym (`edit`, `compose`, `remove-bg`, `layers`, `segment`, `upscale`). Wideo go NIE wymaga (obrazy wejściowe idą przez magazyn kie.ai)

Klucze zapisują się w `.env` w root Twojego workspace'u.

## Użycie

Po konfiguracji — po prostu mów do Claude'a:

```
wygeneruj grafikę z napisem "Hello World" na ciemnym tle, format 16:9
```

```
usuń tło z tego obrazka
```

```
zmień datę na plakietce na 17 grudnia, resztę zostaw bez zmian
```

```
wytnij osobę z tego zdjęcia na przezroczyste tło
```

```
ożyw tę grafikę — 5 sekund, delikatny ruch, zapętlone
```

Pełna dokumentacja trybów i parametrów: [skills/kie-generate/SKILL.md](skills/kie-generate/SKILL.md)
Zasady promptowania: [skills/kie-generate/prompting-guide.md](skills/kie-generate/prompting-guide.md)

## Struktura

```
skills/kie-generate/
├── SKILL.md           # manifest skilla (czyta Claude)
├── ONBOARDING.md      # kroki konfiguracji (prowadzi Claude)
├── prompting-guide.md # zasady tworzenia promptów
├── brand-rules.md     # przykład — nadpisywany w onboardingu
├── scripts/
│   ├── env_loader.py  # loader .env
│   ├── kie_image.py   # CLI do grafik
│   └── kie_video.py   # CLI do wideo
└── tests/             # testy jednostkowe (python3 -m unittest discover -s tests)
```

## Wymagania

- Python 3.8+
- `requests` (onboarding zainstaluje)
- `ffmpeg` — opcjonalnie, tylko przy wideo (konwersja klatek zapisanych jako WebP z rozszerzeniem `.png`)
- Claude Code
