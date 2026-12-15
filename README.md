# aijobcopilot CLI

A small Go CLI over the [aijobcopilot](https://aijobcopilot.in) job API — built so an
**agent** (or a human) can search, open, and apply to jobs from the terminal,
without a browser. Sign in once — `aijobcopilot auth login` opens your browser — and
the token is stored in `~/.aijobcopilot/creds.json`.

![Claude Code running aijobcopilot search and aijobcopilot job, then picking three senior remote Go backend roles in Europe](docs/assets/claude-code-demo.gif)

*A real Claude Code session driving the CLI against the live catalogue, sped up 1.5×.*

## Install

**curl** (prebuilt binary, no Go needed):

```bash
curl -fsSL https://aijobcopilot.in/install.sh | sh
```

**Go:**

```bash
go install github.com/santoshiimind/aijobcopilot-cli/cmd/aijobcopilot@latest   # installs the `aijobcopilot` binary
```

## Authenticate

```bash
aijobcopilot auth login                        # opens a browser to sign in — no key to paste or manage
aijobcopilot auth login --token fhk_xxxxxxxx   # or: an API key from the web app (account menu → API keys)
aijobcopilot auth status                       # Authenticated as you@example.com @ https://aijobcopilot.in
aijobcopilot auth logout                       # removes ~/.aijobcopilot/creds.json
```

Run in a terminal, `auth login` registers this CLI with AI Job Copilot's OAuth 2.1 authorization server
(aijobcopilot#3114), opens your browser to approve the connection, and stores the
resulting token exactly like a pasted key — nothing else in this CLI, or in
[aijobcopilot-mcp](https://github.com/santoshiimind/aijobcopilot-mcp) reading the same
`~/.aijobcopilot/creds.json`, needs to know which method produced it. Revoke a
browser-granted connection any time from the web app's **Connected devices**
list, without touching an API key.

`auth login` validates the credential against the API before saving, so a bad
key or a failed sign-in is never stored. A script without a browser passes
`--token`, or pipes the key on stdin (`echo "$KEY" | aijobcopilot auth login`).

## Use

```bash
aijobcopilot profile                                               # your saved roles, skills, geography and CV (no contacts)
aijobcopilot profile export -o profile.json                        # profile + experience bank as one JSON file (--sections to pick)
aijobcopilot profile import profile.json                           # load it back, whole or --sections experience; repeating is safe
aijobcopilot experience list                                       # your whole experience bank (employments + achievements)
aijobcopilot experience employments add --company Acme --role SWE  # record a new job or project
aijobcopilot experience atoms add --claim "Cut latency 20s to 1s" --metric "20s->1s" --skill go  # record a new achievement
aijobcopilot experience atoms update <id> --claim "Cut p99 20s to 900ms"  # fix one field; the rest is kept
aijobcopilot experience employments update <id> --end "Dec 2025"   # same, for a place
aijobcopilot experience atoms rm <id>                              # remove an achievement (asks first)
aijobcopilot experience employments rm <id>                        # remove a place — it must be empty
aijobcopilot cv tailor <slug>                                      # start (or reopen) tailoring for a vacancy — prints the CV id
aijobcopilot cv list                                               # the tailored CVs you already have, with their vacancies
aijobcopilot cv context <cv-id>                                    # the fit analysis to reframe toward (missing_have vs missing_gap)
aijobcopilot cv edit <cv-id> --set 'summary=…'                     # edit by path; a claim needs --evidence <atom-id>
aijobcopilot cv render <cv-id> --out cv.pdf                        # download the ATS PDF
aijobcopilot auto-apply status <job-slug>                          # where an attempt already queued on the site stands
aijobcopilot auto-apply tailor <queue-id>                          # (re)start writing the CV for a queued attempt
aijobcopilot auto-apply review <queue-id> --approve                # queue it for unattended submission
aijobcopilot auto-apply review <queue-id> --decline                # park it for good
aijobcopilot facets                                                # list every filter's live values + counts (what to filter by)
aijobcopilot search "golang"                                       # list matching jobs (title · company · location · slug)
aijobcopilot search "backend" --remote --region eu --company acme  # facet filters (repeatable: --region, --company)
aijobcopilot search "data" --country BR --employment-type full_time --facet source=greenhouse  # any facet via --facet key=value
aijobcopilot market-fit --skills go,docker,react --category backend  # how much of the market your skills cover (+ gaps)
aijobcopilot market-fit --skills go --country BR                    # one skill probes that skill's demand under the filter
aijobcopilot job <slug>                                            # show a job's full content (incl. posting URL + company slug; says CLOSED if it closed)
aijobcopilot similar <slug>                                        # postings most like this one, nearest first
aijobcopilot company <slug>                                        # show a company and its open jobs
aijobcopilot apply <slug>                                          # mark a job applied for your account
aijobcopilot apply <slug> --on 2026-07-27                          # ...on the day you actually sent it
aijobcopilot save <slug>                                           # bookmark a job for later
aijobcopilot unsave <slug>                                         # remove a bookmark
aijobcopilot stage <slug> <stage>                                  # set application stage (applied→…→offer, or rejected/withdrawn)
aijobcopilot note <slug> a quick reminder                          # attach a free-text note (trailing args; no quotes needed)
aijobcopilot my --filter applied                                   # tracked jobs, showing stage + note (all|viewed|saved|applied)
aijobcopilot alerts add --skills go --remote --region eu           # a job alert over search's own filters (see below)
aijobcopilot alerts list                                           # your alerts: id, filters, channels, paused
aijobcopilot alerts update <id> --salary-min 5000                  # change only what you pass
aijobcopilot alerts pause <id> / resume <id>                       # hold an alert without losing it
aijobcopilot alerts remove <id>                                    # stop it (the saved search stays as a bookmark)
aijobcopilot alerts updates                                        # postings your alerts matched this week
aijobcopilot contribute <url>                                      # hand aijobcopilot a job link (see below)
aijobcopilot contributions                                         # boards you've contributed
aijobcopilot ghost report <slug> --applied-on 2026-06-01           # you applied that day and were never answered
aijobcopilot ghost retract <slug>                                  # withdraw that report
aijobcopilot inbox push < mail.json                                # upload mail your own client fetched
aijobcopilot inbox list --unclassified --body                      # mail still awaiting a verdict, with its text
aijobcopilot inbox triage <id> rejection --slug <slug>             # record what a message is + link it
aijobcopilot inbox list --link suggested                          # matcher proposals awaiting your word
aijobcopilot inbox confirm <id>                                   # accept one of them
aijobcopilot inbox application <id> <slug>                        # mail about an untracked application
```

**Job alerts.** An alert is a saved search delivered on the channels your account
has connected — email, Telegram, the mobile app or a webhook — never to the
terminal. `alerts add` takes `search`'s filter flags (plus `--salary-max`, `--name`
and repeatable `--channel`) and refuses a search that does not narrow the catalogue;
run the same flags through `aijobcopilot search` first to see what it would catch. A
filter value outside the vocabulary is dropped and named on stderr. On `alerts
update`, any filter flag replaces the alert's whole filter set (`--clear-filters`
empties it), so a rename never touches the filters. The commands call the signed-in
MCP server's alert tools, so they need a browser sign-in or a full-scope key.

**Export and import.** `profile export` writes the whole profile as one JSON document:
`profile` (job-search preferences), `about` (headline, summary, languages, education)
and `experience` (every place with its achievements). `--sections` picks some of them,
`-o` writes a file. `profile import <file|->` loads such a document back, whole or only
the sections named in `--sections`. In `profile` and `about` a field in the file
replaces the stored one; `experience` only adds (places match on company and role,
known achievements are skipped), so a repeated import changes nothing. A bank bigger
than the server takes in one call (300 places or 3000 achievements) is sent in several.
Achievements imported with a key land as `agent_inferred` and stay off your CVs until
you confirm them on the site.

**Experience bank.** `experience list` shows every achievement grouped under the
employment it belongs to (achievements with no place come back under `unplaced`) —
copy an id from there to attach a new achievement to it with `atoms add
--employment <id>`. Anything added this way is recorded with `manual` provenance,
which is what lets it later be cited as `cv edit --evidence <id>`.

`atoms update <id>` and `employments update <id>` correct an entry. Only the flags
you pass change — the API replaces the whole row, so the command reads what is
banked and sends it back with your changes applied, which is what keeps a typo fix
from deleting the metrics. `--metric` and `--skill` replace the whole list when
given.

A correction made with a key does **not** restamp provenance: an achievement the
agent inferred stays `agent_inferred`, and so stays uncitable on a CV. Only your
own edit on the site turns it into something you assert.

`atoms rm <id>` and `employments rm <id>` remove an entry. This is final — the
bank has no undo — so both ask you to type `delete` unless you pass `--yes`. A
place must be **empty** before it can go: removing one would delete every
achievement under it, and the API refuses that from a key. To retire a duplicate
place, move its achievements to the one you are keeping
(`atoms update <id> --employment <keep-id>`), then remove the shell. Folding two
achievements into one — keeping the numbers from both — is on the site.

**Tailoring a CV.** `cv tailor <job-slug>` copies your base CV into a
vacancy-bound one and prints the CV id every other `cv` command takes; it is
idempotent per vacancy, so running it again reopens the same copy. `cv list`
shows the copies you already have. It spends AI credits the first time it
creates one, and needs a résumé on the site to seed a base CV from. Editing with
a key edits as the tailoring agent: the contact block is refused, and anything
stating what you DID needs `--evidence <atom-id>` from the experience bank. The
readiness score, the revision history and undo stay on the site — deliberately,
so the agent cannot read or revert the measure of its own work.

**Auto-apply.** Queuing a *new* attempt is cookie-only on aijobcopilot.in itself — a
real application can go out, and the browser is the only place you can watch it
happen and undo it, so there is no `auto-apply run` here and there will not be
one. Once an attempt is queued from the site, `auto-apply status <job-slug>`
shows where it stands (`tailoring` → `pending_review` → `approved`, or
`blocked`/`declined`/`failed`) and gives you the queue id the other two take.
`tailor <queue-id>` (re)starts writing the CV for it; when it reaches
`pending_review`, `status` shows exactly what would be submitted, and `review
<queue-id> --approve`/`--decline` records your decision — once only, the server
refuses a second call.

**Discovering values.** `aijobcopilot facets [filters]` lists every filter's live
values with a vacancy count each (and the `skills` vocabulary), so you pass real
values to `search`/`market-fit` instead of guessing. Narrow it with any filter flag
to see the values for that slice (e.g. `aijobcopilot facets --category backend`).

**Filters.** `search` and `market-fit` share the same market-filter flags:
`--remote`, `--region`, `--country`, `--city`, `--company`, `--category`, `--role`,
`--seniority`, `--employment-type`, `--english-level`, `--salary-min`, `--visa`
(each named facet is repeatable). Any other facet in the API's vocabulary is
reachable with `--facet key=value` (repeatable), e.g. `--facet source=greenhouse`
or `--facet company_size=startup`.

**market-fit** measures how much of the live open-vacancy market your skills reach
for a filtered role: the headline coverage (`N%` of vacancies list ≥1 of your
skills), the must-have skills you hold, and the missing skills that unlock the most
new vacancies. Pass your skills with `--skills` (comma-separated or repeated) — one
skill probes that single skill's demand; a list scores your whole stack. Note that
here `--skills` is the *measured set*, not a filter (in `search`, `--skills` filters
to jobs listing the skill).

Moderators can author postings (requires the `moderator` role; a regular key gets 403):

```bash
aijobcopilot jobs add --url https://acme.example/jobs/1 --title "Senior Go Developer" --company Acme --remote
aijobcopilot jobs add --url <url> --source workatastartup --title <t> --company <c> --description "<p>…HTML…</p>"
aijobcopilot jobs edit <slug> --title "Staff Go Developer"         # partial: only the flags you pass change
```

`--source` records the posting's real origin (defaults to `manual`); it does not change that
the job is flagged as manually added (that comes from the moderator authorship). `--description`
is stored and rendered as HTML, so pass HTML markup. The URL is the dedup key — re-running `add`
with the same URL updates the posting.

## Contributing a link

`aijobcopilot contribute <url>` hands over any vacancy or ATS board link. One sequence answers,
whichever surface you use:

| Outcome | Meaning |
|---|---|
| already in the catalogue | we carry that posting; you get its URL |
| added, company already crawled | we read the page and imported it; the rest of that company's roles follow on the next crawl |
| added, company new to us | imported, and its board is queued for crawling — **+1 AI credit** |
| queued | nothing could read the page, so a maintainer will look; not credited |

The board, not the vacancy, is what earns the credit, and only the first person to name a
board earns it — later links to the same company are still recorded (they tell us the board
matters) but pay nothing.

```bash
aijobcopilot contribute https://acme.recruitee.com/o/senior-go
aijobcopilot --json contribute https://acme.recruitee.com/o/senior-go | jq '.status, .public_slug'
aijobcopilot contributions
```

## A posting that may not be real

`aijobcopilot job <slug>` shows a signal above the description when a posting looks like it is
not being worked — how it behaves, whether the employer's own careers board carries it, and
what happened to people who applied:

```
Possibly inactive — 2 of 4 checks fired
  · Posting behaves as evergreen
  · Not on the company's own careers board (checked 2026-07-30)
  Not observed: applications here, reports from people.
```

The wording is hedged on purpose, and the unfired checks are printed too: they are what says
how sure the signal is. These are observations about a posting, never a claim about anyone's
intent.

If you applied and were never answered, say so — human evidence is the only thing that can
raise the signal past what a posting's shape can show:

```bash
aijobcopilot ghost report senior-go-acme --applied-on 2026-06-01
aijobcopilot ghost retract senior-go-acme
```

The date is the day *you* applied, and it is required. Reporting needs a verified email
address, works once per posting, and reaches no moderator — nothing here closes a job.

## Application mail — bring your own client

aijobcopilot does not fetch your mail. Your own client does — [himalaya], `mbsync`,
`notmuch`, anything that can emit JSON — and `inbox push` hands the result over.
Your agent then reads it and records what each message is, so the tracker stays
current without aijobcopilot running a mail connector or a classifier for you.

[himalaya]: https://github.com/pimalaya/himalaya

```bash
himalaya envelope list --output json | jq '[.[] | {
    external_id: .message_id, from_addr: .from.addr, from_name: .from.name,
    subject: .subject, received_at: .date }]' | aijobcopilot inbox push

aijobcopilot --json inbox list --unclassified --body --limit 50   # what still needs judging, with its text
aijobcopilot inbox triage 812 rejection --slug go-dev-acme-t35nijto
```

`external_id` is the deduplication key — use the message's `Message-ID`. Re-pushing
the same id updates that message instead of storing a copy, and never un-reads it,
resurrects a deleted one, or overwrites a verdict. Batches hold up to 100 messages.

`inbox list --body` returns each message's readable text (HTML-only ATS mail arrives
stripped) and marks nothing read — unlike `inbox read`, which is for opening a single
message a person asked to see. Triage signals: `acknowledgement`, `screening`,
`interview_invitation`, `assessment`, `offer`, `rejection`, `info_request`,
`incomplete_application`, `other`. A forward signal on a linked message advances that
application's stage; a settled application is never dragged back into the pipeline.

Only a deterministic match links mail automatically; anything the classifier merely
believes lands as a *suggestion* awaiting your word. `inbox list --link suggested` is
that queue, drained with `inbox confirm <id>` or `inbox reject <id>`. An unconfirmed
suggestion is a link that never happens, so a mailbox nobody confirms looks far less
matched than it is.

`inbox list --link unlinked` is the other queue: mail with no application to attach
to, usually because the application was never recorded. `inbox link` cannot help
there — it needs something to point at. `inbox application <id> <slug>` creates the
application and links the message in one call, dating it by the message rather than
by now(), since the employer replied to something that already existed.

Corrections: `inbox link`/`unlink`, `inbox delete`/`restore`, `inbox read-all`.

## For agents

Pass `--json` for the raw API payload (faithful to the API; ideal for piping):

```bash
aijobcopilot --json search "site reliability" --limit 5 | jq '.[].public_slug'
aijobcopilot --json search "golang" --limit 3 | jq -r '.[].description'   # full postings, no extra call
aijobcopilot --json job <slug> | jq '{title, url}'
```

`search` reads the API's agent endpoint, so every hit already carries the job's
**full description as markdown** — an agent can judge a result set without a
`job <slug>` call per hit. The human table view stays compact (title · company ·
location · slug); the descriptions are in the `--json` payload.

Conventions: results go to **stdout**, errors to **stderr**, and a non-zero exit
code signals failure (e.g. an unauthenticated call exits non-zero with
`run \`aijobcopilot auth login\``).

## MCP for a local AI host

`aijobcopilot mcp` runs AI Job Copilot's MCP server over stdio, signed in as the account
`aijobcopilot auth login` stored — one sign-in for the terminal and the agent:

```bash
claude mcp add aijobcopilot -- aijobcopilot mcp
```

It is a relay to the hosted server at `<api-url>/api/v1/mcp`, so a local host gets
exactly the remote connector's tools, prompts and instructions (search, tracking,
alerts, auto-apply with an OAuth sign-in), and they never drift apart. Without a stored
sign-in it serves the public catalogue tools only. Because the session arrives through
this CLI, the server tells the agent the CLI is on its shell: whole result sets
(`aijobcopilot search … --json > jobs.json`) and the CV PDF (`aijobcopilot cv render … --out`)
go to disk instead of into the agent's context.

The CV and experience-bank tools are not on the hosted server yet; until they are,
[aijobcopilot-mcp](https://github.com/santoshiimind/aijobcopilot-mcp) still provides them.

## Agent skills and slash commands

Six agent **skills** ship in [`skills/`](skills/), one per task rather than one per
tool, so an agent loads what the question needs and not the whole surface:

| Skill | Covers |
|---|---|
| [`using-aijobcopilot`](skills/using-aijobcopilot/SKILL.md) | install, auth, and the map of the rest |
| [`aijobcopilot-job-search`](skills/aijobcopilot-job-search/SKILL.md) | profile → facets → search → job/company, contributing a link, reading the inactive-posting signal |
| [`aijobcopilot-track-applications`](skills/aijobcopilot-track-applications/SKILL.md) | apply, save, stage, note, `my`, and reporting a posting that never answered |
| [`aijobcopilot-market-fit`](skills/aijobcopilot-market-fit/SKILL.md) | scoring a stack against live vacancy demand |
| [`aijobcopilot-tailor-cv`](skills/aijobcopilot-tailor-cv/SKILL.md) | reframing a CV toward one vacancy, and the evidence rule |
| [`aijobcopilot-mail-triage`](skills/aijobcopilot-mail-triage/SKILL.md) | pushing, judging and linking application mail |

Install them with one command — they ship inside the binary, so no checkout is needed:

```
aijobcopilot skills install                    # into ~/.claude/skills
aijobcopilot skills install --dir <path>       # another agent's skills folder
```

Re-running it updates them. Or install this repo as a
**Claude Code plugin** to get the skills *and* the slash commands wired up automatically:

```
/plugin marketplace add santoshiimind/aijobcopilot-cli
/plugin install aijobcopilot@aijobcopilot-cli
```

The plugin adds [`commands/`](commands/): `/job-search`, `/market-fit`,
`/tailor-cv`, `/track-applications` and `/triage-inbox` — each drives its skill's
workflow end to end from one line.

## Configuration

| What | Source (precedence: env → creds file → default) |
|------|--------------------------------------------------|
| Token | `AIJOBCOPILOT_TOKEN` → `~/.aijobcopilot/creds.json` |
| API base URL | `AIJOBCOPILOT_API_URL` → creds file → `https://aijobcopilot.in` |

The token can be supplied entirely via `AIJOBCOPILOT_TOKEN` (no stored file needed),
which suits CI and ephemeral agent sandboxes. `--api-url` overrides the base URL
for a single invocation (e.g. pointing at a local dev server).

## Develop

```bash
go test ./...        # unit tests (config + client + cli), no network
go build ./...
```

## License

MIT — see [LICENSE](LICENSE). The aijobcopilot backend is MIT too.
