# Evidence-graded interactive family tree (5-view archival explorer)

## When to build
Use when the user asks to browse branches, inspect primary-source scans, or update the hosted family tree. Do not rely on the desktop preview side pane; serve it for a normal browser tab on both Tailscale and home LAN.

## Architecture: separate data from the HTML shell
Do not emit a giant monolithic HTML file with embedded data in a single LLM turn (it risks generation timeouts and brittle regex edits). Maintain a deterministic generator script (commonly `site_data.py`) that reads the project's evidence table and branch data to emit `tree_data.json`, fetched at load time by a lightweight HTML/CSS/JS viewer. When new ancestors or cropped primary-source plates are proved, add them to `site_data.py` and regenerate `tree_data.json` in under a second. Back up the script first, and assert that each string replacement matches exactly once. When a finding changes a grade, search the chapters, captions, timeline and the HTML shell for the old wording, because the same claim is often written in several places.

## Data model (`tree_data.json`)
- `people`: map of `id -> {id, name, dates, place, role, grade, note, summary, nextCheck, photo, sources, branch, parents, spouses, children, siblings, artifactIds, pathsToRoot}`. Omit living people from names, dates, and source labels; use an anonymized root label for living generations.
- `ahnentafel`: binary pedigree slot map (`"1"` = root, `2n` = father, `2n+1` = mother) across all proved generations so pedigree collapse (one ancestor appearing on multiple slots) computes exact `pathsToRoot` automatically.
- `branches`: nested branch trees preserved for the `Pedigree & Kin` view (brothers, sisters, aunts, uncles, cousins, nieces, nephews).
- `artifacts`: local cropped primary-source scans and family photos under `photos/` (mode `600`) with `{id, title, type, date, year, place, image, sourceUrl, citation, grade, summary, highlights, english, original, people}`.
- `evidence`: full `Evidence.csv` rows for the searchable `Artifacts -> Index` table.
- `timelineStories`, `places` (geocoded `lat`/`lon` + matched people/artifacts), and `chapters` (editorial prose with `[[person_id|Display Name]]` inline links).

Proof grades (always shown explicitly; never let an unproved link look confirmed):
- `documented`: primary source inspected; solid border, forest green badge (`#2E6B4F`).
- `probable`: strong convergent indirect evidence; dashed border, amber badge (`#9A6B22`).
- `possible` / `tree`: conditional lead or compiled tree; dashed border, muted slate badge (`#6E6A61`).
- `disputed`: refuted or unresolved contradiction; dashed border, crimson badge (`#A63A3A`).

## Visual language and 5-view layout
Follow a warm gallery-paper archival aesthetic: cream canvas (`#FBFBF9`), white floating pill chrome with soft shadows, editorial serif (`Newsreader` / `Georgia` fallback, italic brand pill) paired with clean UI sans (`Inter` / system sans).

Floating chrome (consistent across all views):
- **Top-left**: `Family Tree ▾` pill (proof filter `All links / Documented + Probable / Documented only`, quick ancestor jumps, link to wall poster).
- **Top-center** (contextual): segmented toggle for `Artifacts` (`Gallery | Index`) and `Timeline` (`Stories | All events`).
- **Top-right**: `Search ⌘K` command-palette modal searching people, places, artifacts, and evidence rows.
- **Bottom-left**: 5-tab floating dock (`Tree | Artifacts | Timeline | Places | Summary`).
- **Bottom-right** (contextual): generation-depth selector (`5 / 7 / 9 / 11 generations`), layout toggle (`Fan chart | Pedigree & Kin`), zoom `- 100% +`, reset/fit, or `Download / Print` in `Summary`.

The 5 views:
1. **Tree (`Fan chart` + `Pedigree & Kin`)**: Wide semi-circular (~228°) zoomable/pannable SVG fan chart with four pastel archival quadrant washes (sand, sage, cool slate, dusty rose), dark charcoal hover tooltip pill, dashed arcs for unproved links, and a `Pedigree & Kin` toggle so collateral relatives remain browsable.
2. **Person Inspector Drawer** (right slide-over card): circular photo or serif-italic monogram, proof grade, `Show in tree` / `Sources` buttons, expandable `Family path` box (explicitly showing multiple paths on pedigree collapse), and `Story | Family | Sources | Notes` tabs with clickable artifact thumbnails.
3. **Artifacts (`Gallery | Index`) + Dark-Mode Lightbox (`#111110`)**: gallery wall of cropped primary-source plates and family photos + searchable `Evidence.csv` table. Clicking any plate opens a dark-mode zoomable lightbox with right sidebar metadata, interactive callout chips, linked people, and an `English / Original` parsed-text toggle (so Latin/German transcriptions sit alongside plain English translations).
4. **Timeline (`Stories | All events`)**: vertical editorial hairline timeline with large serif year numerals, slightly tilted document thumbnails, narrative excerpts, and clickable person initial chips.
5. **Places**: offline-safe zoomable/pannable SVG vector map (so home-LAN access never breaks without external tile servers) with migration arcs, dark-charcoal numbered cluster pins (active pin terracotta `#8C5A3C`), and a right **Place Inspector Drawer**.
6. **Summary**: centered single-column editorial book (`max-width: 640px`) with a left-margin chapter tick rail, clickable underlined ancestor names that open the Person Inspector, inline document figures, and print CSS.

## Hosting and verification
Serve the project directory with a small static server (a `SimpleHTTPRequestHandler` is enough) under a `systemd --user` service on a dedicated high port restricted by UFW to `tailscale0` plus the LAN subnet. Keep the project directory `700` and all files/photos `600`. After any edit:
1. Run `python3 site_data.py` if data changed.
2. Extract the `<script>` block from the HTML and run `node --check`.
3. Verify HTTP 200 via `curl -s -o /dev/null -w '%{http_code} %{size_download}\n'` on `/`, `/tree_data.json`, and every new `/photos/...` path.

## Maintaining legacy monolithic poster files
When updating a legacy single-file HTML poster alongside the main explorer, wrap an existing `root: { ... }` with a brace walker that skips quoted strings and escapes rather than hand-retyping the branch, require exactly one match per string replacement before writing, and run `node --check` on the extracted script afterward.