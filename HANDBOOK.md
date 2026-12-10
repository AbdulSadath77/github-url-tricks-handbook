# The GitHub URL Tricks Handbook

By Abdul Sadath · December 2026

&#91;image: Cover: The GitHub URL Tricks Handbook, by Abdul Sadath\]

Every URL trick, domain swap, shortcut and API endpoint worth knowing, in one place. Placeholders: `OWNER` = user or org, `REPO` = repository, `BRANCH` = branch or tag (usually `main`), `PATH` = file or folder path, `SHA` = commit hash.

Third-party sites come and go. If one breaks, check that project’s own page.

## 1. Domain swaps: AI and LLM context

| Tool | How | What it gives |
| --- | --- | --- |
| GitIngest | `github.com` → `gitingest.com` (or replace hub with ingest) | Whole repo as one LLM-ready text digest. Private repos work through the CLI or package with a token. Also a pip package: `pip install gitingest` |
| uithub | `github.com` → `uithub.com` | Filterable, prompt-ready repo view with token counts. Also has a CLI (npm install -g uithub) |
| DeepWiki | `github.com` → `deepwiki.com` | AI-generated docs, architecture notes and Q&A. Free for public repos; private repos need a Devin account. Free public MCP endpoint: mcp.deepwiki.com/mcp |
| GitMCP | `github.com` → `gitmcp.io` | Remote MCP server that serves the repo’s docs (README, llms.txt) to AI tools. GitHub Pages sites use OWNER.gitmcp.io/REPO, and gitmcp.io/docs lets the AI pick any repo on demand |
| Zread | `zread.ai/OWNER/REPO` | AI-generated guide and docs for a repo. Swapping github.com for zread.ai keeps the full path, so tree and file URLs work too |
| Repomix | `npx repomix --remote OWNER/REPO` | Packs a repo into one AI-friendly file (CLI, not a URL swap) |

## 2. Domain swaps: visualize and analyze

| Tool | URL | What it gives |
| --- | --- | --- |
| GitDiagram | `gitdiagram.com/OWNER/REPO` | Architecture diagram from the repo |
| Star History | `star-history.com/#OWNER/REPO` | Star growth chart |
| Star History SVG | `api.star-history.com/svg?repos=OWNER/REPO&type=Date` | Embeddable star chart |
| OSS Insight | `ossinsight.io/analyze/OWNER/REPO` | Repo analytics, contributors, trends |
| Git History | `github.githistory.xyz/OWNER/REPO/blob/BRANCH/PATH` | Scrub through a file’s history like a video |
| GitHub Skyline | `gh skyline --user USER --year 2025` | 3D-printable model of a year of contributions, made with GitHub’s gh-skyline CLI extension. The old skyline.github.com web app is reported down |
| Sourcegraph | `sourcegraph.com/github.com/OWNER/REPO` | Code search and navigation |

## 3. Open in an editor or cloud IDE

| Tool | URL | Notes |
| --- | --- | --- |
| github.dev | `github.dev/OWNER/REPO` or press `.` on any repo page | VS Code in the browser, edit and commit |
| github1s | `github1s.com/OWNER/REPO` | Read-only VS Code in the browser (also gitlab1s.com and npmjs1s.com) |
| vscode.dev | `vscode.dev/github/OWNER/REPO` | Full web VS Code |
| Codespaces | `github.com/codespaces/new?repo=OWNER/REPO` | Full cloud dev environment |
| Ona (formerly Gitpod) | `app.ona.com/#https://github.com/OWNER/REPO` | Cloud workspace |
| StackBlitz | `stackblitz.com/github/OWNER/REPO` | Run web projects in the browser |
| CodeSandbox | `codesandbox.io/s/github/OWNER/REPO` or `githubbox.com/OWNER/REPO` | Import into CodeSandbox |
| Replit | `replit.com/github.com/OWNER/REPO` | Import and run |
| Desktop VS Code | `vscode://vscode.git/clone?url=https://github.com/OWNER/REPO` | Clone straight into VS Code |
| GitHub Desktop | `x-github-client://openRepo/https://github.com/OWNER/REPO` | Open in GitHub Desktop (add ?branch=NAME for a branch). Only open these links from sources you trust |

## 4. Notebooks

| Tool | URL |
| --- | --- |
| Google Colab | `colab.research.google.com/github/OWNER/REPO/blob/BRANCH/FILE.ipynb` |
| nbviewer | `nbviewer.org/github/OWNER/REPO/blob/BRANCH/FILE.ipynb` |
| Binder | `mybinder.org/v2/gh/OWNER/REPO/BRANCH` |

## 5. CDNs and serving files from a repo

| Tool | URL | Notes |
| --- | --- | --- |
| Raw | `raw.githubusercontent.com/OWNER/REPO/BRANCH/PATH` | Plain file, served as text |
| jsDelivr | `cdn.jsdelivr.net/gh/OWNER/REPO@TAG/PATH` | Real CDN, versioned by tag or commit, use `@latest` for newest |
| jsDelivr data | `data.jsdelivr.com/v1/package/gh/OWNER/REPO` | JSON list of versions and files |
| raw.githack | `raw.githack.com/OWNER/REPO/BRANCH/index.html` | Serves HTML, JS and CSS with correct content types |
| Statically | `cdn.statically.io/gh/OWNER/REPO/BRANCH/PATH` | Another CDN |
| esm.sh | `esm.sh/gh/OWNER/REPO` | Import a GitHub repo as an ES module |
| HTMLPreview | `htmlpreview.github.io/?FILE_URL` | Render an HTML file from a repo in the browser. It uses a free CORS proxy, so enter nothing sensitive in pages you preview |
| GitHub Pages | `OWNER.github.io/REPO` | Hosted site from the repo, user site is `OWNER.github.io` |

## 6. One-click deploy links

| Platform | URL |
| --- | --- |
| Vercel | `vercel.com/new/clone?repository-url=https://github.com/OWNER/REPO` |
| Netlify | `app.netlify.com/start/deploy?repository=https://github.com/OWNER/REPO` |
| Heroku | `heroku.com/deploy?template=https://github.com/OWNER/REPO` |
| Render | `render.com/deploy?repo=https://github.com/OWNER/REPO` |

## 7. Built-in GitHub URL tricks

### 7.1 Viewing files and code

| Trick | URL or suffix |
| --- | --- |
| Highlight lines | `...blob/BRANCH/PATH#L10-L20` |
| Permalink | Press `y` on a file to swap the branch for the commit SHA |
| Raw redirect | `github.com/OWNER/REPO/raw/BRANCH/PATH` or `?raw=true` |
| Show markdown source | `...README.md?plain=1` (add `#L5` to link a source line) |
| Blame | `github.com/OWNER/REPO/blame/BRANCH/PATH` |
| File history | `github.com/OWNER/REPO/commits/BRANCH/PATH` |
| Find file by name | `github.com/OWNER/REPO/find/BRANCH` (or press `t`) |
| Search inside the repo | `github.com/OWNER/REPO/search?q=term` |
| Folder view | `github.com/OWNER/REPO/tree/BRANCH/PATH` |
| Browse a past commit | `github.com/OWNER/REPO/tree/SHA` |
| Hide whitespace in diff | add `?w=1` |
| Split or unified diff | add `?diff=split` or `?diff=unified` |

### 7.2 Downloads

| Trick | URL |
| --- | --- |
| Branch as zip | `github.com/OWNER/REPO/archive/refs/heads/BRANCH.zip` |
| Tag as zip | `github.com/OWNER/REPO/archive/refs/tags/TAG.zip` |
| Commit as zip | `github.com/OWNER/REPO/archive/SHA.zip` |
| Tarball | replace `.zip` with `.tar.gz` |
| API zipball | `api.github.com/repos/OWNER/REPO/zipball/BRANCH` |
| Latest release page | `github.com/OWNER/REPO/releases/latest` |
| Latest release asset | `github.com/OWNER/REPO/releases/latest/download/FILE` |
| One folder only | `download-directory.github.io/?url=FOLDER_URL` |

### 7.3 Commits, diffs and compare

| Trick | URL |
| --- | --- |
| Commit as patch | `github.com/OWNER/REPO/commit/SHA.patch` |
| Commit as diff | `github.com/OWNER/REPO/commit/SHA.diff` |
| PR as patch or diff | `github.com/OWNER/REPO/pull/N.patch` or `.diff` |
| PR files and commits | `/pull/N/files`, `/pull/N/commits` |
| Compare refs | `/compare/main...feature` |
| Compare across forks | `/compare/main...OTHERUSER:branch` |
| Compare two tags | `/compare/v1.0...v2.0` |
| Start a PR from the URL | `/compare/main...feature?expand=1` |
| Commits by author | `/commits/BRANCH?author=NAME` |
| Commits in a date range | `/commits/BRANCH?since=2025-01-01&until=2025-06-30` |

### 7.4 Create and edit from the URL

| Trick | URL |
| --- | --- |
| New file | `github.com/OWNER/REPO/new/BRANCH` |
| Edit a file | `github.com/OWNER/REPO/edit/BRANCH/PATH` |
| Upload files | `github.com/OWNER/REPO/upload/BRANCH` |
| Fork | `github.com/OWNER/REPO/fork` |
| Use a template repo | `github.com/OWNER/REPO/generate` |
| New issue with prefilled fields | `/issues/new?title=Bug&body=Details&labels=bug&assignees=USER` |
| New issue from a template | `/issues/new?template=bug_report.md` |
| New repo from a template | `github.com/new?template_name=REPO&template_owner=OWNER` |
| Import a repo | `github.com/new/import` |

### 7.5 Repo pages worth bookmarking

| Page | URL suffix |
| --- | --- |
| Activity summary | `/pulse` |
| Contributors graph | `/graphs/contributors` |
| Commit activity | `/graphs/commit-activity` |
| Code frequency | `/graphs/code-frequency` |
| Forks network | `/network` and `/network/members` |
| Dependencies | `/network/dependencies` |
| Dependents | `/network/dependents` |
| Stargazers, watchers, forks | `/stargazers`, `/watchers`, `/forks` |
| Branches and tags | `/branches`, `/branches/all`, `/tags` |
| Labels and milestones | `/labels`, `/milestones` |
| Releases | `/releases`, `/releases/tag/TAG` |
| Actions | `/actions`, `/actions/workflows/FILE.yml` |
| Security | `/security`, `/security/advisories` |
| Community health | `/community` |
| Wiki, discussions, projects | `/wiki`, `/discussions`, `/projects` |
| Traffic (owners only) | `/graphs/traffic` |

### 7.6 User and org pages

| Trick | URL |
| --- | --- |
| Avatar | `github.com/USER.png` (add `?size=200`) |
| Public SSH keys | `github.com/USER.keys` |
| Public GPG keys | `github.com/USER.gpg` |
| Activity feed | `github.com/USER.atom` |
| Starred repos | `github.com/USER?tab=stars` |
| Other tabs | `?tab=repositories`, `?tab=followers`, `?tab=following`, `?tab=packages`, `?tab=projects` |
| Contributions in a range | `github.com/USER?from=2025-01-01&to=2025-12-31` |
| Org people | `github.com/orgs/ORG/people` |
| Org repos | `github.com/orgs/ORG/repositories` |
| Sponsor page | `github.com/sponsors/USER` |
| Your PRs | `github.com/pulls` |
| Your issues | `github.com/issues` |
| Notifications | `github.com/notifications` |
| Your codespaces | `github.com/codespaces` |

### 7.7 Feeds (Atom)

| Feed | URL |
| --- | --- |
| Commits on a branch | `github.com/OWNER/REPO/commits/BRANCH.atom` |
| Releases | `github.com/OWNER/REPO/releases.atom` |
| Tags | `github.com/OWNER/REPO/tags.atom` |
| User activity | `github.com/USER.atom` |

### 7.8 Discovery pages

| Page | URL |
| --- | --- |
| Trending repos | `github.com/trending` (add `/python`, `?since=weekly`) |
| Trending developers | `github.com/trending/developers` |
| Topics | `github.com/topics/TOPIC` |
| Collections | `github.com/collections` |
| Explore | `github.com/explore` |
| Marketplace | `github.com/marketplace` |
| Advanced search | `github.com/search/advanced` |

## 8. Search

### 8.1 Search types

Use `github.com/search?q=TERM&type=TYPE` with `type` set to `repositories`, `code`, `issues`, `pullrequests`, `discussions`, `commits`, `users`, `topics`, `wikis` or `registrypackages`.

### 8.2 Repository qualifiers

| Qualifier | Example |
| --- | --- |
| Stars | `stars:>1000`, `stars:100..500` |
| Forks | `forks:>50` |
| Language | `language:rust` |
| Topic | `topic:cli` |
| Last push | `pushed:>2025-01-01` |
| Created | `created:2025-01-01..2025-06-30` |
| License | `license:mit` |
| Hide archived | `archived:false` |
| Forks included or only | `fork:true`, `fork:only` |
| Owner | `user:OWNER`, `org:ORG` |
| Where to match | `in:name`, `in:description`, `in:readme` |

### 8.3 Code qualifiers

| Qualifier | Example |
| --- | --- |
| Repo | `repo:OWNER/REPO` |
| Language | `language:python` |
| Path | `path:src/utils` |
| File name | `filename:docker-compose.yml` |
| Extension | `extension:yml` |
| Exact phrase | `"api_key"` in quotes |
| Regex | wrap in slashes, like `/foo.*bar/` |
| Boolean | `AND`, `OR`, `NOT` |

Security note: searching GitHub for leaked secrets in your own repos is a good habit. Never use found credentials.

### 8.4 Issue and PR qualifiers

| Qualifier | Example |
| --- | --- |
| State | `is:open`, `is:closed`, `is:merged` |
| Type | `is:issue`, `is:pr` |
| People | `author:NAME`, `assignee:NAME`, `mentions:NAME`, `involves:@me`, `review-requested:@me` |
| Labels | `label:bug`, `-label:wontfix` |
| No assignee | `no:assignee` |
| Dates | `created:>2025-01-01`, `updated:<2025-06-01` |
| Sorting | `sort:updated-desc`, `sort:comments-desc`, `sort:reactions-desc` |
| Draft or review state | `draft:true`, `review:approved`, `review:required` |
| CI state | `status:success`, `status:failure` |
| Good first issues | `label:"good first issue" is:open no:assignee` |

### 8.5 Other search tools

| Tool | URL |
| --- | --- |
| grep.app | `grep.app/search?q=TERM` fast code search across public repos |
| Sourcegraph | `sourcegraph.com/search?q=TERM` |
| Google | `site:github.com TERM` |

## 9. The GitHub REST API (no token needed for light use)

Base: `api.github.com`. Unauthenticated limit is about 60 requests per hour per IP, so use a token for more.

| Endpoint | Returns |
| --- | --- |
| `/users/USER` | Profile info |
| `/users/USER/repos` | Their public repos |
| `/users/USER/events/public` | Recent public activity |
| `/users/USER/followers` | Followers |
| `/repos/OWNER/REPO` | Repo metadata |
| `/repos/OWNER/REPO/readme` | README metadata and content |
| `/repos/OWNER/REPO/contents/PATH` | File or folder listing |
| `/repos/OWNER/REPO/git/trees/BRANCH?recursive=1` | The full file tree in one call |
| `/repos/OWNER/REPO/languages` | Language byte counts |
| `/repos/OWNER/REPO/contributors` | Contributors |
| `/repos/OWNER/REPO/commits` | Commit list |
| `/repos/OWNER/REPO/releases/latest` | Latest release and assets |
| `/repos/OWNER/REPO/tags` | Tags |
| `/repos/OWNER/REPO/issues` | Issues and PRs |
| `/search/repositories?q=QUERY` | Repo search as JSON |
| `/rate_limit` | Your remaining quota |
| `/emojis` | All GitHub emoji |
| `/zen` | A random design principle |

Accept headers can change the output, for example `Accept: application/vnd.github.diff` on a commit or PR endpoint returns a plain diff.

## 10. Badges, profile README and images

| Tool | URL | Use |
| --- | --- | --- |
| Shields.io | `img.shields.io/github/stars/OWNER/REPO` | Badges: also `/forks`, `/license`, `/last-commit`, `/v/release`, `/issues` |
| Workflow badge | `github.com/OWNER/REPO/actions/workflows/FILE.yml/badge.svg` | CI status badge |
| Readme Stats | `github-readme-stats.vercel.app/api?username=USER` | Stats card |
| Top languages | `github-readme-stats.vercel.app/api/top-langs/?username=USER` | Languages card |
| Streak stats | `streak-stats.demolab.com/?user=USER` | Contribution streak card |
| Contribution chart | `ghchart.rshah.org/USER` | Contribution graph image |
| Socialify | `socialify.git.ci/OWNER/REPO` | Repo social image generator |
| emgithub | `emgithub.com` | Embed a file or snippet in a web page |
| Gist embed | `gist.github.com/USER/ID.js` | Script embed for a gist |

Many of these are community projects hosted on free tiers and can be rate limited or go offline.

## 11. Gists

| Trick | URL |
| --- | --- |
| User’s gists | `gist.github.com/USER` |
| Raw gist | `gist.githubusercontent.com/USER/ID/raw` |
| Raw gist, latest file by name | `gist.githubusercontent.com/USER/ID/raw/FILENAME` |
| Starred gists | `gist.github.com/starred` |
| Gist as a git repo | `git clone https://gist.github.com/ID.git` |

## 12. Clone, install and fetch from the command line

### 12.1 Clone URL forms

| Form | Example |
| --- | --- |
| HTTPS | `https://github.com/OWNER/REPO.git` |
| SSH | `git@github.com:OWNER/REPO.git` |
| GitHub CLI | `gh repo clone OWNER/REPO` |
| Shallow clone | `git clone --depth 1 URL` |
| Skip file contents until needed | `git clone --filter=blob:none URL` |
| One branch only | `git clone --single-branch --branch BRANCH URL` |

### 12.2 Install straight from GitHub

| Ecosystem | Command |
| --- | --- |
| pip | `pip install git+https://github.com/OWNER/REPO` (add `@TAG` for a version) |
| npm | `npm install OWNER/REPO` or `npm install github:OWNER/REPO#TAG` |
| Go | `go get github.com/OWNER/REPO@TAG` |
| Cargo | `cargo add --git https://github.com/OWNER/REPO` |
| Composer | add a `vcs` repository entry pointing at the repo URL |

### 12.3 Handy GitHub CLI commands

| Command | What it does |
| --- | --- |
| `gh browse` | Open the current repo in the browser |
| `gh repo view --web` | Same, from anywhere |
| `gh pr create --web` | Start a PR in the browser |
| `gh pr checkout N` | Check out a PR locally |
| `gh api /repos/OWNER/REPO` | Call the REST API with your auth |
| `gh search repos QUERY` | Search from the terminal |

## 13. Content domains you will see

| Domain | Meaning |
| --- | --- |
| `github.com` | The main site |
| `api.github.com` | REST API |
| `raw.githubusercontent.com` | Raw file contents |
| `gist.githubusercontent.com` | Raw gist contents |
| `avatars.githubusercontent.com` | Profile images, such as `/u/ID` |
| `user-images.githubusercontent.com` | Images uploaded in issues and comments (older) |
| `objects.githubusercontent.com` | Release asset and artifact storage |
| `OWNER.github.io` | GitHub Pages sites |
| `docs.github.com` | Official documentation |
| `github.dev` | Web editor |
| `codeload.github.com` | Where zip and tar downloads are served from |

## 14. Keyboard shortcuts (on any page)

| Key | Action |
| --- | --- |
| `?` | Show all shortcuts for the current page |
| `.` | Open the web editor |
| `/` | Focus the search bar |
| `t` | File finder in a repo |
| `l` | Jump to a line (on a file page) |
| `b` | Blame view |
| `y` | Expand the URL to a permalink |
| `w` | Switch branch or tag |
| `g c` | Go to Code |
| `g i` | Go to Issues |
| `g p` | Go to Pull requests |
| `g a` | Go to Actions |
| `g w` | Go to Wiki |
| `c` | Create an issue (on issues) |
| `r` | Quote reply (in a comment thread) |
| `m` | Set a milestone |
| `a` | Set assignees |
| `l` | Set labels (on an issue or PR page) |

## 15. Quick recipes

- **Feed a repo to an AI:** swap to `gitingest.com`, or add the repo to an AI tool through `gitmcp.io`.
- **Understand an unfamiliar codebase fast:** `deepwiki.com` for the overview, `gitdiagram.com` for the structure, `github.dev` to explore.
- **Share an exact line forever:** open the file, press `y`, then click the line number.
- **Review a PR offline:** append `.diff` to the PR URL and save it.
- **Find a good first contribution:** issue search with `label:"good first issue" is:open no:assignee language:python`.
- **Find popular, maintained projects:** repo search with `stars:>1000 pushed:>2025-06-01 archived:false`.
- **Pin a dependency to a release asset:** use `releases/latest/download/FILE` for the newest or `releases/download/TAG/FILE` for a fixed version.
- **Preview a static site from a repo with no hosting:** `raw.githack.com` or `htmlpreview.github.io`.
- **Get a whole repo’s file list without cloning:** the API trees endpoint with `?recursive=1`.
- **Watch a repo without email:** subscribe to its `.atom` feeds in an RSS reader.

## 16. Reliability notes

- Built-in GitHub URLs (sections 7, 8, 9, 11, 13, 14) are stable and documented.
- Domain-swap and third-party tools (sections 1 to 6, 10) are community or startup projects. URL formats can change, free tiers can be rate limited, and some will eventually shut down.
- Private repos usually do not work with third-party tools unless the tool offers a sign-in or token option. Do not paste access tokens into sites you do not trust.
- When something fails, try the project’s own homepage, or fall back to the built-in equivalent (for example `raw.githubusercontent.com` instead of a CDN).

## 17. Verification log (December 10, 2026)

I checked the third-party tools below against live search results. Everything else, including all built-in GitHub URLs, API endpoints, search qualifiers and shortcuts, comes from long-standing documented behavior and was not re-checked today.

| Item | Result | Source |
| --- | --- | --- |
| GitIngest | Confirmed: replace hub with ingest. Private repos need a token in the CLI or package | [coderamp-labs/gitingest](https://github.com/coderamp-labs/gitingest) |
| uithub | Confirmed: swap github.com for uithub.com. The project now includes login and credit handling, so heavy use may need an account | [janwilmake/uithub](https://github.com/janwilmake/uithub) |
| DeepWiki | Confirmed by its makers: swap the domain. Public repos free, private repos need a Devin account | [Cognition announcement](https://cognition.ai/blog/deepwiki) |
| GitMCP | Confirmed: gitmcp.io/OWNER/REPO, plus OWNER.gitmcp.io/REPO for Pages sites and gitmcp.io/docs for any repo | [Hacker News launch thread](https://news.ycombinator.com/item?id=43573539) |
| Zread | Confirmed: swapping the domain keeps the full path | [Zread Chrome extension README](https://github.com/LeonDevLifeLog/zread-chrome-extension) |
| GitDiagram | Confirmed: replace hub with diagram | [ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram) |
| github1s | Confirmed: add 1s after github | [conwnet/github1s](https://github.com/conwnet/github1s) |
| Git History | Confirmed: swap github.com for github.githistory.xyz on a file URL | [pomber/git-history](https://github.com/pomber/git-history) |
| HTML preview | Works through a CORS proxy. A fork at html-preview.github.io/?url=FILE\_URL warns that previewed repos can share browser storage | [html-preview/html-preview.github.io](https://github.com/html-preview/html-preview.github.io) |
| raw.githack | Still listed as a working service, but similar services (RawGit, GitCDN) were discontinued. Prefer jsDelivr for anything important | [AlternativeTo listing](https://alternativeto.net/software/raw-githack-com) |
| GitHub Desktop link | The x-github-client scheme is real and accepts a branch parameter. It had past security bugs, so open such links only from trusted sources | [HackMag write-up](https://hackmag.com/security/github-macos-exploit) |
| Readme Stats card | The public Vercel instance is best-effort and can fail from rate limits. Its README points to GitHub Stats Extended or self-hosting | [github-readme-stats README copy](https://github.com/techwithgen/github-readme-stats) |
| Streak Stats card | Works, but users report it loading inconsistently. Self-hosting is recommended | [DenverCoder1/github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats) |
| Bolt | Removed from section 1: I found no URL-prefix trick. Bolt imports repos through its GitHub dialog (Import from URL) | [Bolt GitHub docs](https://support.bolt.new/integrations/git) |

### Second pass

I then checked the remaining tools. One link was wrong and two others are outdated, and all three are fixed in the tables above.

| Item | Result | Source |
| --- | --- | --- |
| Replit | Corrected: the documented import URL is replit.com/github.com/OWNER/REPO. My first version was wrong | [Replit docs](https://docs.replit.com/getting-started/quickstarts/import-from-github) |
| Gitpod | Outdated: it is now Ona, and the open-from-URL format is app.ona.com/#REPO\_URL. Gitpod Classic pay-as-you-go ended on October 15, 2025 | [Ona docs](https://ona.com/docs/ona/integrations/ona-url) |
| GitHub Skyline | Outdated: the web app is reported down. The official route is the gh-skyline CLI extension | [github/gh-skyline](https://github.com/github/gh-skyline) |
| StackBlitz | Confirmed. Add /tree/BRANCH for a branch. Only projects with a package.json run, and private repos need a membership | [StackBlitz docs](https://developer.stackblitz.com/docs/platform/importing-projects) |
| GithubBox | Confirmed: append box to github | [DEV Community post](https://dev.to/chilupa/import-github-repos-to-stackblitz-codesandbox-in-seconds-48g2) |
| Colab, nbviewer, Binder | Confirmed formats. Binder also accepts ?filepath= or ?labpath= to open a notebook | [Example repo with all three links](https://github.com/yeshan333/JupyterNotebook-Show-sample) |
| Deploy links | Confirmed for Vercel, Netlify, Heroku and Render. Render also needs a render.yaml in the repo | [Render docs](https://render.com/docs/deploy-to-render), [Vercel docs](https://vercel.com/docs/deploy-button/source), [button snippets](https://www.github.com/cloudcommunity/Cloud-Deploy-Buttons) |
| ghchart | Confirmed. A color route also works: ghchart.rshah.org/HEX/USER | [githubchart-api](https://github.com/2016rshah/githubchart-api) |
| Socialify | Confirmed. Add /image to the URL for the raw image. Its README says the design and domain can change without notice | [wei/socialify](https://github.com/wei/socialify) |
| esm.sh | Confirmed: esm.sh/gh/OWNER/REPO@TAG/PATH | [esm-dev/esm.sh](https://github.com/esm-dev/esm.sh) |
| OSS Insight | The service is real and offers repo analytics. I could not confirm the exact /analyze/ URL form | [OSS Insight docs](https://ossinsight.io/docs/about) |

Still not checked: Statically, emgithub, the CodeSandbox s/ URL and the Codespaces new-codespace URL.
