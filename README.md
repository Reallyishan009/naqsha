![Naqsha banner: a punched Jacquard card beside the woven cloth it makes](media/banner.png)

# Naqsha

**Read a loom's punch cards. Weave the design again.**

Naqsha is a browser app that reads a Jacquard loom punch card from a camera or a photo, rebuilds the weave pattern, shows how the cloth will weave, and exports a bitmap for electronic Jacquard looms. Designs are kept on the device (IndexedDB). There is no server, no login and no analytics.

Many weave designs exist only as physical punch cards, and those cards wear out. Naqsha is a way to read one, check it, keep it and send it to a loom. It is built for the Kiroween 2026 hackathon (Resurrection category). It brings back a technology that ran looms for two centuries, and that few people can still read by eye. Kiro, used in the Kiro IDE, wrote all of the application code.

Public URL: https://naqsha-ashen.vercel.app/ (opens with no login, no account and no API key)
**No punched card?** [`docs/JUDGES.md`](docs/JUDGES.md) is a 10-step path that tests every function with demo cards and a loom file download.

![A tour of the screens: Landing, Weave, Scan with demo cards, Scan result, Keep and Code view](media/readme/naqsha-tour.gif)

The tour above is a slideshow of screenshots of the built site, not a screen recording. The older GIFs below are recordings from before the new look, with the demo card profile (illustrative and unverified).

## Demo video

[![Naqsha demo video: Naqsha, punch cards read again, Kiroween 2026 Resurrection](media/readme/video-thumbnail.jpg)](https://youtu.be/jnP_Ym4zEzA)

A 2:56 walkthrough with no voiceover: the explanation is in captions and a side column of notes. The app parts are recordings of the real app, taken from the live site. It also shows how Kiro was used and what does not work yet. What in the video is AI-generated or replayed is listed under "How AI was used" below.

## Status at a glance

Every number below comes from a real run on 2026-11-29, in this repository.

| What | Result |
|---|---|
| Tests | 2,184 tests in 149 files, all pass (`npm run test:run`), including fast-check property tests |
| Browser checks | 27 steps in headless Chrome, all pass (`npm run check:browser`) |
| Repository gate | `npm run check:all`: 9 PASS, 0 FAIL, 1 SKIPPED (the repo has no spec validator command), 1 INFO |
| MCP server | 96 tests of its own, all pass (`npm run test:loom-mcp`) |
| Bundle | entry chunk 131,570 bytes gzipped (limit 200 KB, and 150,000 B for the Landing); Scan chunk 11,716 B; Code view chunk 10,720 B |
| Runtime dependencies | two: `react` and `react-dom` |
| Live site | serves the service worker and the manifest; `npm run check:deployed` passes 4 of 4 |
| Real punch cards read | none: 0 of the 8 real photos read |
| Tested on a physical loom | no |
| Hindi text reviewed by a Hindi speaker | no (0 of 540 strings) |

## Who it is for, and what it is not

The product steering file (`.kiro/steering/product.md`) names three intended users: a handloom weaver who wants to check a card set before threading it, a card maker (naqshband) who wants to move a card set to an electronic loom, and a textile archivist who wants to digitise cards for preservation. They are intended users, not tested ones. No weaver, card maker or archivist has used Naqsha yet.

The same file sets targets: hole detection of at least 95% on cards photographed in a workshop, exported bitmaps that load on at least two loom controllers, and a first-time user going from scan to export in under three minutes. Those are targets. None has been measured on real cards, real controllers or real users.

Naqsha reads, shows, keeps and exports cards in a layout it knows. It is not a loom controller and not a design tool, and it does not replace the knowledge of the people who make and read these cards. Other projects already read Jacquard cards with cameras (see "Prior work and credits"). What this one adds is a browser app that runs with no server, shows the cloth, keeps versions, labels every guess as a guess, and says plainly what it cannot read.

## The screens

![Landing: a loom photo behind the headline, the card being woven into cloth, and the Scan and Try a sample buttons](media/readme/landing-hero.jpg)

**Landing.** The app opens on the home screen, a scrolling page of its own (Weave is only the Weave tool, and with no design it shows its empty state with the Try it samples): a loom photo behind the headline, a live picture of a card turning into cloth, how it works, what you can do, three samples to try, a Night section and a footer with the photo and font credits. The "Naqsha" mark at the top left always brings you back here.

| | |
|---|---|
| ![Weave: the cloth being woven pick by pick, with play, pause and step controls](media/readme/weave.jpg) | ![Scan: the photo drop zone with a Demo cards panel beside it](media/readme/scan-demo.jpg) |
| **Weave.** Watch a design weave pick by pick. Play, pause, step, scrub, change speed and thread colours. Lost and torn cards are flagged, and repair suggestions are shown as labelled guesses. | **Scan.** Read a card from a photo or the live camera, tap a hole to correct it, read cards in a batch. The Demo cards panel loads a card with one press, so you can test without a punched card. |
| ![Keep: the export section with 1-bit and 8-bit choice, a loom photo and the saved designs](media/readme/keep.jpg) | ![Code view: a loom photo, a compare section and the demo buttons](media/readme/code.jpg) |
| **Keep.** Save designs on your device with a name, a place and the weaver's name. Export a BMP for an electronic loom (1-bit or 8-bit), print sample cards, and compare saved versions. | **Code view.** See each card of a design as a line of bits, step through the picks with breakpoints, and compare two designs. |

![Landing cards: Read a card, Weave a preview and Export a BMP](media/readme/landing-cards.jpg)

On a phone the header folds into the mark, a Scan button and a Menu:

<img src="media/readme/landing-phone.jpg" alt="Landing on a 390 px wide screen" width="260">

## What you can do

- **Read** a punched card from a photo or camera into a grid of holes.
- **Fix** a wrong hole with one tap, or read many cards in a batch.
- **Weave** the design on screen, pick by pick, and change the thread colours.
- **Keep** designs on your device, with version history and a compare view.
- **Export** a BMP (1-bit or 8-bit) for an electronic Jacquard loom.
- **Print** a sample card at full size to try the reader.
- **Read as code**: every card is one line of bits.
- **Work offline**: after the first visit the app runs with no network.
- **Switch** between English and Hindi, and between day and night.
- **Ask from an AI assistant**: `tools/loom-mcp` is a small MCP server (five tools) built on the app's own modules.

## Try it in 60 seconds

1. Open https://naqsha-ashen.vercel.app/ and press **Try a sample** to weave a design.
2. On **Scan**, press a card in **Demo cards**, for example "Noisy and tilted". Naqsha finds the holes and the grid appears. Tap a hole to correct it.
3. On **Keep**, save the design, make a demo edit, and download the loom file.
4. Press **Naqsha** at the top left to go back to the Landing. A design you have open stays open.

The full path with what to expect at each step is in [`docs/JUDGES.md`](docs/JUDGES.md). To run it yourself, see "Run it locally".

## Honest limits

- **No real card has been read yet.** The reader is tested on synthetic card images. Eight photos of real Jacquard cards from Wikimedia Commons are offered on Scan, and **all eight fail** with "peg holes not found", because real cards do not match the demo card layout. The app shows exactly that.
- **The card layout is a guess.** `public/profiles/demo-12x16.json` is an illustrative, unverified demo card (12 hook rows by 16 columns). A real loom's card needs its own measured profile.
- **No loom has been tested with the BMP files.** The files follow the BMP format and are read back by the app. No loom's own file format was available to us.
- **The Hindi text is a draft.** All 540 Hindi strings are marked `reviewed: false`. The full list is `docs/HINDI_REVIEW.md`, and `docs/hindi-review-sheet.csv` is a sheet for a native speaker. Weaving words such as "end" and "pick" vary by region, so those most need a weaver's check.
- **The live camera has been tried once, on a laptop webcam in desktop Chrome.** It has not been tried on a phone or a tablet, and no card has been read through it. The animations have not been checked on real devices either. The tests run in headless Chrome; Firefox, Safari and iOS are not tested.
- **A reader defect is still open** (task 5.18): on sparse or small cards the peg-pair check can reject a good read. It fails safely with `peg-holes-not-found`.
- **The Kiro custom agent and the pre-release steering command were never run inside the IDE.** Their checklists were run by hand, and `docs/KIRO_USAGE.md` says which parts that covers.
- **Photos load as AVIF with no JPEG fallback.**

## Older GIFs

Recorded from the built site before the new look. The Scan GIF reads a generated card image, not a camera photo.

![Weave screen: a sample design weaving pick by pick into cloth](media/weave-sample.gif)

![Scan screen: a printed card is read and one hole is corrected with a tap](media/scan-printed-card.gif)

![Keep screen: the export options, the unverified card profile notice, and the bitmap file being downloaded](media/keep-export.gif)

## What it does

| Step | Status |
|---|---|
| Read one card from an image into a grid of punched and unpunched hook positions | Built (`src/reader`), synthetic images only |
| Convert a card grid to a list of ends and back, through the profile's end order | Built (`src/codec`) |
| Scan a card from an uploaded photo or the live camera, correct a hole by tap, read cards in a batch | Built (`src/ui/screens/scan`). The live camera needs HTTPS and has not been tested on real devices |
| Read a naksha as one line of bits per pick (Code view), step through it with breakpoints, and diff it against a saved design with a plain-text export | Built (`src/codec-view`, `src/ui/screens/code`), the fourth screen, loaded only when opened. Tested in Node and in headless Chrome; not tried on a phone. The Hindi text has not been reviewed |
| Simulate the cloth pick by pick | Built (`src/simulator`), shown on the Weave screen with play, pause, step, scrub, speed and cloth colours |
| Export a bitmap for an electronic Jacquard loom | Built (`src/exporter`), offered on the Keep screen: uncompressed BMP, 1-bit and 8-bit, one pixel per end and one row per pick; reads its own files back. No loom controller has been tested with it |
| Archive designs in the browser | Built (`src/archive`), on the Keep screen: save, list, reopen and delete in IndexedDB. Tested with a fake store in Node, and in headless Chrome (save, hard reload, open and delete) |
| Hindi and English text | Built. The Hindi is a draft: none of its 540 strings has been reviewed by a Hindi speaker |

The card layout is a profile loaded at runtime. The only profile, `public/profiles/demo-12x16.json`, holds ILLUSTRATIVE, UNVERIFIED values for a small demo card (12 hook rows x 16 hook columns). No real card has been measured yet, so the profile is unverified.

### Reader failure reasons

`readCard(profile, pixels)` returns a card grid with the pose it found, or one of these failures. It never throws.

| Reason | Meaning |
|---|---|
| `invalid-profile` | The card profile failed validation. |
| `invalid-image` | The pixel data has a wrong size, length or type. |
| `peg-holes-not-found` | No pair of dark regions matched the peg holes and the card layout. |
| `ambiguous-orientation` | The card could not be told upright from upside down, or the peg diameters and the layout disagree. |
| `card-outside-image` | A hook position falls outside the image. |
| `resolution-too-low` | A punched hole is under 11 px across, so it cannot be sampled reliably. |

### Limits

- Accuracy is measured on synthetic fixtures only. No real card photograph has been tested. See `.kiro/specs/card-codec-and-reader/measurements.md`.
- The card must be upright or upside down within 10 degrees, with no perspective distortion. Mirrored images are not supported. Holes must be darker than the card surface.
- Each peg hole diameter must differ from the punched hole diameter. Profile validation does not enforce this.
- A 2 mm hole needs at least 5.5 px/mm, because the reader refuses punched holes under 11 px.
- The 300 ms reading budget has not been checked on a phone.

### Simulator limits

- One weft per pick (no extra zari wefts on the ground weft).
- One end per hook (no harness tie-up). A horizontal repeat count is supported.
- No face-down weaving.
- Threads are at least 3 px wide.
- `renderFrame` rejects copies of a prepared cloth (`structuredClone`, Web Worker messages).
- The 16 ms per frame budget is unmeasured on a phone. Node figures are in `.kiro/specs/simulator/measurements.md`.

### Exporter options and limits

- `bitDepth`: `1` (default) or `8`.
- `liftColour`: `black` (default) or `white`.
- `pickOrder`: `first-at-top` (default) or `first-at-bottom`.
- `endOrder`: `first-at-left` (default) or `first-at-right`.

Limits:

- Each loom controller may need a specific variant of these options.
- No loom controller has been tested with these files.
- The right lift colour for each controller is unverified. Black is only the default.
- Designs with a missing or damaged card cannot be exported.
- One pixel per end. There is no repeat across the loom width.
- The reader reads only files this exporter writes.

### Known issue (task 5.18, not fixed)

On sparse or small cards, the peg-pair check against the layout can reject a good read. This fails safely with `peg-holes-not-found`. At low resolution it could also pick a wrong peg pair; the 11 px floor hides the measured cases, but the cause is still there.

## Why it matters

Many weave designs exist only as physical punch cards, and those cards wear out. Naqsha reads a card with a camera or a photo so that its design can be checked, kept and sent to an electronic loom. No weaver or card maker has tested it yet.

## How it was built with Kiro

Planning and prompt drafting were done with Claude. **Kiro wrote the code, the specs and the tests.** The author reviewed Kiro's reports, ran checks and made decisions. The full record, with what failed, is in [`docs/KIRO_USAGE.md`](docs/KIRO_USAGE.md) and `docs/BUILD_LOG.md`.

| Kiro feature | Used for |
|---|---|
| **Kiro surfaces** | The Kiro IDE only. No Kiro CLI, Kiro Web or Kiro Crew, and no Kiro powers |
| **Specs** | 19 folders in `.kiro/specs/`: nine full specs with requirements, design and tasks (`card-codec-and-reader`, `simulator`, `exporter`, `app`, `cards-as-code`, `version-history`, `repair-suggestions`, `loom-mcp`, `design-and-ux-pass`), three work lists (`second-pass-run1`, `second-pass-run2`, `judges-kit`) and seven small task lists. Numbered correctness properties exist in seven of the full specs |
| **Steering** | Eight files: product, tech, structure, weaving glossary and testing rules (always loaded), card geometry (loaded only for codec and reader files), and loom-mcp and a pre-release check (included on request) |
| **Property-based tests** | fast-check properties named after the requirement they check. They found real bugs, listed in `docs/KIRO_USAGE.md` |
| **Hooks** | Related tests and typecheck on save (306 log lines, 208 passed and 98 failed during editing); fixture regeneration with a PNG drift check (never seen firing). `npm run check:hooks` shows the log, which is git-ignored and so exists only on the author's machine |
| **MCP** | Context7 for documentation (one recorded use, with no detail), and a custom server, `tools/loom-mcp` (stdio, five tools: `validate_profile`, `read_card_photo`, `render_cloth`, `diff_designs`, `export_bmp`). Its use from the Kiro chat is recorded in `docs/BUILD_LOG.md` |
| **Custom agent** | `.kiro/agents/weave-reviewer.md`. Its checklist was run by hand on a diff of 17,215 added lines (`docs/WEAVE_REVIEW.md`); running the agent itself in the IDE is unverified |
| **Where Kiro stopped** | When a request conflicted with requirement R12.2 of its own spec, Kiro wrote the question to `docs/STUCK.md` and changed nothing. The requirement and the code were then changed together (commit `064a38d`) |

## Architecture

The modules are `codec`, `codec-view`, `reader`, `simulator`, `exporter`, `archive` and `ui` under `src/`. `ui` may import the others; `reader`, `simulator`, `exporter` and `codec-view` import only `codec`; `codec` imports nothing. `tools/loom-mcp` is a separate package built on the same modules. The full rules are in `.kiro/steering/structure.md`.

## Run it locally

Requires Node 22.18 or newer.

```
npm install
npm run dev          # start the dev server
npm run test:run     # run the tests once (npm test watches)
npm run typecheck    # type-check with tsc
npm run build        # type-check, then build to dist/
npm run fixtures     # regenerate the synthetic card images in tests/fixtures/
npm run sample-bmp   # write media/sample-design-1bit.bmp and media/sample-design-8bit.bmp
```

Check the built site locally before you deploy:

```
npm run build        # type-check, then build to dist/
npm run check-bundle # entry chunk under 200 KB gzipped, no absolute URL in dist/index.html
npm run preview      # serve dist/ locally and open the address it prints
```

The built site uses relative paths (`base: './'`), so it works from the root of a host and from a sub-path.

Developer-only photo trial: start the dev server with `npx vite --host`, print `/scripts/photo-trial/print.html` at 100% scale, photograph the printed card from directly above, then open `/scripts/read-photo.html` and choose the photo.

Developer-only simulator preview: start the dev server with `npx vite --host` and open `/scripts/sim-preview.html`.

## Verify it yourself
Five commands check the project. Run them from the repository root. Run times are one measurement on a MacBook with a good connection; yours will differ.
| Command | What it does | What it needs | Run time (measured) | Where the output goes |
|---|---|---|---|---|
| `npm run check:all` | Type-check, the full test suite, build, bundle check, repo hygiene (LICENSE, `.kiro` not ignored, no secrets in tracked files, a README without placeholder wording), then the state of the git working tree. Every step prints PASS, FAIL, SKIPPED or INFO. The spec format validators are SKIPPED because the repo has no command for them. | Node 22.18 or newer, and `npm install` | about 40 seconds | the terminal |
| `npm run check:browser` | It serves the built `dist/` (it runs `npm run build` first if `dist/` is missing) and drives a real headless Chrome through 27 steps: load, Hindi/English switch, the three Try it samples, Keep (save, hard reload, open, delete), BMP and PNG downloads parsed byte by byte, a PNG read back on Scan, a blank image, no horizontal scroll at 320, 390 and 1280 px, theme and header behaviour, the Landing and the home button, Disclosures and navigation, the Scan demo cards, the loom file downloads, the network off, and no Content-Security-Policy violation in the whole run. | Google Chrome or Chromium (set `CHROME_PATH` to its executable if it is not found) | about 3.5 minutes | the terminal, and one screenshot per step in `media/check/` (git-ignored) |
| `npm run check:deployed` | Fetches the published site and checks: HTTP 200 and not a login page, the page title, the JS and CSS assets, and that `profiles/demo-12x16.json` passes `parseCardProfile`. It also prints the response headers. Pass another address with `npm run check:deployed -- <url>`. | Network access | about 4 seconds | the terminal |
| `npm run check:manual` | An interactive walkthrough of the checks no script can do: the live camera on a phone, printing at 100% and measuring with a ruler, a real card photo, the rise-from-darkness look, reduced motion, and the five manual items R8.8, R14.12, R16.5, R23.1 and R23.11. You answer pass, fail or skip for each step. | A person at a terminal (it refuses to run without one), and a phone for most steps | depends on you | your answers are written to `docs/MANUAL_TEST_RESULTS.md` |
| `npm run check:everything` | Runs `check:all`, then `check:browser`, then `check:deployed`, even if an earlier one failed, and prints a summary with PASS, FAIL or SKIPPED and the exit code of each. If Chrome is missing, `check:browser` shows as FAIL with its message. It exits non-zero if any stage failed. Add `--manual` to run `check:manual` last, `--bail` to stop after the first failure, and `--url <url>` to choose the address `check:deployed` checks. Use `npm run check:everything -- --manual --bail`. | everything the stages above need | about 4 minutes without `--manual` | the terminal, plus the places named above |
Two more commands: `npm run test:loom-mcp` runs the 96 tests of the MCP server, and `npm run check:hooks` prints the hook log.

Run times above were measured on 2026-11-29 on the author's MacBook (`check:all` 39 s, `check:browser` 204 s, `check:deployed` 4 s).

What these commands cannot prove:
- They do not use a camera at all, so the live camera is untested by them. It was tried by hand once, on a laptop webcam; a phone camera is untested.
- They do not measure print scale. Only you can print the card at 100% and measure it with a ruler.
- They do not read a photograph of a real card. The card images used are synthetic or printed by this app.
- They do not judge the Hindi text. A native speaker has to review it.
- They do not test a loom or a loom controller. The exported bitmaps are checked against the BMP format, not against a machine.
- `check:browser` uses Chrome only. Firefox, Safari and iOS are not tested.
## Deploy to Vercel

The site is deployed at https://naqsha-ashen.vercel.app/ . The steps below are how to deploy your own copy by hand.

1. Create a Vercel account (the free Hobby plan is enough) and sign in. Connect it to the Git host that holds this repository.
2. In Vercel choose **Add New... > Project** and import this repository.
3. Framework preset: **Vite**. `vercel.json` already states it.
4. Build command: `npm run build`. `vercel.json` already states it.
5. Output directory: `dist`. `vercel.json` already states it.
6. Environment variables: none. Add none. The app has no backend and no API key.
7. Select **Deploy**. Vercel prints the public URL when the build ends. If you deploy your own copy, put its URL in the "Public URL" line near the top of this file.

Visitors need no login, no account and no API key to open the published site. The site makes no request to a third party and has no analytics.

What is not verified:

- Card_Profile values are ILLUSTRATIVE and UNVERIFIED. `public/profiles/demo-12x16.json` is a demo card, not a measured one.
- No loom controller has been tested with the exported bitmaps.

## Prior work and credits

Naqsha is not the first project to read Jacquard punch cards with a camera. It builds on this research:

- *Visual system for punched card reading in textile industry*, 2018. A camera-based system for reading the punched cards of mechanical Jacquard looms. [doi:10.1080/00051144.2018.1456097](https://www.tandfonline.com/doi/full/10.1080/00051144.2018.1456097)
- *Digitization and recognition of Jacquard cards for textile design preservation*, Multimedia Tools and Applications, 2025. A multi-step computer vision method that extracts design information from photos of Jacquard cards. [doi:10.1007/s11042-025-20917-9](https://link.springer.com/article/10.1007/s11042-025-20917-9). Its dataset is published at [ELiRF/telers](https://github.com/ELiRF/telers).

### Fonts

Naqsha ships four font families, and all four are listed here. Each is licensed under the SIL Open Font License 1.1 (SIL OFL 1.1). The fonts are self-hosted: the app loads them from its own site and makes no request to a font service. They are subset to the characters the app uses (Basic Latin, the symbols in the app text, and for Rozha One and Hind the Devanagari block; Newsreader is Latin only, in roman and italic, with its weight and optical size axes fixed at 400 and 36) and saved as woff2 files in `public/fonts/`. The full licence text and copyright notice of each font is in `public/fonts/` next to its woff2 files (`RozhaOne-OFL.txt`, `Hind-OFL.txt`, `IBMPlexMono-OFL.txt` and `Newsreader-OFL.txt`). The source files were taken from the [google/fonts](https://github.com/google/fonts) repository at commit `06bfe0d62a98375cb09c942fa18e68bd32cff057`.

| Font | Designer or foundry | Licence | Obtained from |
|---|---|---|---|
| Rozha One (display text for Devanagari headings, weight 400) | Indian Type Foundry | SIL OFL 1.1 | [google/fonts, `ofl/rozhaone`](https://github.com/google/fonts/tree/06bfe0d62a98375cb09c942fa18e68bd32cff057/ofl/rozhaone) |
| Hind (body text, weights 400 and 700) | Indian Type Foundry | SIL OFL 1.1 | [google/fonts, `ofl/hind`](https://github.com/google/fonts/tree/06bfe0d62a98375cb09c942fa18e68bd32cff057/ofl/hind) |
| IBM Plex Mono (data text, weight 400) | IBM Corp. | SIL OFL 1.1 | [google/fonts, `ofl/ibmplexmono`](https://github.com/google/fonts/tree/06bfe0d62a98375cb09c942fa18e68bd32cff057/ofl/ibmplexmono) |
| Newsreader (headings in Latin text, roman and italic, weight 400) | Production Type | SIL OFL 1.1 | [google/fonts, `ofl/newsreader`](https://github.com/google/fonts/tree/06bfe0d62a98375cb09c942fa18e68bd32cff057/ofl/newsreader) |

### Photos

The Landing shows five photographs from Wikimedia Commons (six AVIF files in `public/photos/`), each under a Creative Commons Attribution licence (CC BY 2.0 or CC BY 3.0) and resized and converted to AVIF by us. The author, title, licence and source link of each one are in [`docs/IMAGE_CREDITS.md`](docs/IMAGE_CREDITS.md), and the footer of the Landing lists the same credits, generated from that file. The authors did not endorse Naqsha. The other pictures (`public/art/`) are drawn by `scripts/make_art.ts` with the app's own card renderer and cloth code.

### Demo video and thumbnail

The video uses material that the app does not ship:

- **Music:** Bombay Summer by Shane Ivers (https://www.silvermansound.com), CC BY 4.0.
- **Photos** from Wikimedia Commons, with author and licence shown on screen. Resized, cropped and given a slow zoom: Philip Nalangan, [Ghat Varanasi](https://commons.wikimedia.org/wiki/File:Ghat_Varanasi.jpg) (CC BY 4.0); Linda Spashett (Storye_book), Bradford Industrial Museum (CC BY 3.0); Robert-brook (CC0); McKay Savage (CC BY 2.0). The card photos are the ones listed in [`public/demo/real-cards/CREDITS.md`](public/demo/real-cards/CREDITS.md).
- **Fonts used only in the video and the thumbnail**, not in the app: Cormorant Garamond, Inter, DM Serif Display, Tiro Devanagari Hindi and Bebas Neue, all SIL OFL 1.1.
- **AI-generated images (Gemini):** one photograph of an elderly weaver holding a torn card, used in the video as an illustration, and the brocade background of the thumbnail. The person is fictional. The punched card and the cloth in the thumbnail are drawn by the app.
- **The terminal clip** replays the real output of a test run (149 test files, 2,184 tests passed). It is not a live screen recording.

No other credits are listed beyond the research, the fonts, the photos and the video material above.

## What is left to do

Nothing below has been done yet.

1. **Read real cards.** Work with weavers or archivists who own cards, measure a real card, write its own profile, and make the reader work on other hole layouts. This also closes the open reader defect (task 5.18).
2. **Test the BMP files on a real electronic Jacquard loom,** and find out which lift colour and order each controller needs.
3. **Get the Hindi reviewed** by a native speaker, with a weaver for the weaving terms. The sheet is `docs/hindi-review-sheet.csv`.
4. **Try it with a weaver, a card maker and an archivist,** and check the targets in the product steering file against what they do.
5. **Test on real devices and other browsers:** the camera on phones and tablets, and Firefox, Safari and iOS. `npm run check:manual` walks through the checks that no script can do, and it has not been run.
6. **Run the Kiro custom agent and the pre-release command inside the IDE,** so that they are seen working where they are meant to work.

## How AI was used

Kiro wrote all of the application code, the specs and the tests. Claude (Anthropic) was used outside Kiro for planning, for drafting the prompts given to Kiro, for reviewing Kiro's reports, for writing this README and the release notes, for preparing the demo files and screenshots, and for helping plan and assemble the demo video. No application code was written by hand or by Claude. The two AI-generated images in the video and thumbnail are named under "Demo video and thumbnail" above.

## License

MIT. See `LICENSE`.
