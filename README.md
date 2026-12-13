# ECG Research Library

A static ECG and digital cardiology literature-reading workspace. The catalog contains 151 bibliographic records, including 30 priority papers. Citation metadata should be verified before formal citation.

## Local usage
Open `index.html` in a modern browser, or serve this directory using `python3 -m http.server 8000` and open `http://localhost:8000`.

## Add articles

- **Add paper** looks up a DOI, PubMed or PMC link, or publisher article URL. It saves the exact match and suggests an area and topic. Title-only publisher URLs work when Crossref can match the deposited link or article title. If lookup fails, use the DOI or Bulk import.
- **Bulk import** accepts a JSON array or an object with a `papers` array. It skips invalid entries and duplicates. Matching uses DOI, PubMed or PMC ID, article URL, or title and year. Click **Import backup** to restore a library backup.

A prompt for ChatGPT after a literature search:

> Return a JSON array of papers. For each paper, include the exact published title and a verified DOI or article URL. Use the keys `title`, `doi`, `url`, `authors`, `journal`, and `year`. Only `title` plus one of `doi` or `url` is required. Omit any fields you could not verify. Return only JSON.

Optional fields include `areas` (an array of letters A–F), `topic` (an existing library topic), and `priority` (`P2` or `P3`). The library suggests categories when they are omitted and uses P3 by default.

## Storage and privacy
Added papers, reading status and notes are saved in browser local storage on the current website origin. Export JSON backups before changing browser or moving from a local HTML file to a hosted site. Import the JSON backup on the new site. Older progress-only backups can still be imported. Add paper sends the lookup identifier to Crossref or Europe PMC. Bulk import and backups are processed in the browser. CSV export is available. This version has no cloud synchronization or server-side authentication. The published page and its embedded bibliography are public. Never commit private notes, backup files, credentials, patient data, unpublished research data or private PDFs.

## Hosting
GitHub Pages, deploy from the `main` branch, `/ (root)`. No build step, paid services, Supabase or backend required.
