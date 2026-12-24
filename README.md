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

Summarizing needs a Claude Console account (billed separately from claude.ai).
Sign in with `ant auth login` ([ant CLI](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart))
or set `ANTHROPIC_API_KEY`.

## 3. Try 10 videos first

    python summarize.py fetch watch_later.csv --limit 10
    python summarize.py estimate
    python summarize.py summarize --limit 10

Read `data/all_summaries.md`. If you like it, run the two commands without `--limit`.

## Good to know

- Fetching 5000 videos takes at least 6 hours at the default delay. YouTube may still
  block you part way; wait a few hours and run the same command again.
- Videos without captions are listed in `data/no_transcript.json` and skipped.
- `--model claude-sonnet-5-6` or `--model claude-haiku-5-5` is cheaper than the default.
