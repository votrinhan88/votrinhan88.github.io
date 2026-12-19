# AGENTS.md

Guidance for coding agents working in this repository.

## What this is

The author's personal site, published via GitHub Pages: a professional profile plus technical blog posts on AI. Jekyll on the **al-folio** theme, vendored into this repo. This is a writing repo, not a code repo. Nearly every change is content.

## Working in this repo

- Build/preview: `.\serve.ps1` (serves at http://localhost:4000). `.\serve.ps1 -Lan` also serves to the local network and prints the LAN URL. Full setup instructions live in `README.md`.
- Repos: this source repo is private (`votrinhan88.github.io-private`). The public `votrinhan88.github.io` holds only the built site (`gh-pages`) and the giscus comments (Discussions). Never edit the public repo by hand.
- Publish: the author pushes `main`, then runs `.\deploy.ps1`. Agents can't push; hand the author the commands.
- Keep replies and docs lean: propose the minimal version first. If a cut loses something real, say so once and move on.
- Never hand-edit `_site/` (build output) or `vendor/` (gem install path).
- Every file and formatting choice here is intentional. Don't "fix" what looks like an anomaly, such as an odd link, stray formatting, or a file with no obvious purpose. Ask first.

## The al-folio theme

Upstream al-folio lives at `al-folio/`, a git submodule pinned to **v0.14.6** (the last release that ships real files, since `master` moved the theme into private gems). It is excluded from the Jekyll build and is reference-only.

The theme's `_layouts/`, `_includes/`, `_sass/`, `_plugins/`, and `assets/{css,js,fonts,webfonts}` were copied out of that submodule into the repo root. They are **ours now**. Edit them freely, but anything changed there diverges from upstream.

To bump the theme: `cd al-folio && git fetch --tags && git checkout <tag>`, then diff the copied directories against it and port what you want by hand.

Deliberate divergences from upstream, all noted in the files themselves:

- **Gemfile** drops `jekyll-imagemagick` (needs an ImageMagick binary), `jekyll-jupyter-notebook` (needs Python), `jekyll-terser` (needs Node), `jekyll-get-json`, and `jekyll-twitter-plugin`. `imagemagick.enabled` is `false` and `jekyll-minifier` does the JS minification instead.
- **`kramdown.hard_wrap: false`**: posts are written one sentence per line, and GFM would otherwise `<br>` every sentence.
- **No deploy workflow.** `.github/workflows/deploy.yml` is removed. `deploy.ps1` builds `origin/main` locally and pushes `_site/` to the public repo `votrinhan88.github.io` (`gh-pages`), since this source repo is private.

## Pages

`_pages/about.md` is the starting point (`layout: about`, permalink `/`): a short bio, profile photo, socials, news items from `_news/`, selected papers from the bibliography, and the latest posts.

The nav is built from pages with `nav: true`, ordered by `nav_order`. Each has a spec: what the page is for, and what belongs on it.

### _pages/experience.md -> experience (nav_order 1)
Purpose: reader judges what the work produced, not what the role was called.
Include: role, employer, dates, then bullets, each opening with a past-tense verb and landing on a concrete result or number. Older roles collapse into a `<details>` block so recent ones stay visible.

### _pages/education.md -> education (nav_order 2)
Purpose: reader confirms the formal academic credentials and their dates.
Include: degrees with institution, dates, thesis title, and supervisors, plus honours and rank where notable and certifications. Dense factual entries, reverse-chronological, not prose.

### _pages/research.md -> research (nav_order 3)
Purpose: reader understands the research direction and its depth.
Include: projects with dates, the problem, the approach, and measured outcomes. Name the methods: italicize a term on first use, and bold the named method itself. The publication list at the bottom is `{% bibliography %}`, so do not hand-write entries there.

### _pages/publications.md -> publications (nav_order 4)
Purpose: reader finds the papers, with abstracts and BibTeX.
Include: nothing by hand. Everything comes from `_bibliography/papers.bib` via jekyll-scholar. Add a paper by adding a BibTeX entry. `abbr` keys into `_data/venues.yml`, and `selected={true}` promotes it to the about page.

### _pages/achievements.md -> achievements (nav_order 5)
Purpose: reader gets external validation at a glance.
Include: awards, scholarships, and competitive honours with the awarding body, date, and rank or cohort size where it sharpens the claim. One line each, grouped by kind.

### _pages/blog.md -> blogs (nav_order 6)
Purpose: reader browses the writing and picks something to read.
Include: nothing by hand. It is al-folio's paginated listing, and the framing text comes from `blog_name` and `blog_description` in `_config.yml`.

### _pages/beside-ai.md -> beside ai (nav_order 7)
Purpose: reader sees the person: service, community, and things built for their own sake.
Include: academic service, volunteering, and hobbies, grouped by kind, with links to anything public. Lighter than the rest of the site, but still concrete.

`_pages/phd-thesis.md` (`nav: false`) is linked from the education page, not from the nav.

## News

Short one-line items in `_news/`, shown on the about page. `inline: true`, dated, newest first. Paper acceptances, awards, and new research threads: nothing that needs a paragraph.

## Posts

Blog posts live in `_posts/`, named `YYYY-MM-DD-slug.md`, published at `/blogs/:title/`. All posts use `layout: post`. Front matter carries `date`, a one-line `description`, space-separated `tags`, and `categories`. Longer posts add `toc: {sidebar: left}` and `related_posts: true`. Tags and categories listed in `display_tags` / `display_categories` in `_config.yml` surface on the blog front page.

### Pipeline

- Order: `strategic-narrative` first. `consistency-check` as you go. Style passes late (`avoid-ai-writing`, then `authorial-voice`). The author's own read last. Before `authorial-voice`, remind the author to run `avoid-ai-writing`.
- Outline: `<post>.outline.md` next to the post, one bullet per paragraph, 12 words or under. Agents bloat them, so check counts and lengths with `consistency-check` (check 5).
- Papers: cache downloads in gitignored `.papers/`, named `author2026paper` (the footnote key, e.g. `hafner2019dream.pdf`, with its summary in `hafner2019dream.md`). Read the cache before downloading.

### Writing conventions

These hold across all posts. Anything narrower, such as figures, section structure, or how a given post is serialized, is decided per post.

- **One sentence per line.** Never reflow a paragraph into a single wrapped line. Sentence-level lines keep diffs readable and make reordering cheap.
- **Em-dashes are written `---`** (triple hyphen). Markdown renders them as em-dashes. Don't convert them to `—`. They are a deliberate part of the voice, so keep the existing ones and use new ones sparingly.
- **US spelling** (`modeling`, `unlabeled`, `analyze`).
- **Footnotes** carry the citations: `[^n]` markers, full APA-style references collected at the end. Cite a method as `**MethodName**[^key]`: bold on first mention, marker right after the name. For work without a method name, put the marker after the descriptive phrase or the sentence.
- **Bold coins a concept** on first definition (`**compounding error**`). *Italic* stresses a single word or marks a term in passing.
- **Survey and explainer posts cover each method by problem, intuition, and mechanism.** Leave out other models' benchmark numbers and results the argument doesn't need. Keep a formula only where it shows what the model is trained on or optimizes. Bold each named method on first mention, and describe the mechanism instead of dropping an unexplained name (`SimSiam`, `MPPI`). Narrate methods as one story, each appearing because it carries the next step, instead of enumerating them.
- **Math** uses `$...$` inline and `$$` on its own line for display. `$$...$$` is also used *inline*, mid-sentence, wherever the renderer mishandles an expression under single `$`. Both forms appear in the same sentence in existing posts. Leave the existing delimiters alone, and don't normalize `$$` to `$`. MathJax is on site-wide (`enable_math: true`) and handles single-`$` inline math, so no special layout is needed.

## Skills

Skills live in `.agents/skills/<name>/`. `.claude/skills/<name>` holds gitignored junctions into them, because Claude Code reads only `.claude/skills/`. After a fresh clone, recreate the junctions by hand. Edit skills under `.agents/skills/`, not through the junctions.

All are invoked on request.

- `summarize-paper`: files a short structured summary of a paper (arXiv ID, link, or pasted text) in `.papers/`.
- `strategic-narrative`: plans or audits a post's strategy (main question, outline, whether each paragraph serves its section).
- `avoid-ai-writing`: audits and rewrites prose to remove AI writing patterns.
- `authorial-voice`: drafts, edits, or audits blog posts in the author's voice.
- `consistency-check`: scripted checks on a post (footnotes, math fences, equation width, symbols, terms). `--refs` verifies references against arXiv and Crossref.
- `academic-paper-reviewer`: multi-perspective peer review of a draft (CC-BY-NC, trimmed from Imbad0202/academic-research-skills, and self-contained).
- `blog-research`: researches, critiques, outlines, drafts, and revises blog articles.
- `grill-me`: interrogates a plan or decision to stress-test it.
- `handoff`: compacts the session into `.agents/HANDOFF.md` (one file, overwritten) for the next agent.
- `cheap-orchestration`: picks model and effort for subagents with cost and rate limits in mind.
- `sync-harness-setup`: keeps `AGENTS.md` and `.agents/skills/` as the one source for every coding agent.

## Git and tooling

- One branch per post (`blog/<slug>`). Commit in small named chunks as work lands. Squash or rewrite history only when the author says.

## Commits

- `blog:` for post content and the pages that index it. Example: `blog: add world-models-survey post`
- `site:` for profile pages, layouts, and site config. Example: `site: add profile pages and homepage`
- `chore:` for tooling, dependencies, and agent config. Example: `chore: add Gemfile and serve.ps1`

Subject line only, lower case. Name the post or page it touches.

Commit `Gemfile.lock` after any `bundle install`.
