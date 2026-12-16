<!-- Gate Protocol 1.2.0. SPDX-License-Identifier: GPL-3.0-or-later -->
# FI.MD: the readability rule

Documents written for people outside the project are written to one readability rule, below, and then checked for wording typical of AI-written text by the skill `gate-ai-tells` in the folder beside this file (GATE/GATE_PROTOCOL.MD, section 17).

## What it covers
- Only documents for people outside the project: READMEs, manuals, websites, release notes, blog posts and the like. The Project Profile lists them, under "Mode and choices".
- Never internal documents: the `GATE/` files, `AGENTS.md`, plans, prompts, briefs and the handoff.
- Text inside a program (menus, labels, settings) is short phrases, never sentences, and is not measured.

## The rule
- Running prose is written with a Gunning fog index inside the band the Profile names; the default band is 14 to 16. Headings, titles, table rows and list items that are not sentences are not counted.
- Brevity is valued: the same facts in fewer, denser sentences, with exact terms.
- A document is first cut to the length it should have, and only then rewritten into the band.
- Every sweep that changes such a document measures it again and keeps it in the band.

## The order
1. Measure the document with the script below and bring it into the band.
2. Run the AI-tells pass with `gate-ai-tells`. It reads its whole pattern list first, so it runs once per finished document, not per edit. It edits its P0 and P1 findings (credibility killers and obvious AI wording) itself, and lists its P2 findings (stylistic polish) for the Owner to decide.
3. Measure it again, and bring it back into the band if the pass moved it out. Where the two disagree, this rule wins.

## The method
Fog = 0.4 x (words per sentence + 100 x complex words / words). Running prose is every paragraph and every list item that ends like a sentence (. ! ? or a closing colon), with its wrapped lines joined. Code blocks and HTML comments are dropped; a code span counts as one word, a link as its text. A complex word has three or more syllables (vowel groups; a silent final e, and a final -es, -ed or -ing, not counted), is not capitalised and not hyphenated. A heuristic, about +-1 against a hand count.

## How to measure (from the root of the working tree)
```
python3 -c "import re,sys; exec(re.search(r'\`\`\`\`python\n(.*?)\`\`\`\`', open('GATE/READABILITY/FI.MD').read(), re.S).group(1))" README.MD docs/*.md
```
A document in another format (a man page, HTML) is converted to Markdown first (for example with `pandoc -t gfm`), and that copy is measured; its lines that are not sentences are not counted.

## The AI-tells skill
`gate-ai-tells/` is avoid-ai-writing 3.41.0 by Conor Bronsdon (commit `76f901c`), renamed and its description narrowed to the documents this rule covers. It keeps its own MIT licence (`gate-ai-tells/LICENSE`). Its packaged form, `gate-ai-tells.skill`, lies beside the folder and can be added as a skill. When a chat does not list the skill, the folder is read from the project, and its Node scripts run in the cloud workspace (the detector's profile for documentation is `--context technical`).

## The script
````python
import re
import sys


def prose(text):
    text = re.sub(r'<!--.*?-->', ' ', text, flags=re.S)
    text = re.sub(r'```.*?```', ' ', text, flags=re.S)
    # Blocks: a paragraph or a list item, with the lines it is wrapped over joined.
    blocks = []
    for raw in text.split('\n'):
        line = raw.strip()
        if not line or line.startswith('#') or line.startswith('|'):
            blocks.append(None)
            continue
        starts = re.match(r'^(>|[*-]|\d+\.)\s+', line) is not None
        if starts or not blocks or blocks[-1] is None:
            blocks.append(re.sub(r'^(>|[*-]|\d+\.)\s+', '', line))
        else:
            blocks[-1] += ' ' + line
    kept = []
    for block in blocks:
        if block is None:
            continue
        block = re.sub(r'`[^`]*`', 'code', block)
        block = re.sub(r'\[([^\]]*)\]\([^)]*\)', r'\1', block)
        block = re.sub(r'[*_]{1,2}', '', block)
        if re.search(r'[.!?:]["\')]?$', block):
            kept.append(re.sub(r':$', '.', block))
    return '\n'.join(kept)


def syllables(word):
    w = word.lower()
    if len(w) > 4:
        w = re.sub(r'(es|ed|ing)$', '', w)
    if w.endswith('e') and not w.endswith('le'):
        w = w[:-1]
    return max(1, len(re.findall(r'[aeiouy]+', w)))


def fog(text):
    t = prose(text)
    sentences = [s for s in re.split(r'[.!?]+["\')]?(?:\s|$)', t) if re.search(r'[A-Za-z]', s)]
    words = re.findall(r"[A-Za-z][A-Za-z'-]*", t)
    if not sentences or not words:
        return 0.0, 0, 0.0
    hard = [w for w in words if '-' not in w and not w[0].isupper() and syllables(w) >= 3]
    per_sentence = len(words) / len(sentences)
    return 0.4 * (per_sentence + 100.0 * len(hard) / len(words)), len(words), per_sentence


for name in sys.argv[1:]:
    score, count, per_sentence = fog(open(name, encoding='utf-8').read())
    print(f'{score:5.1f}  {per_sentence:5.1f} words/sentence  {count:6d} words  {name}')
````
