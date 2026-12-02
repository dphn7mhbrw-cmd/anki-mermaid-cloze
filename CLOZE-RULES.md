# Mermaid diagram cloze rules

These rules govern how {{cN::}} clozes are added inside mermaid diagrams. Apply them in the order written. Where they conflict, the more specific rule wins. The order of specificity is: never-cloze, then own-number, then pathway or list rules, then the general principle.

## 1. Numbering context

- Clozes in a diagram continue the numbering of the ## section the diagram sits in.
- If prose above the diagram used c1–c4, the first new cloze in the diagram is c5.
- Content after the diagram continues from the highest number used inside it.
- Assign numbers in reading order: follow the order in which nodes are declared, top to bottom, then left to right. Nodes declared later never get a lower number than earlier ones, except where they deliberately share an existing number.
- Numbers are contiguous. Never skip a number, and never reuse a number for a new, unrelated unit.

## 2. Syntax — how to write a cloze inside a node

- Wrap only the label text. Never wrap the node ID, the shape brackets, or the arrow.
  - Correct: `B["{{c3::Histamine release}}"]`
  - Wrong: `{{c3::B["Histamine release"]}}`
  - Wrong: `B[{{c3::Histamine release}}]`
- Every label that receives a cloze must be in double quotes. Unquoted curly braces are parsed by mermaid as node-shape syntax and break the diagram. If the original label was unquoted, adding quotes is the only structural change permitted. If the label already contains double quotes, convert the inner ones to #quot;.
- The cloze goes inside whatever shape the node already has: ["..."], ("..."), (["..."]), {"..."}, [["..."]], and so on. Never change the shape.
- Labels containing `<br>` can be wrapped as a whole, or each line can be wrapped separately if the lines are independent facts (see section 6).
- If a label has a fixed prefix such as "Step 1:", "Phase 2 –" or "Day 3:", leave the prefix plain and cloze only the content after it.

## 3. Never cloze (leave exactly as written)

- Phase or header nodes styled fill:#2C2C2A (grey separators), and any other node used purely as a section label.
- Subgraph titles and the "end" keyword.
- style, classDef, class, linkStyle and %% comment lines.
- The flowchart or graph declaration line (e.g. flowchart TD).
- Node IDs, shapes and arrow syntax.
- Pure connector or operator nodes ("+", "↓", "AND", "OR").
- The root node, when it simply restates the topic of the current heading. It is the visible cue, not the answer. If the root node is itself a testable fact (a specific trigger, drug or organism not named in the heading), cloze it under normal rules.
- Edge labels that are only timing or sequence words, such as |"100 ms"|, |"then"| or |"leads to"|.
- Yes/No or True/False edge labels on decision branches.

## 4. Edge labels that do get clozed

- A mechanistic edge label shares the number of the node it points to, because the relationship and its target are recalled as one unit. Examples: |"via cAMP"|, |"inhibits"|, |"binds H1 receptor"|.
- An edge label containing a number, threshold, dose or time with clinical meaning gets its own number. Examples: |">2 mmol/L"|, |"within 6 h"|.
- Write edge-label clozes inside the quoted label: -->|"{{c4::via cAMP}}"|

## 5. Core structure rules

### 5a. Linear chain (no branching)
- A chain where every node has exactly one child and one parent (A→B→C→D) is one pathway. All its nodes share one number.
- Exceptions inside a chain:
  - A node that is a named syndrome, sign, eponym or clinical outcome gets its own number (endpoint rule, 5d).
  - A numeric threshold gets its own number.
  - If a grey phase or header node or a subgraph boundary splits the chain, each phase segment gets its own number.
  - If a single chain runs past about 6 clozeable nodes with no phase break, split it at the most natural mechanistic boundary into two numbers. One card should never ask for more than one paragraph of recall.

### 5b. Branching into a parallel list
- When one node fans out into several children of the same kind (cytokines, causes, complications, drug classes), all those children share one number. They are a list recalled together.
- What happens below the list depends on the depth of the children's downstream pathways:
  - ALL SHORT: every child has at most one downstream node, and there are no more than 3 children. Each child's single downstream node shares the list's number, and the whole fan is one card.
  - ANY LONG, or MORE THAN 3 CHILDREN: the list items keep their shared number, and each child's downstream pathway gets its own separate number, one per child, in declaration order. Apply this to every child in the fan, including the short ones, so the numbering stays consistent.
- Within each child's downstream pathway, apply 5a again. A linear tail shares one number; named outcomes and thresholds split off.

### 5c. Nested branching
- Apply 5b recursively. Each fan-out point is evaluated on its own: its children form a list with one shared number, and their descendants are numbered per 5a and 5b.

### 5d. Endpoint rule
- A terminal node that is just the conclusion of the chain above it shares that chain's number. Examples: "→ oedema" at the end of a permeability chain, or "→ cell death" at the end of an injury chain.
- A terminal node that is a new concept gets its own number. A new concept is a named syndrome, sign, disease, clinical outcome, score or eponym, or a mechanism that could be asked about independently. Examples: "Septic shock", "Kussmaul breathing", "ARDS".

### 5e. Convergence (several parents → one node)
- A node reached from two or more separate branches is a shared consequence and gets its own number. Its downstream chain follows 5a from that new number.

### 5f. Feedback loops and back-arrows
- An arrow pointing back to an earlier node does not change any numbering. If the loop's back-edge has a mechanistic label, that label shares the number of the node where the loop starts.

### 5g. Decision and algorithm diagrams
- The question or criterion in a decision diamond gets clozed only if it contains testable content, such as a threshold or named score. Examples: {"{{c2::CURB-65 ≥ 3}}?"}, or a specific finding.
- Yes/No edge labels stay plain.
- Each branch's outcome or action gets its own number. Mutually exclusive branches are different answers to different questions, so the same-level sharing rule does NOT apply to them.

### 5h. Same-level rule (scope)
- Siblings share a number only when they are parallel members of the same list or category.
- Siblings that are mutually exclusive alternatives (decision outcomes) or different kinds of thing get separate numbers.

## 6. Content inside a single node

- A node holding one fact: wrap the whole label.
- A node holding a name plus its brief inseparable effect ("Histamine → vasodilation"): wrap as one cloze.
- A node holding two or more independent facts, often separated by `<br>` or ";": wrap each fact separately. Follow the node's position for the first fact, and give each additional independent fact the next number.
- A number or threshold embedded in a longer label: give it its own cloze within the label, e.g. "{{c3::Lactate}} {{c4::> 2 mmol/L}}".

## 7. Preservation

- Every node ID, shape, arrow, edge label, subgraph and style line must remain character-for-character identical. The only changes allowed are the added cloze markup and the label quoting required by section 2.
- Do not add, remove, reorder or merge nodes or edges.
- Do not add comments or explanations inside or around the diagram.

## 8. Worked examples

**Example 1: linear chain with a phase header, a threshold and a named endpoint.**
Section is "## Septic shock", and prose above the diagram used c1–c2.

```text
flowchart TD
    H1["Early phase"]
    A["Infection"] --> B["{{c3::PAMPs bind TLRs on macrophages}}"] --> C["{{c3::Cytokine release}}"]
    H2["Late phase"]
    C --> D["{{c4::Endothelial dysfunction}}"] --> E["{{c4::Vasodilation and capillary leak}}"]
    E -->|"{{c5::MAP < 65 despite fluids}}"| F["{{c6::Septic shock}}"]
    style H1 fill:#2C2C2A,color:#fff
    style H2 fill:#2C2C2A,color:#fff
```

- H1 and H2 are phase headers, so they stay plain.
- A stays plain: it restates the topic.
- B → C is phase 1 (c3). D → E is phase 2 (c4).
- The threshold edge label gets its own number (c5).
- F is a named clinical outcome (c6).

**Example 2: a list whose children have long pathways.**
Section is "## Acute-phase response", starting at c1.

```text
flowchart TD
    A["Activated macrophage"] --> B["{{c1::IL-1}}"]
    A --> C["{{c1::IL-6}}"]
    A --> D["{{c1::TNF-α}}"]
    B --> E["{{c2::Hypothalamic PGE2}}"] --> F["{{c2::Raised set point → fever}}"]
    C --> G["{{c3::Hepatocytes}}"] --> H["{{c3::CRP, fibrinogen, hepcidin}}"]
    D --> I["{{c4::Endothelial activation}}"] --> J["{{c4::Vascular leak}}"]
```

- B, C and D are a parallel list, so they share c1.
- At least one child has a long pathway, so each child's tail gets its own number: c2, c3 and c4, in declaration order.
- Each tail is a linear chain ending in a plain conclusion, so it stays on one number.

**Example 3: short fan treated as one unit.**

```text
flowchart TD
    A["Anticholinergic toxicity"] --> B["{{c1::Hot as a hare}}"] --> B2["{{c1::Hyperthermia}}"]
    A --> C["{{c1::Dry as a bone}}"] --> C2["{{c1::Anhidrosis}}"]
    A --> D["{{c1::Red as a beet}}"] --> D2["{{c1::Flushing}}"]
```

- There are three children, each with a single terminal node, so this is ALL SHORT and the whole fan shares one number.

## 9. Final check before output

- Every clozed label is double-quoted, and the diagram would still render.
- No grey #2C2C2A node, subgraph title, style line or generic edge label has been clozed.
- Every non-exempt content node has a cloze.
- Numbers start where the section's prose left off, increase in reading order, and have no gaps.
- No single number covers two independent facts, and no fact is split across two numbers.
- Every diagram line other than the cloze markup and the required quoting is unchanged.

## Overall principle
One cloze number is one card, and one card is one thing a clinician would recall in a single go. A list is one card. A single pathway is one card. A named outcome, threshold, or separate pathway is a new card.
