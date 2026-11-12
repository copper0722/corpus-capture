# corpus-capture

One click on the article you are reading, and the page becomes a single
self-contained HTML file — figures embedded, adverts left behind — posted to a
receiver you run yourself.

The session you are already logged into is what gets you the full text and the
high-resolution figures. The extension does not log in, does not store
credentials, and does not collect anything in the background. It packages the
page you are looking at, the way SingleFile does, and adds two things a reading
archive actually needs: **publisher profiles**, so figures are selected by
document structure rather than by guesswork, and an **open intake protocol**, so
the receiving end is yours to implement.

> The extension's interface is Traditional Chinese. Everything else here —
> protocol, registry, library, tests — is English.

## What is in this repository

| path | what it is |
|---|---|
| `extension/` | the MV3 browser extension: the producer |
| `profiles/capture_profiles.json` | the publisher registry, and `schema.json` that constrains it |
| `python/corpus_capture/` | the library a receiver uses: the same registry, the same figure selection, the sidecar contract |
| `docs/protocol.md` | the wire contract: endpoints, envelope, sidecar, offline path |
| `docs/receiver-reference.md` | a minimal receiver you can run, in about a hundred lines |
| `fixtures/` | skeletons of real publisher pages: structure kept, article text reduced to first sentences |
| `tests/` | what pins all of the above |

## Version 1.6.3

A paper's supplementary files on Nature (Supplementary Information, Reporting
Summary, Peer Review File) are captured again. Nature serves them from
`static-content.springer.com`, a host the network policy did not know, so each
one was listed as `off_origin`. The `nature` profile now names that one host
for attachments; the files are fetched anonymously, with no cookies, and
nothing else about what is fetched has changed. Profiles reach the extension
from the receiver, so the side panel shows the change once the receiver serves
the updated registry.

## Version 1.6.2

A publisher file that Cloudflare holds behind a browser check (a 403 with
`cf-mitigated: challenge`) is no longer reported as a plain `http_403`. The
extension opens the file's own address in a background tab, which a real browser
passes, repeats the request once the check is cleared, and closes the tab. A
check that needs a click brings the tab forward once. A plain 403 (a paywall or a
missing file) still fails at once and opens nothing; a check that never clears is
recorded as `cloudflare_challenge`.

## Version 1.6.1

Page-section links are no longer mistaken for downloadable attachments. Nature
pages opened through the supported institutional proxy retain Nature's attachment
rules. Long downloads show bytes received and elapsed waiting time, and updating
the extension refreshes its publisher profiles.

## Install the extension

1. Open `chrome://extensions` and turn on developer mode.
2. **Load unpacked**, and choose the `extension/` directory.
3. Click the icon to open the side panel, then "設定", and fill in your
   receiver's address and service token.

**There is no built-in endpoint.** A receiver is something you run, usually on a
private network. Shipping one address would be useless to everyone else and
would disclose where one person's archive lives. The address must be `https`
(`http` is accepted only for `localhost`).

## What happens when you press the button

The toolbar icon opens a side panel beside the article; it stays open while you
read. A badge at the top appears only when the site is not the normal case:

| badge | meaning |
|---|---|
| (none) | a publisher profile exists, and a fixture test defends it |
| 通用模式 | no profile; the fallback selectors run, and the sidecar records `profile=generic` |
| 未支援 | a measured blocker, named in the badge |

While saving, the status line moves through embedding progress and the figure
manifest (how many figures, what they are called, how many images were
classified as decoration). The recent captures below list each one's state, and
link to the reader once it is admitted. The service worker keeps polling after
the capture is sent.

### Preview first, then save (extension 1.3.0)

Opening the panel, or switching tabs, previews the page: the DOI it declares and
where it came from, then the bibliographic record -- the page's own
declarations at once, the receiver's resolved record as soon as
`GET /api/v1/capture/identity` answers, with the page's value listed under any
field where the two disagree. Correct any field, or type another DOI and look it
up again (↻), then press "儲存": the page and its attachments are
captured, and the previewed values travel to the receiver as `reader_review`,
an observation the receiver weighs while keeping the page's declarations. The
keyboard command saves what the preview shows.

### Beside a work you already hold (extension 1.5.0)

When the receiver says it holds the article, the panel shows that one line and
folds the DOI and the bibliographic fields away behind it; the ▸ beside the line
opens them. The room goes to your note on that work: what you wrote before, and
a box for more. With words in the box the button reads 「儲存筆記」 and saving
appends them to the note -- the receiver does the joining, so a note you also
edit in your reader is never overwritten. With the box empty the button is the
ordinary 「儲存」 and captures the page as before. A receiver without the note
routes simply shows no note area.

### On your receiver's own reading page (extension 1.4.0)

When the active tab is a page of the receiver itself -- its reading UI -- the
panel is not a capture form. It shows the work that page displays: title,
authors, where it appeared, DOI and PMID links, type and tags, and follows the
page as you move from one work to the next. The page declares the work with the
same `citation_*` `<meta>` a publisher's article page uses (see
[`docs/protocol.md`](docs/protocol.md#reading-pages-optional)); a declared DOI is
completed from the receiver's record. Nothing is captured there.

The panel shows values, and states you act on. Labels a value already explains,
and notes about the normal case, are not on screen.

## Figures are chosen by structure, not by size

This was measured, not assumed. Picking embedded images by byte size, on an
NEJM Case Challenge page, returned five promotional images — cover art, a
banner, logos — and none of the article's three figures. A big image is just a
big image. Only its position in the document says whose it is.

Selection is therefore structural, in three ordered rungs:

1. the publisher's own figure elements, named by the profile (`figure.graphic`);
2. any `<figure>` inside the article container;
3. an `<img>` whose `alt` names itself a figure.

Rung 3 has one detail that is easy to get wrong. NEJM writes `alt="Figure1"`
with no space, so `^(Figure|Table)\b` does not match: `e` and `1` are both word
characters, so there is no boundary between them. That single case is the
difference between three figures and zero.

Only the **article container** plus `<head>` is serialized. The rest of the page
— rails, modals, marketing, third-party frames — is not the article and does not
belong in a file that claims to be one. Images outside the manifest are still
embedded, so the page stays whole, but they are flagged `decorative` so nothing
downstream mistakes a masthead for a result.

## What it will not fetch

The extension is a deputy: it holds `<all_urls>` and it fetches with the
reader's own session, and every asset URL it is handed came out of markup the
page controls. So the fetch is a decision, not a loop:

| destination | fetched? | cookies? |
|---|---|---|
| the captured page's own origin | yes | yes — this is what gets the entitled figure |
| a CDN named by the publisher's profile (`asset_origins`) | yes | no |
| anything else | no | — |
| loopback, RFC1918, link-local, cloud metadata, `.local`, `.internal`, a bare hostname | no | — |
| plaintext `http`, even same-origin | no | — |
| anything that answers a redirect | no | — |

A refused asset is counted and shown in the receipt rather than dropped quietly.
If a publisher serves figures from a CDN this does not know about, the fix is a
line in `profiles/capture_profiles.json`, not a wider permission.

A page your browser is translating is refused whole. Chrome's translation
rewrites the text in place, a screenful at a time, so the DOM holds a machine
translation of the top of the article above the original; saving that would file
it as the source. Show the original (or turn translation off and reload), then
save. The side panel says so as soon as it reads such a page.

Requests that carry your service token — the registry, the intake, the receipt —
go out with `redirect: "error"`, no cookies, and a check that the answer came
from the origin you configured.

## The stored file is inert

Before the artifact exists it goes through an element and attribute
**allowlist**. An element nobody listed is unwrapped and its text kept; the ones
that carry their own payload are removed with their subtree, `<base>`,
`<meta http-equiv>`, forms, `<source srcset>`, `<link>`, SVG and media among
them. CSS is filtered wherever it appears: no `@import`, no `expression()`, no
`javascript:` URL, and nothing that could end the element it is written into.

That bounds what is in the file. It cannot bound what a viewer does with it, so
a receiver must still serve a stored capture from an opaque origin under a
restrictive CSP — the exact header is in
[`docs/protocol.md`](docs/protocol.md).

## Publisher profiles

The registry is **data**, served by the receiver at
`GET /api/v1/capture/profiles`, fetched at startup and cached. One file drives
the extension, any acquisition script, and the receiver's own mapping; written
three times they drift, and the copy that drifts silently is the one nobody runs
by hand.

`asset_origins` is part of a profile too: the hosts, other than the page's own
origin, that this publisher serves figures and stylesheets from. Nothing else is
fetched.

`status` is a measurement, not a plan. A profile is `supported` only when a
committed fixture exists and a test asserts the container, the identity and the
figure manifest against it. `unsupported` requires a `reason` that says what was
observed. Nothing is promoted by intending to test it later.

Adding a profile is a pull request against `profiles/capture_profiles.json`. To
claim `supported`, add a skeleton fixture with `tools/make_capture_fixture.py`,
which keeps `<head>`, the article container, the figure elements and their
captions, and reduces every text block to its first sentence.

## The receiver is yours

`docs/protocol.md` is the whole contract:

- `POST /api/v1/intake/html` — bytes plus the page's own declarations, with a
  SHA-256 the receiver must verify. Answers `202` and a receipt id, because the
  bytes are received and the artifact does not exist yet.
- `GET /api/v1/intake/{receipt_id}` — what became of it.
- `GET /api/v1/capture/profiles` — the registry, as data.

The producer hands over bytes and observations. It does not hand over an
identity: the envelope physically cannot carry a DOI, so what the page declared
about itself travels in a sidecar beside the payload, as evidence the receiver
is free to disbelieve. Which work this is, where it is filed, what rights apply,
and whether anything may be published are decisions a browser cannot make.

When the endpoint is unreachable, the pair is written to the browser's download
directory under `corpus-capture/` instead, `.html` and `.json` sharing one stem.
A `4xx` is never retried down that path: downloading a payload the receiver
refused only moves the refusal.

## The library

```bash
pip install -e '.[dev]'
pytest
```

```python
from corpus_capture import build_figure_manifest, profile_for_url

profile = profile_for_url("https://www.nejm.org/doi/full/10.1056/NEJMoa2600001")
manifest = build_figure_manifest(html, profile=profile, base_url=url)
print(manifest.labels)          # ('Table 1', 'Figure 1', 'Figure 2')
print(len(manifest.decorative)) # everything kept but not claimed
```

## Privacy

- The token lives in `chrome.storage.local`, which is device-local and never
  synced.
- The extension reads the current tab only when you press the button.
- Figures and stylesheets are fetched with credentials, because publishers
  commonly gate high-resolution assets behind a session cookie. Those requests
  go only to origins the page itself was already requesting.
- Nothing is sent anywhere except the endpoint you configured.

## Scope, and what this is not

This packages a page you can already see, for your own archive. It does not
circumvent access controls, does not crawl, does not batch, and has no bypass of
any kind. What you may keep and what you may republish are governed by your
agreements with publishers, not by this tool.

Fixtures in this repository are skeletons: structure and metadata kept, article
prose cut to one sentence per block, figures replaced by a 1×1 placeholder. A
test enforces that on the committed bytes.

## Vendoring

This repository is the source of truth for the extension and the registry. A
consumer that vendors it — as a `git subtree`, a submodule, or a copy — pins a
release tag and pulls a newer one deliberately; it does not edit its copy. A
selector fixed downstream is a selector that fixes nothing for anyone else, and
the divergence is invisible until two captures of the same publisher disagree.

Fixture paths inside `profiles/capture_profiles.json` are relative to THIS
repository's root, so `corpus_capture.profiles.fixture_path()` resolves them
from the registry's own location rather than from the consumer's.

## Licence

MIT. See [`LICENSE`](LICENSE).
