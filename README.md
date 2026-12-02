# Mermaid diagram cloze cards for Anki

I make Anki cards out of flowcharts. The cloze sits **inside the diagram**, so each card shows the whole pathway with one step blanked out, and you recall it in context instead of as a loose fact. This repo has the note type I use and the rules I follow to decide what to blank.

![Card 3 of a flowchart note, front and back](docs/card-front-back.png)

The blank being asked is a blue `[...]`. Steps from earlier cards are filled in, and steps from later cards are faded `[...]`, so the cards build up as you go. Night mode uses Mermaid's dark theme:

![The same card in night mode](docs/card-front-back-night.png)

## How it works

Anki cards are small web pages, so a card template can run JavaScript. This note type finds a diagram written in [Mermaid](https://mermaid.js.org) (a plain-text way to write flowcharts) in the card's Text field, draws it, and turns the clozes inside it into blanks. Mermaid can be stored in your media folder, so the cards work offline and sync to your phone like any other media.

## 1. Get the note type

**Easiest: import the example deck.** Download **[Mermaid-Cloze.apkg](https://github.com/dphn7mhbrw-cmd/anki-mermaid-cloze/raw/main/Mermaid-Cloze.apkg)** (1 MB) and double-click it, or use **File › Import** in Anki. It adds:

- the **Mermaid Cloze** note type, with the same fields as Anki's built-in Cloze (**Text** and **Back Extra**);
- six example notes in a **Mermaid Cloze examples** deck: a flowchart, a sequence diagram, a mindmap and some plain text;
- Mermaid itself, as `_mermaid.min.js`, so diagrams draw offline.

**Or paste the templates into a note type of your own.** In Anki, go to **Tools › Manage Note Types**, click **Add**, choose **Add: Cloze** and name it. Then click **Cards…** and replace everything in:

- **Front Template** with [`front.html`](front.html);
- **Back Template** with [`back.html`](back.html);
- **Styling** with [`styling.css`](styling.css).

If you take this route, see [Offline and phones](#offline-and-phones) to add Mermaid to your media folder.

## 2. Write a diagram card

Add a note with the Mermaid Cloze type. In the **Text** field, put a title, then the diagram between ` ```mermaid ` and ` ``` `, with clozes where the text goes:

````
Renin-angiotensin-aldosterone system:
```mermaid
flowchart TD
JG["{{c1::Juxtaglomerular cells}}"] -->|"secrete"| R(["{{c2::Renin}}"])
R -->|"cleaves angiotensinogen to"| A1["{{c3::Angiotensin I}}"]
A1 -->|"{{c4::ACE::enzyme}}"| A2["Angiotensin II"]
A2 --> ALD["{{c5::Aldosterone}} release"]
```
````

- **Clozes work anywhere there's text:** boxes of any shape, arrow labels, part of a label (`"{{c5::Aldosterone}} release"`), and sequence diagrams, mindmaps, state diagrams, timelines, pie charts and more.
- **Quote your labels**, as above. The note type doesn't strictly need it, but quoted labels keep the diagram valid Mermaid anywhere else too (in [mermaid.live](https://mermaid.live), unquoted curly braces read as a box shape), and labels with brackets, quotes or other symbols always need quotes.
- **Hints:** `{{c4::ACE::enzyme}}` shows `[enzyme]` instead of `[...]` on the front.
- **Asking everything at once:** add a cloze holding just `ask-all`, e.g. `{{c6::ask-all}}`. Card 6 then asks every blank on the note.
- **Line breaks inside a label:** type `<br>`. Pressing Enter inside a label ends it.
- **Back Extra** can hold a short explanation, or a diagram of its own (without clozes).

If a diagram has a mistake, the card shows Mermaid's error message and the code with line numbers, so you can find it. [mermaid.live](https://mermaid.live) is handy for trying a diagram out before it goes into Anki.

## 3. Decide what to blank

This is the part that makes or breaks diagram cards. Blank too little and the card is trivial; blank too much and one card asks for a whole page. I follow a fixed set of rules, written out in full in **[CLOZE-RULES.md](CLOZE-RULES.md)**. The core idea:

> One cloze number is one card, and one card is one thing you'd recall in a single go.

In practice:

- **A straight pathway** (A → B → C) is one card: all its steps share one number.
- **A list** (one box fanning out to several of the same kind, like causes or drug classes) is one card.
- **A new card** for a named outcome (a syndrome, sign or disease), a number or threshold, a point where two branches meet, and each separate branch of a decision.
- **Never blanked:** section headers, subgraph titles, a root box that just restates the topic, yes/no arrow labels, and words like "then".
- **Numbers go in reading order**, top to bottom, with no gaps.

For example, here three cytokines are one list (c1), and each one's downstream pathway is its own card (c2 to c4):

```text
flowchart TD
    A["Activated macrophage"] --> B["{{c1::IL-1}}"]
    A --> C["{{c1::IL-6}}"]
    A --> D["{{c1::TNF-α}}"]
    B --> E["{{c2::Hypothalamic PGE2}}"] --> F["{{c2::Raised set point → fever}}"]
    C --> G["{{c3::Hepatocytes}}"] --> H["{{c3::CRP, fibrinogen, hepcidin}}"]
    D --> I["{{c4::Endothelial activation}}"] --> J["{{c4::Vascular leak}}"]
```

## 4. Make them faster with an AI assistant

Adding clozes by hand is slow, and it's exactly the kind of rule-following an AI is good at. This is how I make most of mine:

1. Write your notes with Mermaid flowcharts in them (or ask an AI to draw the flowcharts from your notes).
2. Give the AI a diagram and [CLOZE-RULES.md](CLOZE-RULES.md), and ask it to add `{{cN::…}}` clozes by those rules **without changing anything else** in the diagram.
3. Paste the result into the Text field and check every card in Anki's preview. Watch for blanks that give the answer away or ask for two unrelated things at once.

The rules' last section, "Final check before output", doubles as a checklist when you review what the AI made.

## Studying

- **Tap or click a `[...]`** to peek at just that answer; tap again to hide it. Handy on `ask-all` cards.
- **Wide diagrams** shrink to fit and get a **⤢ Full size** button, to see them full size and scroll sideways.

## Settings

At the top of the **Front Template**:

| Setting | Default | What it does |
| --- | --- | --- |
| `laterClozes` | `'hide'` | `'hide'`: the build-up described above. `'show'`: normal Anki behaviour, later clozes shown filled in. |
| `tapToPeek` | `true` | Tap a `[...]` to peek at that answer. |
| `lightTheme`, `darkTheme` | `'default'`, `'dark'` | Mermaid theme for normal and night mode: `default`, `neutral`, `forest`, `dark` or `base`. |
| `mermaidUrls` | your media folder, then two CDNs | Where Mermaid is loaded from: the first one that works. |
| `mermaidOptions` | `{}` | Extra [Mermaid settings](https://mermaid.js.org/config/schema-docs/config.html), e.g. `{ flowchart: { curve: 'basis' } }`. |

The blank's colour is `--cloze-color` at the top of the **Styling**.

## Offline and phones

The card loads Mermaid from your media folder if it's there, and from the internet otherwise. Importing the example deck puts it there for you. If you pasted the templates instead:

1. Download [mermaid.min.js](https://cdn.jsdelivr.net/npm/mermaid@11.17.2/dist/mermaid.min.js).
2. Rename it `_mermaid.min.js`. The underscore stops **Tools › Check Media** from deleting it as unused.
3. Copy it into your media folder:
   - Mac: `~/Library/Application Support/Anki2/<profile>/collection.media`
   - Windows: `%APPDATA%\Anki2\<profile>\collection.media`
   - Linux: `~/.local/share/Anki2/<profile>/collection.media`
4. Sync, and AnkiDroid and AnkiMobile get it too.

## Add-ons

Add-ons that rewrite the text on cards, such as AMBOSS's term links, can't reach the diagrams, so they can't break the diagram code or push words out of their boxes. If you use AMBOSS, keep its `<script … id="amboss-snippet">` line at the bottom of both templates when you paste them in.

## Tested

Tested with Anki 26.09's own card rendering and Mermaid 11.17.2, in Chromium: through Anki desktop's reviewer code, and one page per side the way AnkiDroid and AnkiMobile load cards, in light and night mode. Not tested on a real phone.

## Licence

The note type, example deck and guides are free to use, change and share under the [MIT License](LICENSE).

[Mermaid](https://mermaid.js.org) is by Knut Sveidqvist and contributors, under its own [MIT License](https://github.com/mermaid-js/mermaid/blob/develop/LICENSE). The example deck includes an unmodified copy of it.
