<p align="center">
  <img src="logo.svg" width="96" alt="PubNEX logo: a lit torch rising from an open book">
</p>

<h1 align="center">PubNEX</h1>

<p align="center"><i>Journal articles and preprints</i></p>

<p align="center">
  Keep up with new <b>preprints</b> and <b>journal articles</b> on bacterial cell wall biology and antibiotic resistance, in one browser page.
</p>

<p align="center">
  <a href="https://neyraz.github.io/pubnex/"><b>Open the app</b></a>
</p>

![PubNEX showing recent preprints and journal articles](screenshot.png)

## What it does

PubNEX collects papers posted or published in a time window you choose (the last 2, 7, 14 or 30 days, or your own dates). It keeps the ones that match your topics and shows them as a reading list.

- **Preprints** come from bioRxiv, and optionally from medRxiv (infectious diseases).
- **Journal articles** come from PubMed, through the Europe PMC search service.
- **Two starting topics:** *Cell wall* (peptidoglycan, muropeptides, PBPs, lipid II, MreB, RodA, teichoic acids and more) and *Antibiotic resistance* (AMR, β-lactamases, MRSA, persisters, efflux pumps, drug-specific resistance and more).
- **Your own topics:** edit any keyword list, or add a new topic.
- **Fewer false matches:**
  - a **strictness** setting: Relaxed, Balanced or Strict
  - a paper can be required to mention a bacterium
  - **exclusion words** for everything and for each topic
  - low-value journal **article types** (editorials, corrections, letters, case reports, and optionally reviews) can be left out.
- **Watch list:** papers by authors you follow, or mentioning organisms you work on, are always shown, marked ★ and listed first.
- **Saved searches:** keep several searches, each with its own keywords and settings, and switch between them with one click.
- **Reading tools:** matching words are highlighted in titles and abstracts. Papers you haven't seen before are marked *New since last visit*. You can star papers and mark them as read.
- **Sorting and filtering:** sort by newest or best match, filter by topic or by type (preprints or journal articles), and search within the results.
- **Export:** download the list as a CSV file (opens in Excel), copy it as text, or copy a citation for a single paper.
- **Display:** a light/dark theme switch and a settings panel you can hide.
- **Phones and tablets:** on smaller screens, settings slide in from the side (tap the round cog button), and buttons are sized for fingers.
- **Installable:** add PubNEX to your phone's home screen or your computer's app list. It then opens in its own window, and it opens even without a connection (fetching papers still needs the internet).

## How to use it

**Online:** open <https://neyraz.github.io/pubnex/>.

**Install it as an app** (from the website above):
- **Android, or Chrome/Edge on a computer:** click the download-arrow button in the PubNEX header, or use the browser menu → *Install app*.
- **iPhone or iPad:** open the site in Safari, tap the Share button, then *Add to Home Screen*.

**Offline copy:** download `index.html` and double-click it. It opens in your web browser (Chrome, Edge, Firefox or Safari). The app still needs an internet connection to fetch papers.

The app starts a search as soon as it opens. Click the **cog** button to change the time window, sources, subject areas or keywords, then click **Fetch papers**.

### Keyword tips

| You type | It finds |
|---|---|
| `cell wall` | cell wall, cell-wall, cell walls |
| `resist*` | resist, resistant, resistance… (`*` matches any ending) |
| `PBP` | PBP, PBP2a, PBP1b, PBPs. Short capital words match case-exactly, so `AMR` won't match "amr" inside another word. |
| `beta-lactamase` | beta-lactamase, β-lactamase, betalactamases |
| `/regex/` | Advanced: any JavaScript regular expression |

## How it works

Everything runs in your browser. There's no server, no account and no tracking.

1. The app asks the [bioRxiv API](https://api.biorxiv.org/) for every preprint in the chosen subject areas and dates. It receives 30 papers per request.
2. It asks the [Europe PMC API](https://europepmc.org/RestfulWebService) for PubMed articles whose title or abstract contains your keywords.
3. It checks each paper's title and abstract against your keyword rules. A keyword in the title scores 3 points, one in the abstract scores 1.

### How strictness works

| Setting | A paper counts for a topic when… |
|---|---|
| Relaxed | any one keyword appears anywhere in the title or abstract |
| Balanced (default) | a keyword is in the title, **or** at least 2 different keywords are in the abstract |
| Strict | a keyword is in the title, **or** at least 3 different keywords are in the abstract |

Watch-list papers are always shown, whatever the strictness.

Your settings, saved searches, stars and read marks are saved only in your own browser (in `localStorage`).

## Limitations

- Keyword matching can include papers that mention a topic only in passing, or miss papers that use unusual wording. Adding keywords is the main fix.
- PubMed usually lists an article a few days after it's published online.
- Searching all bioRxiv subject areas over 30 days can take a minute or two.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: one file with HTML, CSS and JavaScript, and no build step |
| `logo.svg` | The app logo |
| `manifest.webmanifest` | Lets browsers install PubNEX as an app (name, colours, icons) |
| `sw.js` | Small offline helper: keeps a copy of the app so it opens without a connection. It never stores searches. |
| `icons/` | App icons for phones, tablets and computers |
| `screenshot.png` | The picture above |

## Credits

Preprint data comes from bioRxiv and medRxiv (Cold Spring Harbor Laboratory). Journal data comes from Europe PMC (EMBL-EBI) and PubMed (NLM). PubNEX isn't affiliated with any of these services. Please follow each paper's own licence when you reuse its content.

## Licence

[MIT](LICENSE) © 2026 Neeraj Kumar
