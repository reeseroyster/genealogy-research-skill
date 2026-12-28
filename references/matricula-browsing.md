# Browsing Matricula registers in bulk

- Page images are base64 links in the volume HTML under `"files"`. Strip the trailing slash and re-pad before decoding.
- Map years first with cropped page headers, about every 8 to 14 images.
- When a baptism book writes the child's name in the outer margin, crop only that margin. It is the right side on some pages and the left on others, so test one known page before trusting a negative.
- Three full pages per montage at about 364 px each is the smallest size that stays readable. Four across is not a search.
- Look for a `Registerband` first. Some parishes keep alphabetical indexes as separate volumes.
- A village chapel's own books may start late. The parish page `Hinweis` names the earlier mother parish.
- Use the index to count namesakes before accepting a baptism, then read the original.
- Edit Evidence.csv only through the csv module. String replacement can add unquoted commas.
- Surname spellings change from parish to parish.
- `incola` is a resident, not a judge. Reread the original for any title used in a story.
- Record the image range and size actually read with every negative.
- Site checks: the managed browser reports tabs as hidden, which freezes CSS transitions. Trust the screenshot over computed `visibility`.
