# Watch Later summaries

Summarizes the transcript of every video in your Watch Later list. Run it on your
own computer: YouTube usually blocks transcript requests from cloud servers.

## 1. Export the list

1. Open https://takeout.google.com and click **Deselect all**.
2. Select **YouTube and YouTube Music**, then under **All YouTube data included** keep only **playlists**.
3. Download the archive and find the CSV whose name starts with `Watch later`.
4. Copy it into this folder as `watch_later.csv`.

## 2. Install (Python 3.10+)

    python3 -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt

Summarizing needs an OpenAI API key (billed separately from ChatGPT; the free tier
does not support this model):

    export OPENAI_API_KEY=...        # Windows PowerShell: $env:OPENAI_API_KEY="..."

## 3. Choose topics

    python summarize.py topics watch_later.csv

This looks up all your titles (about an hour for 5000), sends them to the model
in one call and saves the topic list to `data/topics.json`. Edit that file now if you want different topics: each
video gets its topic while it is summarized.

### Optional: drop videos by title first

    python summarize.py sort

This writes `data/titles.csv`, sorted by topic. Put an `x` in the `drop` column for
videos you don't want and save it as CSV under the same name. `fetch` and
`summarize` then skip them.

## 4. Try 10 videos

    python summarize.py fetch watch_later.csv --limit 10
    python summarize.py estimate
    python summarize.py summarize --limit 10
    python summarize.py group

Read `data/by_topic.md`. If you like it, run again without `--limit`.

## Results as you go

    python summarize.py fetch watch_later.csv --now

Each video is summarized right after its transcript arrives, into `data/summaries/`.
Run `group` at any time, in a second terminal, to refresh `by_topic.md` and
`prune.csv` with what is done so far. `summarize --now` does the same for
transcripts already fetched. Both cost twice the batch price.

At the default delay, fetching 5000 videos takes about a day of continuous running.

## 5. Prune

Open `data/prune.csv` in a spreadsheet, filter by topic and mark the `keep` column.
Removing videos from Watch Later is done by hand on YouTube. To change topics after
summarizing, edit `data/topics.json`, delete `data/summaries/` and summarize
again (you pay again).

## Avoiding blocks

YouTube publishes no safe request rate, so nothing here guarantees you won't be blocked.

- Fetch in small daily runs, for example `--limit 300 --delay 15`.
- `python summarize.py check` tells you whether you are blocked right now.
- When blocked, stop for a day. Don't keep retrying.
- Don't add your YouTube cookies or login.
- To keep your own IP out of it, use a rotating *residential* proxy (paid). For
  Webshare, set `WEBSHARE_USERNAME` and `WEBSHARE_PASSWORD`; for another provider,
  set `PROXY_URL`. Video titles are still looked up from your own IP.

Videos without captions are listed in `data/no_transcript.json` and skipped.
