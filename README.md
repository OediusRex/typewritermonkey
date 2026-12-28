# typewritermonkey
Monkeys with typewriters, but for ComfyUI AI image/video/text diffusion models.
# Random English Words for ComfyUI

**Monkeys with typewriters, but for diffusion models.**

This custom node feeds your image or video model a random number of random English words. Run it as pure chaos and see what the model makes of it, or switch on a few structure options to nudge the noise towards something scene-like. No LLM is needed.

## Features

- Random word count between a minimum and a maximum (sliders, 1–200)
- About 234,000 words from Webster’s Second International dictionary, including plenty of strange ones
- Reproducible results from a seed
- Space or comma separated output
- Five optional structure toggles, all off by default
- Support for your own word list

## Installation

### 1. Add the node

Download `random_words_node.py` and place it directly in `ComfyUI/custom_nodes/`.

### 2. Install the dependencies

Use the same Python environment that runs ComfyUI.

Virtual environment or system install (activate the environment first):

```bash
pip install english-words nltk wordfreq
```

Windows portable build (run from the folder that contains `python_embeded`):

```bat
python_embeded\python.exe -m pip install english-words nltk wordfreq
```

### 3. Restart ComfyUI

The structure features use WordNet, which downloads automatically the first time it is needed. For an offline machine, fetch it in advance with the same Python:

```bash
python -m nltk.downloader wordnet
```

## Adding it to your graph

1. Double-click an empty spot on the canvas and search for **Random English Words** (category `utils/text`).
2. Drag the `text` output onto the `text` input of your **CLIP Text Encode** node, or whichever prompt node your model uses.
3. Optionally, connect `text` to a **Preview as Text** node so you can read each prompt.
4. Set the seed control to **randomize** for a new prompt on every run, or **fixed** to repeat one.

```
Random English Words ── text ──► CLIP Text Encode ──► Sampler
                     └─ text ──► Preview as Text
```

If your workflow has a prompt enhancer or rewriter, bypass it to give the model the raw words.

## Settings

| Setting | What it does |
|---|---|
| `min_words`, `max_words` | Range for the random word count. Set both to the same value for an exact count. |
| `separator` | Joins words with spaces or commas. |
| `use_templates` | Arranges words into phrases such as “a [adjective] [noun] with a [noun]”. |
| `use_commonness`, `commonness` | 0 leans rare, 1 leans everyday. |
| `use_categories` | Requests a number of animals, objects, places, colors and actions, up to the total word count. |
| `use_glue`, `glue_chance` | Inserts words such as “with”, “under” and “beside”. Ignored when templates are on. |
| `use_theme`, `theme_tightness` | Draws words related to a theme. Higher tightness means more themed words. |
| `theme_word` | Your theme. Leave blank for a random one. |
| `wordlist_path` | Path to your own UTF-8 text file, one word per line. |

Outputs are `text`, `word_count` and `theme`. Words added by templates and glue are not included in `word_count`.

## Example outputs

| Mode | Output |
|---|---|
| Pure chaos | proctorling perviously chickenheartedness invalidish psychologue nonacid recurvature precopy |
| Templates | a stopwatch demystifying above the middle, a requester candling above the tiptop, an unearned heedfulness |
| Commonness | pine nudge centric hectic ponder loyalist provider penicillin |

## Creative things to try

- **Chaos ladder:** keep the seeds fixed and turn on one feature at a time to see how the images change.
- **Telephone game:** generate an image, have a vision model describe it, and use that as the next prompt.
- **Survival of the weirdest:** keep your favorite results and combine their words into the next generation.
- **Forced style:** hold one style or character LoRA constant while the words vary.
- **Exquisite corpse:** use separate nodes for subject, setting and style, then join their outputs.

### Let an LLM interpret the chaos

Connect `text` to an LLM node with this system prompt:

```
You are a visual artist who turns random words into a single striking image.
Treat every word as a creative clue. Use obscure words by their real meaning;
if unsure, let the sound suggest a texture, mood or shape. Find one surprising
idea that connects them, and don’t just list them as objects. Describe the
subject, action, setting, composition, lighting, palette and style. Include no
text or lettering. Output only the prompt, in one paragraph of 80 to 150 words.
```

For video, ask for a single short shot with one main motion, one camera move and sound.

## Good to know

- Rare words may have little or no visual meaning to your model. That is part of the experiment.
- Themed runs can repeat words when few related words are available. Lower `theme_tightness` if this happens.
- Text encoders have length limits, so very long outputs may be cut off.
