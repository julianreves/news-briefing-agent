# Setup interview

Use this when the person says something like "set up my briefing". Your job is to ask a few questions, write their three personal files, show them a sample and leave them ready to schedule it. Assume they are not technical. Explain things in plain words and in their language.

Start with one or two sentences: you will ask a few questions, record a short sample and then show them how to make it run every day.

First, check that you can reach the news: download any feed listed in `templates/sources/world.md` with `curl`. If it is blocked, stop and help them fix it before asking anything else. In claude.ai/code they need an environment with **Network access** set to **Full**: on the screen for a new session, open the environment selector under the message box, choose **New environment**, name it `News`, open **Network access**, choose **Full** and press **Add environment**. Then they start a new session with that environment.

Ask these one small group at a time, and offer a default for each:

1. What language should the briefing be in?
2. Which countries and topics do you care about? Suggest three to five sections.
3. How long should it be? Default 10 minutes.
4. Who is listening? For example: "me, I run a small business".
5. What is the show called, and what is your timezone?

Then:

1. Copy `templates/my-briefing.md` to `my-briefing.md` and fill every blank with their answers. Choose a voice from `voice/voices.md`. If their language has no voice there, tell them and turn audio off.
2. Build `my-sources.md` from the packs in `templates/sources/`. For a country or topic without a pack, search for respected outlets that publish open feeds, open each feed to confirm it works and has recent items, and show the list for approval.
3. Copy `templates/my-pronunciations.json` to `my-pronunciations.json`. Add names they expect to hear often, if they give any.
4. Make a short sample: one story per section, no more than two minutes. Follow steps 1 to 8 of `prompts/daily-run.md`, with the short length. Save it with `-sample` added to the date in the file names, so it does not count as today's episode. Send them the MP3 with the tool that sends files to the user (it may be called `SendUserFile`, and you may have to search your tools and load it first).
5. Ask what they would change and update `my-briefing.md`.
6. Save their three personal files to the **main** branch: commit them and run `git push origin HEAD:main`. The daily task only reads the main branch, so this step matters. If the push is refused, open a pull request and ask them to press Merge. Then confirm the files are on main.
7. Finish by telling them how to schedule it, exactly like this, in their language:
   - Go to https://claude.ai/code/routines and click **New task** (or **New routine**). If it offers a choice, pick **Set up manually**.
   - Name it `Daily briefing` and paste this as the instructions: `Read prompts/daily-run.md and do today's run.`
   - Choose a daily schedule, at least 30 minutes before they want to listen.
   - Choose this repository and the `News` environment.
   - Open **Advanced settings** and remove every connector. The task reads web pages and does not need access to their email or files.
   - Create it and press **Run now** once.
   - Every episode appears under **Releases** on the repository's page.
