# Acquiry Archive landing page brief (plain text for AI tools)

Images: https://acquiry.github.io/archive-brief/img/ (overview.png, live-run.gif, live-run.mp4, screenshots)
Interactive demo: https://acquiry.github.io/archive-brief/demo/



---

# Prompt to paste into v0

Attach these with the prompt:
- `00 Platform at a glance.png`
- `screenshots/desktop/01 Live run dashboard (first screen).png`
- `screenshots/desktop/05 Owner questions (first screen).png`
- `screenshots/desktop/08 Deliverables and manifest (first screen).png`
- `animation/Live run dashboard - animated.gif`
- `brand/Acquiry logo (white, for dark backgrounds).png`

---

Build a single-page marketing landing page for **Acquiry Archive**, a product by Acquiry (acquiry.com).

**What it is.** Acquiry Archive turns a professional-services firm's file archive into a licence-ready dataset. Typical
firms are engineers, architects and surveyors. Their archives hold decades of drawings, calculations and models. Data
buyers, including AI and data companies, will license those files, but only with proof of what is in the package and
who made it. The app runs on the firm's own computer. It is read-only and nothing is uploaded. It reads every file
once and fingerprints it (SHA-256). It separates the firm's own work from material received from others, and asks the
owner a short list of plain questions. It then produces a frozen, fingerprinted package that a buyer can check file by
file.

**Audience.** Directors of engineering, architecture and surveying firms, plus data buyers. Tone: calm, precise and
confident. Premium B2B, like Linear, Stripe or Vercel marketing pages, not a startup template.

**Brand.**
- Colours: navy #0B1729 (sidebar, dark bands), blue accent #086AD8, page #F5F7FA, ink #0D1B2E, muted #66768C, lines
  #E3E8EF.
- Outcome colours, used as data marks only:
  - Include #0B8A5F
  - Review #C98A0B
  - Third-party #C93C3C
  - Held #6A4FD8
  - Not for sale #7A879A
- Type: Inter or Geist, with tabular numbers. Use the attached white wordmark on navy.

**Sections, in order** (the copy is in `02 Product brief and copy.md`; use it as written):
1. **Hero (navy).** Headline, subhead and two buttons ("Book a walkthrough", "See how it works"). On the right, a
   **live, animated recreation of the run dashboard** (see the motion spec in `03 Design system and motion.md`):
   - a big percentage counting up;
   - a progress bar;
   - five step dots (Check, List, Fingerprint, Sort, Package) with the active one pulsing;
   - a speed sparkline scrolling left;
   - "time left" ticking down;
   - a monospace "now reading" line cycling through file paths;
   - log lines appearing at the bottom.

   Build it in React with state and timers, not as an image.
2. **Trust strip:** Read-only · Runs on your computer · Nothing uploaded · Every file fingerprinted · Every decision
   recorded.
3. **The problem:** three short cards.
4. **How it works:** six numbered steps on a horizontal timeline, each with a small cropped screenshot from the attached
   images: Set up, Read, Sort, Owner questions, Package, Verified copy.
5. **Platform tour:** tabs or a sticky scroll with five stops (Live run, Questions, Review, Rules, Deliverables). Each
   stop has a large framed screenshot (macOS-style window chrome, soft shadow) and two lines of copy.
6. **Where everything went:** an animated horizontal stacked bar that fills in the six outcome colours, with a legend.
   Use the numbers in the brief.
7. **Built for evidence (technical proof):** a dark navy section. A 3×2 grid of proof points with big numbers, then a
   code-style "manifest fingerprint" line typed out character by character.
8. **Case study:** anonymised large-archive figures as big counters (from the brief).
9. **For buyers:** what the buyer receives (manifest, inventory, data profile, verified copy).
10. **FAQ:** six questions.
11. **Final CTA (navy)** and footer.

**Requirements.**
- Fully responsive. The hero dashboard stacks under the copy on mobile.
- Respect prefers-reduced-motion: show the dashboard frozen at 43%.
- Counters animate once when they scroll into view.
- No stock photos, no emoji, no gradients beyond a subtle navy radial glow behind the hero dashboard.
- Every number shown must come from the brief.


---

# Acquiry Archive: product brief and landing page copy

## In one line
Turn a company's archive into a licensable dataset: read-only, on the owner's own computer, with every file
fingerprinted and every decision recorded.

## Who it's for
- **Archive owners:** directors of engineering, architecture, building services, civil and surveying firms (presets
  exist for each, plus a general one) sitting on 10–30 years of project files.
- **Data buyers:** organisations licensing professional datasets, who need provenance they can verify.
- **Acquiry:** runs the engagement end to end with the owner.

---

## Landing page copy (use as written)

### Hero
**Headline:** Your archive is worth something. Prove it, file by file.

**Subhead:** Acquiry Archive reads a firm's entire project archive on its own computer, separates the firm's own work
from everything it received from others, and builds a fingerprinted package a buyer can verify. It's read-only and
nothing is uploaded.

**Buttons:** Book a walkthrough · See how it works

**Trust strip:** Read-only · Runs on your computer · Nothing uploaded · Every file fingerprinted · Every decision recorded

### The problem
1. **Decades of value, no proof.** Drawings, calculations and models from thousands of projects, mixed in with
   architects' sets, contractors' shop drawings, backups and duplicates.
2. **Buyers need certainty.** A licence needs to say exactly what is included, who made it and what was left out.
3. **Manual review doesn't scale.** A million files can't be checked by hand, and a sample proves nothing about the rest.

### How it works
1. **Set up in five steps.** The client, the names the firm trades under, its industry, the archive folders and the
   reading options.
2. **Read once, read-only.** Every file is listed, then read once and given a SHA-256 fingerprint. Copies are counted
   once. Files already ruled out by folder or name are set aside without being opened.
3. **Sort every file.** Each file gets exactly one outcome, with the rule that decided it and the reason. Folder
   conventions, the firm's numbering, other firms' numbering and organisation names printed inside documents all count.
4. **The owner decides the grey areas.** The doubts become a short list of plain questions, such as "Is this firm you?"
   or "Whose work is in folders named X?". The answers apply across the whole archive in minutes, and nothing is read
   again.
5. **A package a buyer can verify.** A frozen manifest with a fingerprint for every file, a project inventory for the
   provenance schedule, an exclusions summary and a buyer data profile. Projects appear as codes, never names.
6. **Copied and checked.** The package is copied to the delivery drive and every file is checked against its fingerprint
   as it goes.

### Platform tour (one line each)
- **Live run:** progress, time left, speed, the file being read and the run log. It survives restarts and power cuts.
- **Questions:** grey areas as one-click decisions.
- **Review:** every file accounted for, every rule and how much it decided, a per-project override, and search.
- **Rules:** industry presets you can read, edit and test. Type any path to see which rule decides it.
- **Deliverables:** the manifest fingerprint, a category × period table, buyer files and owner-only files.

### Where everything went (six outcomes)
- **Include:** the owner's own work. Licensable.
- **Review:** a real doubt for the owner to answer.
- **Third-party:** another party's work (received folders, other firms' numbering or names, installers).
- **Held:** sensitive (security or critical-infrastructure projects, mailboxes). Never licensed without clearance.
- **Not for sale:** business and staff records, backups, junk.
- **Unreadable:** reported, never licensed.

### Numbers for the "Where everything went" bar
Use the case-study archive: unique files by size, after the director's answers (first version of the tool, which had
four outcomes; "Held" was added later).

| Outcome | Files | Size |
|---|---|---|
| Include | 555,531 | 845.6 GB |
| Review | 7,685 | 8.7 GB |
| Third-party | 529,002 | 901.3 GB |
| Not for sale | 81,727 | 109.6 GB |
| Unreadable | 0 | 0 |

Caption: "In this archive, fewer than half the bytes were the firm's own work. Knowing which half is the product."

### Built for evidence (technical proof points)
- **Read-only by design.** Source files are only ever opened for reading. An automated test checks that every byte and
  timestamp of the source is unchanged after a full run.
- **Every file accounted for.** Every run checks that read + set aside + empty + unreadable = found. Every file has
  exactly one outcome.
- **Fast without risk.** Rules are evaluated in three values (yes / no / unknown), so a file is only left unread when
  its exclusion is already certain. Anything that could be licensed is always read in full.
- **Survives anything.** Progress is saved continuously and survives power cuts. A watchdog restarts a frozen run, and
  the run pauses if the server drops out. After a restart it carries on from the last finished file.
- **Reproducible.** The same inputs always give the same manifest fingerprint.
- **Local-only.** No cloud, no outside software, no uploads. The app answers only on the computer it runs on.

### Case study: first engagement (anonymised)
A structural engineering firm's archive. These figures come from the first version of the tool.

| Figure | Value |
|---|---|
| Files found | **1.55 million** (2.04 TB), listed in 28 minutes |
| Set aside without reading (already excluded by folder or name) | **481,401 files** (714 GB) |
| Read and fingerprinted | **1,056,735 files**; 0 unreadable |
| Main reading pass | **10.3 hours** for 1.25 TB |
| Duplicate copies found and counted once | **374,974** (173 GB) |
| Excluded as other parties' work | **529,002 files** (901 GB) |
| Licence-ready package | **558,799 unique files, 807 GB, 1,651 projects** |
| CAD and BIM files | **30,327** |
| Distinct drawing sheets | **12,213** |
| Re-sorting after the director's decisions | about **3 minutes** |

> Get the client's OK before publishing these, even anonymised.

### For buyers
- **Manifest:** one row per file (project code, period, category, format, size, SHA-256), plus the fingerprint of the
  manifest itself.
- **Project inventory:** ready for a provenance schedule.
- **Exclusions:** what was left out and why.
- **Buyer data profile:** category × period table, size by category, files by year, and how the package was built.
- **Verified copy:** a delivery drive where every file has been checked against the manifest.

### FAQ
- **Does any data leave our office?** No. The app runs on your computer and reads your archive in place. Nothing is
  uploaded.
- **Can it change or delete our files?** No. It only ever reads them. Its own working files are kept in a separate
  folder.
- **How long does it take?** In the first engagement, listing a 2 TB archive took under half an hour and reading it about 10 hours over an office
  network. Run it overnight or over a weekend; a speed limit keeps the server usable in office hours.
- **What if the power goes out?** It carries on from the last save when it starts again.
- **How does it know what's ours?** Your names and short names, your folder habits and numbering, other firms'
  numbering, and names printed inside documents. Where it's unsure, it asks you.
- **What does a buyer see?** Project codes, categories, periods, sizes and fingerprints: no project or client names
  unless the licence allows it.

### Final CTA
**Headline:** Find out what your archive is worth.
**Subhead:** A walkthrough takes 20 minutes. A first read runs overnight.
**Button:** Book a walkthrough
**Contact:** jb@acquiry.com

---

## Product facts (for accuracy)
- Name: Acquiry Archive 1.0. Windows launcher plus Mac/Linux. Python standard library only.
- Industry presets: structural engineering, architecture, building services (MEP), civil, surveying, general
  professional services.
- Text is read from PDFs and Office files (names in title blocks, letterheads and document properties). ZIP contents
  are checked.
- Options:
  - fast or thorough mode;
  - number of reading threads;
  - gentle mode (speed limit);
  - an online progress copy saved to a synced folder;
  - leave formats out of the package;
  - include cleared held material;
  - replace project names with codes.
- 12 automated tests, including one confirming the source is unchanged after a full run.
- The screenshots come from the app running on fictional test archives. The running dashboard in the web demo is
  simulated at 60× speed.


---

# Design system and motion

The landing page should look like the product. Values below are taken from the app's own stylesheet
(`reference-ui/app.css`).

## Colour
| Token | Hex | Use |
|---|---|---|
| Navy | #0B1729 | Sidebar, hero and dark bands |
| Navy 2 / 3 | #13233B / #1E3150 | Hover, active nav, borders on navy |
| Muted on navy | #8FA1BA | Secondary text on navy |
| Page | #F5F7FA | Light section background |
| Card | #FFFFFF | Cards, border #E3E8EF, radius 10px, shadow `0 1px 2px rgba(13,27,46,.05), 0 4px 16px rgba(13,27,46,.04)` |
| Ink | #0D1B2E | Text |
| Muted | #66768C | Secondary text |
| Accent | #086AD8 | Buttons, progress, links; tint #E9F2FD |
| Include | #0B8A5F | Outcome |
| Review | #C98A0B | Outcome |
| Third-party | #C93C3C | Outcome |
| Held | #6A4FD8 | Outcome |
| Not for sale | #7A879A | Outcome |
| Unreadable | #2B3442 | Outcome |

## Type
- Inter (or Geist / system UI); tabular numbers everywhere.
- Eyebrows: 11px uppercase, tracking 0.12em, muted.
- Big progress number: 76px, weight 300, tracking -0.04em, with a small "%" in muted.
- Monospace (paths, log, hashes): ui-monospace / JetBrains Mono, 12–13px.

## Components seen in the app
- **Step tracker:** 5 dots on a 2px line. Done dots are filled with the accent; the active dot is a ring with a 4px
  accent-tint halo; future dots are grey.
- **Status pill:** Running (green tint, pulsing dot), Finished (blue tint), Stopped (amber tint).
- **Stat tile:** eyebrow, a 26px number, then a muted line.
- **Stacked outcome bar:** 14px tall, 2px gaps between segments, legend in three columns.
- **Question row:** a blue uppercase kind label, a bold title, a muted detail line, up to 3 example paths in mono, and
  a segmented control on the right.
- **Manifest fingerprint:** mono text on navy, in a code block.

## Motion: the running dashboard (hero)
Reference: `animation/Live run dashboard - animated.gif` / `.mp4`, with numbers in `animation/running-state-keyframes.json`.

- **Loop length:** about 20 s, from 42% to 99%, then fade and restart (or hold at 100% with the "Finished" pill).
- **Percent:** counts up smoothly with tabular digits, never jumping more than 1 at a time.
- **Progress bar:** the width eases with a 600ms transition.
- **Fingerprint step:** the line between the Fingerprint dot and the Sort dot fills with the accent in step with the
  fingerprint percentage. When it reaches 100%, the Sort dot becomes active, then Package, then all are done.
- **Speed sparkline:** 48 points, area fill #E9F2FD with a 1.8px accent line. A new point every second, scrolling left.
  Values stay between 37 and 44 MB/s.
- **Time left:** counts down. When it is under 90 minutes, show minutes ("38m").
- **Now reading:** a mono line that swaps path every 400–700ms (examples in the JSON).
- **Log:** a new line every 2 seconds slides up from the bottom; keep the last 6 lines.
- **Running pill:** a dot pulse at 1.6s.
- **Reduced motion:** a static frame at 43% (see `screenshots/desktop/01 Live run dashboard (first screen).png`).

## Other motion
- Counters count up once when scrolled into view (about 1.2s, ease-out).
- The outcome bar's segments grow left to right, staggered by 120ms.
- The manifest fingerprint types out at about 40 characters a second, followed by a blinking caret.
- Screenshots in the platform tour sit in a window frame (12px radius, three grey dots, large soft shadow) and
  cross-fade between tabs.
