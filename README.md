# News Briefing Agent

Your own daily news podcast, in your language and about your countries, made by Claude while you sleep.

Versión en español: [README.es.md](README.es.md)

The easiest way to set it up is the animated guide at **https://briefing.revorio.es**. The same four steps are below.

You need a paid Claude plan (Pro, Max, Team or Enterprise) and a free [GitHub](https://github.com) account. You do not need to write code or keep a computer on.

## 1. Make your own copy

Open [this link](https://github.com/julianreves/news-briefing-agent/generate), name your copy `my-news-briefing`, choose **Private** and press **Create repository**.

## 2. Let Claude in

1. [Give Claude access](https://github.com/apps/claude/installations/new) to your copy. Choose **Only select repositories**, pick `my-news-briefing` and install.
2. Open [claude.ai/code](https://claude.ai/code) and connect GitHub if it asks.
3. Open the environment selector under the message box and choose **New environment**. Name it `News`, open **Network access**, choose **Full** and press **Add environment**.

Full access lets the task read any website, which it needs for the news. Keep passwords and keys out of your copy.

## 3. Let Claude set it up

Start a session on `my-news-briefing`, with the `News` environment, and send:

```
Set up my briefing. Read prompts/setup.md and guide me one question at a time.
```

Claude asks about your language, countries and length, then records a short sample. When you like it, reply **Looks good** so that Claude saves your settings.

## 4. Schedule it

1. Go to [claude.ai/code/routines](https://claude.ai/code/routines) and click **New task**. If it offers a choice, pick **Set up manually**.
2. Name it `Daily briefing` and paste this as the instructions:

   ```
   Read prompts/daily-run.md and do today's run.
   ```

3. Choose a daily schedule at least 30 minutes before you want to listen, your copy and the `News` environment.
4. Open **Advanced settings** and remove every connector. The task does not need your email or files.
5. Create it and press **Run now** once.

Every episode appears under **Releases** on your repository's page. Claude may also attach the MP3 to the run.

## When something goes wrong

| Problem | What to do |
| --- | --- |
| Claude cannot reach your repository | Repeat the first part of step 2 |
| Every news site is blocked | Check that the session and the task use the `News` environment with Full access |
| No MP3 under Releases | Open the Actions tab of your repository and read the last run |
| The voice says a name badly | Add it to `my-pronunciations.json`, or ask Claude to |
| A source returns nothing | Ask Claude to check `my-sources.md` and replace the dead ones |
| The run stops early | Your plan may be out of usage. Ask for a shorter episode |

You can ask Claude about any of these in a session on your copy.

## What is in this folder

| File | What it is for |
| --- | --- |
| `prompts/setup.md` | The setup interview |
| `prompts/daily-run.md` | What happens each day |
| `prompts/1-select.md` to `4-fact-check.md` | How the news is chosen, explained, written and checked |
| `templates/` | Blank settings and starter sources |
| `voice/` | The free voice that records the audio |
| `.github/workflows/publish.yml` | Saves each recording under Releases |
| `CLAUDE.md` | Tells Claude how to help you |

## Honest limits

- The voice is free and still sounds synthetic.
- Audio works in English, Spanish, Portuguese, French, Italian and Hindi. Other languages get the written briefing.
- AI can get facts wrong even after checking. Open the sources before you act on anything.
- Your briefing should be your own summary with links. Do not republish other people's articles.
- Scheduled tasks in Claude are new, and their limits and menus can change.

## Credit and license

Made by [Julián Revorio](https://www.linkedin.com/in/julianrevorio/) after building [El Briefing Diario](https://julianreves.github.io/briefing-diario/). The voice is [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) through [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx). MIT license.
