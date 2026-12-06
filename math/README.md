# Maths worksheets

Printable, themed maths worksheets, built and quality-gated for greyscale print by
the shared tooling in this directory. The Grade 5 sheets live in one folder per
textbook chapter; Grade 3 sheets live under `grade-3/worksheet/`, one folder per
topic.

| Folder | Worksheets | Chapter |
| --- | --- | --- |
| `chapter-1/` | Hyrule Math Quest | Place value, decimals, Roman numerals, properties |
| `chapter-2/` | Star Fox Math Mission, Star Fox Bonus Mission | Multiplication |
| `chapter-3/` | Hogwarts Division Review | Division |
| `chapter-4/` | Galaxy Number Theory | Number theory and fractions |
| `grade-3/worksheet/add-large-numbers/` | Pac-Man Addition Maze | Adding four 3-digit numbers |

**Hyrule Math Quest** is a pre-test: Roman numerals, place value to millions,
decimals to thousandths, rounding, comparing and ordering, the properties of
operations, and a five-addend word problem, plus an answer key on page four.

**Star Fox Math Mission** (4 pages) reviews the Chapter 2 test: factors and
properties, patterns with zeros, estimating, multiplying up to 3 digits by 3
digits, money, and a multi-step word problem. **Star Fox Bonus Mission** (3 pages)
covers the test's hardest items: the Distributive Property as a strategy,
choosing mental math or paper and pencil, multipliers ending in zeros, a 4-digit
by 3-digit product, and cents-only money. Each ends with an answer key.

**Hogwarts Division Review** (5 pages) reviews Chapter 3: division patterns,
divisibility rules, compatible-number estimates, order of operations, zeros in the
quotient, dividing money, and four Remainder Riddles where the student decides whether
the remainder means rounding up or down (one also asks for the leftover itself). Page 5
is the answer key, which cites the lesson for each question and lists the likely
wrong answers to watch for.

**Galaxy Number Theory** (7 pages) reviews Chapter 4 in the textbook's lesson order:
primes, composites and 1, factor trees and exponents, GCF of three numbers, factors
versus multiples, equivalent and benchmark fractions, lowest terms, LCM and LCD of
three numbers, fraction pictures and rounding to a whole number, improper fractions
and mixed numbers on a number line, comparing and ordering (with a bonus on finding
a fraction between two others), and counting pairs and outfits. Six student pages
carry color-in stars for scoring, numbered steps, tick-box self-checks and a break
point after page 4. Page 7 is the answer key: answer and "watch for" columns, the
lesson for each question, and a pacing note.

**Pac-Man Addition Maze** (Grade 3, 2 pages) is six problems adding four 3-digit
numbers in columns, ramping from no carrying to carries into the thousands, with
a worked example and a finish-line tracker. Page 2 is the answer key, broken down
column by column.

Python 3.14, managed with uv.

## Build

```sh
uv run worksheet build    # render the PDF
uv run worksheet audit    # run the quality gates
uv run worksheet check    # build, then audit
```

These default to chapter 1. `audit` and `check` exit non-zero when a gate
fails, so either can gate a commit. Shared options work on both sides of the
subcommand:

```sh
uv run worksheet audit --source other.html
uv run worksheet --source other.html audit
```

Chapters 2 to 4 build the same way, naming their files:

```sh
uv run worksheet build --source chapter-2/starfox-math-review.html \
                       --output chapter-2/StarFox-Math-Mission.pdf
uv run worksheet build --source chapter-2/starfox-bonus-mission.html \
                       --output chapter-2/StarFox-Bonus-Mission.pdf
uv run worksheet build --source chapter-3/hogwarts-math-review.html \
                       --output chapter-3/Hogwarts-Division-Review.pdf
uv run worksheet build --source chapter-4/galaxy-number-theory-review.html \
                       --output chapter-4/Mario-Galaxy-Number-Theory-Review.pdf
```

Chapter 4's banner photo is not in the repo. Put an image at
`chapter-4/mario-banner.jpg` before building; it is cropped to fit and printed in
greyscale. Both that file and the PDF built from it are git-ignored.

The Pac-Man sheet is generated: `generate.py` holds the problems, computes every
answer and carry, and writes the HTML. Edit the script, never the HTML, then:

```sh
uv run python grade-3/worksheet/add-large-numbers/generate.py
uv run worksheet build --source grade-3/worksheet/add-large-numbers/pacman-addition-maze.html \
                       --output grade-3/worksheet/add-large-numbers/PacMan-Addition-Maze.pdf
```

The audit gates are not wired to it: like chapters 2 to 4, it would fail chapter 1's
content and page-count checks. Its answer key cannot drift from its problems,
because both are produced from the same numbers by the same run.

### What the gates cover for chapters 2 to 4

The print gates (tokens, binding, contrast, artwork) apply to any worksheet and
pass for both Star Fox sheets and the Hogwarts sheet. The correctness gates do not
yet: `content.py` derives chapter 1's answers only, so auditing a chapter 2 or 3
sheet reports every Hyrule given and answer as missing, and the page-count gate
expects chapter 1's four pages (the Star Fox bonus sheet has three, the Hogwarts
sheet five). The Star Fox and Hogwarts answer keys were checked against computed
values when written, and nothing re-checks them after an edit. Bringing them under
the gates means per-worksheet content and page counts.

Chapter 4 passes the token, contrast and artwork gates. The binding gate reports
seven rules whose `spec.py` model is chapter 1's styling (green table cells and
cards, the quest wash, the old key box). Chapter 4 deliberately prints given
numbers in ink and keeps green for answer spaces, so those bindings do not apply
to it. Its key was checked by hand against the questions when written.

## Why the gates exist

### Correctness

A wrong answer key is the worst thing this project could ship, so no answer is
typed. `content.py` holds each question's own numbers, and every answer is
*derived* from them: Roman numerals by algorithm, rounding by `Decimal` with
half-up (schools teach half-up; Python's default would round 2.5 to 2), number
names by a speller, comparisons by comparing.

Two gates then bind that model to the document, in both directions:

- **givens** — every number a question is built from must appear in the printed
  question.
- **answers** — every derived answer must appear in the printed key.

One direction alone is not enough. Checking answers only, a change to an
ingredient weight in the HTML leaves the derived total self-consistent and the
key still passing, while the printed question has moved underneath it. That gap
was real and is why the givens gate exists.

The property equations get the same treatment: `shown` is built from the same
operands the truth test uses, so the printed equation and the verified equation
cannot disagree, and `holds` proves each one is actually true.

### Print legibility

The worksheet gets printed in greyscale. A luminance-based greyscale conversion
preserves relative luminance, and WCAG contrast is defined purely in terms of
relative luminance, so a colour pair that clears its WCAG threshold also clears
it on a monochrome laser. The contrast gate therefore proves greyscale
legibility without simulating a printer.

- **tokens** — every colour and font size in a rule must go through a design
  token. This is what stops the palette drifting back to the 33 one-off hexes
  it started with.
- **binding** — each check names the CSS rule it models, and that rule must
  still declare that token. Without this the contract is only a *model* of the
  document: restyle `.ask` to a different token and the check would keep
  asserting a pairing that no longer exists.
- **contrast** — text pairs need 4.5:1, UI graphics 3:1.
- **artwork** — an outlined shape passes on *either* its fill or its stroke.
  Demanding both fails correct artwork: gold on cream cannot reach 3:1 at any
  value, yet a dark outline makes the shape perfectly legible. The shield crest
  is the mirror case, passing on fill while its outline disappears into the
  blue. Getting this backwards produces a false failure and a pointless colour
  change, which is exactly what happened before the rule was written down.
- **page count** — the PDF must be four pages. A layout change that pushes a
  question onto a fifth page is otherwise easy to miss.

Checks live in `spec.py` as data and reference tokens **by name**. Editing a
token in the HTML re-points every check at the new value, rather than leaving
the contract quietly stale.

### What is still only modelled

The binding gate proves each colour is declared by the rule it names. It does
**not** prove which text sits on which background — that needs a layout engine.
Move a paragraph into a differently-tinted container and the pairing in
`spec.py` becomes wrong while every gate still passes. The pixel comparison
below is the backstop for that: the pairing would be wrong, but the page would
look different, and that fails.

## Develop

```sh
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run ty check
uv run lint-imports
uv run pytest --cov   # branch coverage, fails under 90%
```

CI runs all of these on every push.

### Layout

```
chapter-1/
  hyrule-math-review.html     the worksheet (source of truth)
  Hyrule-Math-Quest.pdf       build output
  reference/page-*.png        visual-regression references
chapter-2/
  starfox-math-review.html    main review worksheet
  StarFox-Math-Mission.pdf
  starfox-bonus-mission.html  bonus worksheet
  StarFox-Bonus-Mission.pdf
chapter-3/
  hogwarts-math-review.html   the worksheet (source of truth)
  Hogwarts-Division-Review.pdf
chapter-4/
  galaxy-number-theory-review.html   the worksheet (source of truth)
  mario-banner.jpg                   banner photo, local only (git-ignored)
grade-3/worksheet/add-large-numbers/
  generate.py                 the problems and answers (source of truth)
  pacman-addition-maze.html   generated, do not edit
  PacMan-Addition-Maze.pdf    build output
worksheet/
  numerals.py             Roman numerals, place value, rounding, number names
  colors.py               sRGB and WCAG maths
  spec.py                 the print contract, as data
  content.py              the worksheet's maths, derived from its own numbers
  stylesheet.py           the token palette and CSS declarations
  document.py             the worksheet as visible text
  audit.py                runs the gates
  render.py               headless Chrome -> PDF
  __main__.py             build | audit | check
```

`lint-imports` holds that shape: the CLI sits above the gates, which sit above
the maths; measuring the document and producing it stay independent; the
worksheet's maths knows nothing of how it is styled; and `numerals`, `content`,
`colors` and `spec` may not import `subprocess`, `pathlib` or `pypdf`, so the
domain layer cannot quietly start touching the filesystem.

Chrome does the rendering because the layout leans on flexbox, CSS custom
properties and paged-media rules that the lightweight Python renderers do not
implement faithfully.

### Type checking

`ty` runs against Python 3.14 with `python-platform = "all"` so `sys.platform`
stays unspecialised: the Chrome lookup has macOS paths and a Linux fallback,
and CI runs Linux. Warnings fail the build, and rules ty leaves off by default
are promoted to errors.

`unsound-return-statement` earned its keep immediately. It caught `float ** float`
inferring as `Any` (a negative base with a fractional exponent yields a complex
number, so the operator is typed loosely) and `re.Match.group` returning
`str | Any`. Both sat in the contrast maths, where a silent `Any` would have
meant a gate that computed nothing and passed anyway.

### Tests

The gates run against the real worksheet, not a fixture. A synthetic document
would let the shipped file drift while the suite stayed green, which is the
failure these checks exist to catch.

Several tests deliberately break the worksheet in a temp copy and assert the
gate fires: lighten `--rule` and the contrast gate must fail, add a stray hex
literal and the token gate must fail, change an ingredient weight and the
givens gate must fail. A gate that cannot fail is decoration.

**Visual regression.** The worksheet is a visual artifact, so the other gates
miss the failures that matter most. Sub-question labels riding above their
baseline, a measure narrow enough to orphan "box." onto its own line, a change
that pushed the sheet onto a fifth page: only the last of those was gated, and
all three were found by looking. `chapter-1/reference/page-*.png` holds a greyscale
raster of each page, and `test_visual.py` compares against it with a 0.2% pixel
budget for Chrome's antialiasing noise. Rasterising in greyscale means a
reference image also records what comes out of a mono laser.

Regenerate deliberately, once the change is confirmed wanted:

```sh
UPDATE_REFERENCE=1 uv run pytest tests/test_visual.py
```

The Chrome-dependent tests skip where there is no browser. GitHub's runners
include Chrome, so they run in CI, page-count check included. The pixel test
runs only on macOS, since the references carry macOS font metrics, and also
needs ImageMagick. The correctness, contrast, token and
binding gates need only the HTML, so every change to the maths, the stylesheet
or the palette is still covered there.

### Known limitation

The build is not byte-reproducible: Chrome stamps a creation date into the PDF,
so consecutive builds differ in hash while being identical in content. The page
count is gated; the bytes are not.
