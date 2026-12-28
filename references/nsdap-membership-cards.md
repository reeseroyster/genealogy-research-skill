# Nazi Party (NSDAP) membership cards: finding a named ancestor

Use for a "were any of them party members" question on a German family. The NSDAP kept two card files, the **Zentralkartei** (central, alphabetical by surname; NARA series **MFKL**) and the **Ortsgruppenkartei** (local group file; NARA series **MFOK**). The U.S. Army captured them in 1945, microfilmed them as publication **A3340**, and the films are online. Originals are in the Bundesarchiv (R 9361-VIII and R 9361-IX). A card carries name, birth date and place, occupation, residence, Ortsgruppe, Gau, membership number and date of entry.

## What is online

- **NARA scan bucket**, public, no auth: `s3://nara-nsdap` (us-east-2), `https://nara-nsdap.s3.us-east-2.amazonaws.com/`. Catalogue entry NAID 12044361.
- **Roll index**: `https://usnationalarchives.github.io/nsdap/nsdap.json`, a list of `{id, agency, box, title, s3}` where `agency` is `MFKL` or `MFOK` and `title` is the name range of the roll, e.g. `Schmidt, Hans - Schmidt, Karl`. Filter the titles for the surname in every spelling (ü, ue, u). A surname missing from the titles had no card in that file, or sits inside a range read by machine; the ranges are not guaranteed to be complete.
- **Roll metadata with OCR**: `https://nara-nsdap.s3.us-east-2.amazonaws.com/A3340-<agency>/A3340-<agency>-<box>/<id>.json`, 2 to 4 MB. Parse `_source.record.digitalObjects[]`: each item has `objectFilename` and `extractedText` (machine text of that frame).
- **Card scan**: `https://nara-nsdap.s3.us-east-2.amazonaws.com/A3340-<agency>/A3340-<agency>-<box>/A3340-<agency>-<box>-<frame five digits>.tif`, 12 to 20 MB uncompressed. Convert (e.g. `magick in.tif -resize 1400x -quality 90 card.jpg`) and crop to the card before reading.
- **Transcribed dataset** (Kern and Vanberg 2026, CC0): Harvard Dataverse `doi:10.7910/DVN/POLB8B`, files `OK.RData` (Ortsgruppenkartei) and `ZK.RData` (Zentralkartei), also as Stata files. One row per card, 138 columns, readable with `pyreadr` or pandas. Harvard returns 403 to default urllib agents and is closed during the winter break; when it is down go straight to the S3 route above.
- **Don't scrape the search website.** `nsdap-kartei.de` is a human-facing UI whose robots and `llms.txt` forbid automated tools and point to the dataset and the S3 bucket; use those instead. Its notes page is worth reading for coverage figures.

## Recipe

1. Get the family's village and the exact names and birth dates from the tree. Then pull the roll index and select every roll of both files whose title mentions the surname.
2. Download each roll's JSON and concatenate `extractedText` across its frames, normalised (lower-case, umlauts folded). Search for the **village together with the party district**, not the surname alone: the OCR abbreviates and garbles both in many forms. A surname-relative hit with a different village and Gau is a namesake (many German place names repeat across regions). Run a second pass on day and month of birth for every relative, with any year, because a relative may have moved and a tree year can be off by one. Run a third on the family's known house numbers and trades. Match the district's earlier names too.
3. Write a disposition for every hit (relative, unplaced, namesake, or wrong place) before reporting any count or negative. Garbled first names make the most important card easy to skim past. For each hit from the village, open the frame's TIFF and read the card on vision: the machine text garbles names and can put two people's cards on one Ortsgruppenkartei frame, upper and lower. Crop only the target card and confirm every field.
4. Tie the card to a person in the tree by birth date plus birth place, then by occupation and house number. A one-year difference with the same day and month is a conflict to explain, not a reason to reject the card; compare it with the house numbers and trades in the parish books. Search the member number to find the man's card in the other file, which may show marital status (unstruck `verw.` means widowed) and settle an unclear digit. Same name and same village is not enough when the data quality figures are low. When the date and village match a known baptism, record the membership as Documented and the identity as Probable unless another record joins them. A card for a surname-holder who cannot be placed belongs in the tree as an unplaced person, not as an ancestor. Do not call him a probable cousin on surname and village alone.
5. Check the whole relevant name range before reporting a negative: every roll whose title covers the surname, and the immediately adjacent rolls, because the OCR can file a name one roll off.
6. Report:
   - how many rolls were read, for what place, and how many frames had no machine text at all (they were not searched);
   - every member found, with membership number, entry date, Ortsgruppe and Gau;
   - the survival rate: about 44% of the Zentralkartei and 77% of the Ortsgruppenkartei survive, covering roughly 90% of the party's ten million members;
   - that the name list is machine-read (surname and first name about 90%, birth date about 84%, place of birth about 64% correct), so a missed match is possible;
   - that the cards record membership only, not what a person did or believed. Never present an absence of hits as a clean record.

## Practical notes

- One roll JSON of about 3,000 frames takes a few seconds to fetch; do the surname range in one loop rather than hand-picking. Print only the context window around each hit, never the whole text.
- Cards exist for people after resignation, expulsion or death, and include applications and warning cards; the site also holds cards of people born after 1926 off display for 100-year privacy. Do not put living people's card details in shared reports.
- The source to cite is the NARA roll and frame (form: Zentralkartei MFKL <roll> frame <number>; Ortsgruppenkartei MFOK <roll> frame <number>), with `catalog.archives.gov/id/12044361` as the collection link. Public-domain US government scans may be archived locally and shown on the family site.
