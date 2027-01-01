# Design reset brief

Audit of `redesign-fresh` at commit `5f3b3f2`: source read, production build rendered at 1440px and 360px.
`[draft]` marks copy written during the redesign that the club has not confirmed. Everything else in section 1 comes from the club's notes (`CLB_HT.md`) or the code.

## 1. What to Keep (Structure & Content)

### Identity and copy
- **Name:** CLB Học thuật Khoa Toán - Tin học / Academic Club, Faculty of Mathematics and Informatics. Short: CLB Học thuật.
- **Parent body:** Liên chi Hội Khoa Toán - Tin học. **Email:** `clbhocthuattoantin@gmail.com`
- **Motto (3K):** Khơi nguồn đam mê – Khai phá tri thức – Kết nối học thuật / Sparking passion – Unlocking knowledge – Connecting academia
- **Overview:** `about.overview` in `src/i18n/messages/{vi,en}.js`, reworded from `CLB_HT.md` §1.
- **Khơi nguồn:** Khơi dậy sự tò mò và hứng thú với Toán học, Tin học và nghiên cứu qua những hoạt động gần gũi, thiết thực và đa dạng.
- **Khai phá:** Mở lối đến kiến thức mới và những lĩnh vực chuyên sâu bằng workshop, seminar, cuộc thi học thuật và trải nghiệm thực hành.
- **Kết nối:** Làm cầu nối giữa sinh viên, giảng viên và cộng đồng học thuật, để việc đối thoại và khám phá luôn có người đồng hành.
- **Board 2026–2027:** Nguyễn Ngọc Tuyền, Trần Khôi Nguyên, Võ Trần Đức Huy. Their individual roles are "Trưởng ban", "Phó trưởng ban" and "Phó trưởng ban" correspondingly.
- **Recognition:** yearly Giấy khen from Hội Sinh viên Trường.
- **Signature events:** Mathverse, Mathspace, Math Metric. **Contests, varying by year:** Mobius, Math-it.
- **Annual programs:** Tuyển quân CLB; Ôn thi học kỳ 1 và 2; Workshop hướng dẫn kỹ năng. Descriptions of all events and programs are `[draft]`.
- **Departments:** Chuyên môn, Truyền thông, Hậu cần. Purpose lines `[draft]` are in `src/data/leadership.js`.
- **Paper:** "Chuỗi Markov và ứng dụng" (2026-11-19, vi, 26 min read), the only finished long-form content. Author names are missing.

### Routes
| Path | Purpose |
| --- | --- |
| `/` | Home |
| `/about` | Overview, 3K, recognition, board, departments, contact |
| `/publications`, `/publications/:slug` | Library and reader. The file name is the permanent slug |
| `/contests` | Club activities and contests (labelled "Hoạt động") |
| `*` | Real 404 page and status |

Keep the 301s: `/research` → `/publications`, `/research/:slug` → `/publications/:slug`, `/competitions` → `/contests`.

### Data models (`L` = `{ vi, en }`)
- **Paper front matter:** `title, authors[], date, lang, tags[], abstract`; optional `updated, featured, draft`. Computed: `slug, wordCount, readingTime, toc[]`.
- **Club:** `name L, shortName L, tagline L, description L, email, facebookUrl, meeting L`
- **Member:** `id, name, role L, department, bio L, photo, achievements[], reports[]`
- **Activity:** `id, kind (signature | annual), name, summary L, details L, date, image`
- **Contest:** `id, name, status (upcoming | past | rotating), date, location, prize, summary L, image`
- **Milestone:** `id, date (YYYY or YYYY-MM), title L, text L`

### Functional sections worth carrying over
- **Reader:** table of contents with scroll-spy, progress, heading links, S/M/L text size, related and adjacent papers, print stylesheet, error-report link.
- **Library:** diacritic-insensitive search, sort, and filters stored in the URL.
- **Site-wide:** VI/EN toggle (default `vi`, persisted), per-page metadata, RSS, skip link, focus handling, reduced motion.

### Code to copy (paths inside `club-website/`)
`redesign-fresh` was never pushed and `main` has only older versions of a few of these files. Copy these files, or tag `5f3b3f2`, **before** deleting the branch.
- `src/content/papers/`, `src/data/`, `src/i18n/`, `src/lib/` (drop `artwork.js`, `markov.js` and its test), `src/hooks/` (drop `useMarkovWalk.js`).
- `src/navigation.js`, `src/config/site.js`, `vite.config.js`, `package.json` and its lockfile: the hooks and the build plugins depend on them.
- `vite-plugins/`: Markdown → validated front matter, MathJax 4 SVG, Shiki, per-route HTML, RSS, with tests. The Shiki theme is tied to the old flavor.
- `vercel.json`, `public/_redirects`, `public/robots.txt`; from the repo root, `guide.md` and `templates/paper-body.md`.
- Rewrite from zero: `src/styles/`, `src/ui/`, `src/features/`, `src/pages/`. Salvage reader behavior, not its markup or styling. `styles/math.css` is the exception: the MathJax output needs its sizing and overflow rules.

### Still needed from the club
Facebook URL, logo, board roles and photos, department heads, event photos/dates/descriptions, award photos, paper authors, meeting place.

## 2. Extracted Tokens (For Reference)

Record of the old system, not a starting point.

- **Fonts:** JetBrains Mono 400/500/600/700 (UI, headings, labels, code); Be Vietnam Pro 400/400i/700 (prose).
- **Type:** display `clamp(2.25rem, 5vw, 3.75rem)`/1.08; h2 1.75rem; h3 1.25rem; UI 0.9375rem; small 0.8125rem; prose 1.1875rem desktop, 1.0625rem mobile, line-height 1.8.

| Role (Catppuccin Mocha) | Hex | Role | Hex |
| --- | --- | --- | --- |
| Page | `#1e1e2e` | Accent, pink | `#f5c2e7` |
| Sunken, footer | `#181825` | Accent 2, mauve | `#cba6f7` |
| Card | `#313244` | Focus, lavender | `#b4befe` |
| Raised | `#45475a` | Prose link, blue | `#89b4fa` |
| Text | `#cdd6f4` | Danger | `#f38ba8` |
| Body text | `#bac2de` | Success | `#a6e3a1` |
| Muted | `#a6adc8` | Gold | `#f9e2af` |
| Subtle, silver | `#9399b2` | Bronze | `#fab387` |

- **Breakpoints:** 30, 40, 48, 57, 64 and 72rem. 48rem (tab bar → top nav) and 64rem (multi-column) do most of the work.
- **Layout:** page 72rem; reader sidebar 16rem; library sidebar 15rem; toolbar 3.5rem; tab bar 4rem; gutters 1.5rem, 1rem on mobile.
- **Spacing:** sections 6rem, 4.5rem on mobile; section header 2rem; grid gap 1.25rem; card padding 1.25–2.5rem.
- **Radii:** 8 / 12 / 16 / 22 / 999px; 26 and 36px where squircles are supported.
- **Motion:** 150 and 220ms, `cubic-bezier(0.2, 0.8, 0.2, 1)`.

## 3. What Failed / Hard Bans (Do Not Repeat)

### Generic
1. **Diagnosis:** the look is a stock editor theme plus macOS app parts; nothing in it belongs to this club. **Never** adopt an off-the-shelf theme as the brand, or imitate an operating system.
2. **Diagnosis:** about 98% of text elements on Home are monospace, so a student club reads like a terminal. **Never** use monospace outside code and tabular data.
3. **Diagnosis:** stacked Vietnamese marks (ề, ỗ, ầ, ể) clot into a bar in JetBrains Mono at UI and heading sizes. **Never** approve a font before checking "Về, nổi bật, Kết nối, truyền thống" at 13, 15, 28 and 60px.
4. **Diagnosis:** nearly every section is heading, grey subtitle, then a rounded card or card grid, 6rem apart. **Never** give two consecutive sections the same layout, or use a card when spacing or a rule would do.
5. **Diagnosis:** pink, mauve and lavender are nearly the same lightness (1.1–1.3:1 between neighbours), so accents blur together. **Never** use more than one accent, or a gradient as decoration.
6. **Diagnosis:** the About hero is an empty purple gradient up to 32rem tall, and no content page contains a photo. **Never** fill space with gradients, generated line art or stock 3D renders. No real image means a typographic layout.

### Cluttered
7. **Diagnosis:** the Home hero sets a diagram, matrix, three bars, three controls and a footnote against the club's name. It explains Markov chains before the club. **Never** put more than one idea and two actions in the first screen.
8. **Diagnosis:** the library shows 7 filter checkboxes, a sort menu and a view switch for 1 paper. **Never** ship filters, sort or view modes until the content needs them (start at 12 papers).
9. **Diagnosis:** the same board tree fills Home and About; events repeat on Home and Activities. **Never** show the same full section on two pages. Home gets a teaser.
10. **Diagnosis:** about two thirds of Home's text elements are 13px or smaller, beside a 60px title. **Never** set readable text below 15px, or jump from display to tiny with no middle step.
11. **Diagnosis:** pills are used for buttons, nav, tags, search, sort, toggles and sample labels, so nothing signals what is clickable. **Never** give static labels the shape of controls.

### Broken
12. **Diagnosis:** Home shows 11 "Nội dung mẫu" badges, including invented medal winners; all 5 event cards are samples. **Never** render placeholders in production. Missing data hides the element or section.
13. **Diagnosis:** the club asked for a 3-person board and no member achievements. The site shows a 6-person tree with assumed ranks, and a "Thành viên nổi bật" section. **Never** override `CLB_HT.md` or invent facts about people.
14. **Diagnosis:** visitors read internal notes such as "roles are provisional" and "fanpage link coming soon". **Never** publish project status as site copy.
15. **Diagnosis:** cards are only 1.3:1 against the page and the footer 1.07:1, so hierarchy rests on faint borders. **Never** rely on near-identical dark greys to separate content.
16. **Diagnosis:** `72ch` gives about 90 characters per line in the reader. **Never** trust `ch`; measure real Vietnamese text and keep it to 60–75 characters.
17. **Diagnosis:** the club name breaks as "Khoa Toán - / Tin học", leaving a dangling dash. **Never** ship a headline without setting its line breaks at 360, 768 and 1440px.
18. **Diagnosis:** on phones Home is about 7 screens, mostly samples, under two fixed bars. **Never** stack fixed bars on mobile, or ship a long page of thin content.

## 4. Reset Direction

Fill in before writing any CSS.

- **One-sentence concept:** `The web for displaying information about the club, exhibitions (scientific paper) of club members and host club online competitions.`
- **Primary audience and the one thing they should do:** `Fellow students on university and math/ science enthusiasts`
- **Should feel like / must not feel like:** `` / `[TODO]`
- **References (3 max, with what to take from each):** `[TODO]`
- **Signature element:** `[TODO]`
- **Color mode:** `[TODO: light / dark / both]`
- **Palette:** background `[TODO]`, surface `[TODO]`, text `[TODO]`, muted `[TODO]`, border `[TODO]`, single accent `[TODO]`
- **Typography:** display `[TODO]`, body `[TODO]`, code `[TODO]`, scale `[TODO]` (must pass ban 3)
- **Layout:** grid `[TODO]`, page width `[TODO]`, spacing scale `[TODO]`, radius `[TODO]`, breakpoints `[TODO]`
- **Imagery:** source `[TODO]`, treatment `[TODO]`
- **Motion:** `[TODO]`
- **Home sections, in order:** `[TODO]`
- **Launch scope (only sections with real content today):** `[TODO]`
