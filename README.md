# Family history research skill for Hermes

A Hermes skill for tracing family trees, reconciling conflicting records, and
proving parent-child links from primary sources. It ships method, not facts: no
names, dates, places or families are baked in, so anyone can use it on their own
research.

## What it covers

- Reading a project's evidence ledger before starting, and reporting findings
  that differ from what the tree already says.
- Free sources first: Internet Archive census reels, FamilySearch full-text
  probate and deed search, county indexes, Find a Grave, WikiTree, Matricula
  parish registers, NARA's Nazi Party membership cards (microfilm A3340).
- Per-assertion proof grades: documented, probable, possible, disputed, with
  rejected alternatives kept and explained.
- The six-point contradiction check, including same-name collisions, timeline
  sanity, circular sources, OCR versus scan images, handwritten registers, and
  append-only audit trails.
- Fan-out research across branches and across register pages, with mandatory
  re-reading of every claimed hit by the lead before it enters the ledger.
- Evidence-graded interactive viewers: a five-view archive explorer (fan chart,
  pedigree and kin, artifacts gallery with dark lightbox, timeline, offline map,
  summary book), generated from data rather than hand-edited HTML.
- Photo work: family photos, funeral-home pages, headstones, grouping and
  cropping, with the reminder that most uploads are not portraits.
- Delivery rules for family-facing writing: short sections, plain language,
  what is found, what is still unproved, and corrections stated first.

## Install

Hermes skills live under the active profile's skills directory:

```
~/.hermes/profiles/<profile>/skills/research/genealogy-research/
```

Copy this folder there, keeping the `SKILL.md` at the root and the `references/`
folder beside it. Then ask Hermes about a family line. The skill loads when you
trace a lineage, reconcile conflicting records, or resume a project from an
evidence ledger.

Example prompts that use it:

- "Find the parents of X in Y county, and tell me what each claim rests on."
- "We have a conflict between this baptism and this census. Work through it."
- "Were any of these people NSDAP members? Tell me what you searched and how
  much of the microfilm survives."
- "Build an evidence-graded tree viewer for this branch."

### Installing by URL

```
hermes skills install https://raw.githubusercontent.com/reeseroyster/genealogy-research-skill/main/SKILL.md
```

### For OpenCode

OpenCode reads `SKILL.md` from a skills directory, with the directory name as
the skill ID. Two routes:

Copy the folder into `~/.config/opencode/skills/genealogy-research/` for a
global install, or into `.opencode/skills/genealogy-research/` for one
project. Keep `SKILL.md` at the folder root and `references/` beside it.

Or point OpenCode at the repository as an HTTP catalog in `opencode.json`:

```jsonc
{
  "skills": [
    "https://raw.githubusercontent.com/reeseroyster/genealogy-research-skill/main/"
  ]
}
```

The repo root holds `index.json`, which lists the files. Change the catalog
version when the skill updates so OpenCode refetches it. In a session the skill
appears as `genealogy-research`; mention it or load it by that ID.

## Files

```
SKILL.md                     the method, in ten numbered steps
references/records.md        census, FamilySearch, German parish, and record checks
references/brick-wall-strategies.md   what to try when the direct record is missing
references/nsdap-membership-cards.md  the NARA A3340 membership-card recipe
references/visual-tree.md    the evidence-graded viewer and its hosting rules
references/family-photos.md  finding, checking and publishing photos
references/matricula-browsing.md  reading Matricula volumes in bulk
examples/ledger-template.csv  the evidence-ledger columns, empty and safe to copy
```

## How it decides what is true

Every assertion gets its own grade, and the grade travels with the claim:

- **Documented** - a primary record image was inspected, or two independent
  consistent primary sources agree.
- **Probable** - strong convergent indirect evidence across several records.
- **Possible** - a lead, a compiled tree, or a family story. Tradition stays in
  a labelled note and does not attach a parent-child link.
- **Disputed** - direct primary evidence contradicts the claim. Log the old
  value; never delete silently.

A shared surname, an obituary mention, or three member trees repeating one date
are not proof of a marriage, a parentage, or a date. A paywall or a closed
register is an access gap, not evidence that the event did not happen.

## Privacy and safety

- Keep ledgers, notes, scans and photos local and private. Never publish them
  without review.
- Keep living people's names, dates, addresses and health details out of public
  queries, public reports and shared exports. Run a sanitizer before sharing.
- Never accept tree hints, modify a live genealogy tree, contact relatives or
  registrars, publish, or spend money without explicit approval.
- Use signed-in sessions read-only unless the owner explicitly authorizes a
  guarded write after a fresh backup.
- Public-domain pre-1930 scans may be archived locally. Post-1930 newspaper
  copyright: transcribe facts with full citations, do not redistribute the text.
- Absence of a hit is never a clean bill of health. Report what was searched,
  how much of the record set survives, and what remains unsearched.

## Limits

The skill is method and source recipes. It does not know your family, does not
have a licensed subscription to paywalled indexes, and cannot verify an
identity without records. It works best when the researcher can supply a
starting person and the locality or a spouse, sibling, or child to search
around.

## License

MIT. See LICENSE.