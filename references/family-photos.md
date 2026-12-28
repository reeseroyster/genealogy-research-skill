# Family photos: finding, checking, publishing

- Work from the most recent deceased relatives backward.
- FamilySearch: open `/en/tree/person/memories/<PID>` signed in. Images under `/patron/v2/<TH-id>/` are user uploads. `dist.jpg` is the larger version. Fetch is blocked by CORS, so open the image URL and capture it.
- The session signs out often. Check for `ident.familysearch.org` before reading a page, then ask the user to sign in again.
- Uploads are often headstones or text clippings, not portraits. View every one before calling it a portrait.
- Group photos: match the printed caption to the head count and to a fixed point (the only woman, a child) before cropping faces.
- Funeral-home pages use stock pictures (candles, no-image.jpg). View them.
- Check the state on local-history sites. Many towns share a name.
- Undated newsprint or obituary portraits: link from the person's page unless the user approves copying.
- FamilySearch film viewer: mouse drag and wheel time out. Use the zoom button, or crop the 2x screenshot and raise contrast with ImageMagick.
