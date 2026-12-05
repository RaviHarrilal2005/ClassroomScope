# Showcase demo script (Wednesday 2026-12-10)

This is the script for the showcase: about 10 minutes on stage, then questions.
The audience is professors and sponsors, not engineers, so the script talks
about what the dashboard shows and why, and keeps the code out of it.

Presenters (proposed; the team should confirm). Stage owners come from the
"Who" column in NEXT_STEPS.md.

| Presenter | Covers |
|---|---|
| Ravi | Opens and closes; the dashboard; stance; aggregation |
| Juan | Collection and classification (pipeline stages) |
| MDalien, vmarkkk | Security |
| Esmeralda | Topic |
| Deena | Sentiment, comment sentiment, "How readers react" |

## 1. Setup checklist (before going on stage)

Do all of this on the machine that will be connected to the projector,
the day before if possible.

1. Install Git LFS, then in the repo run `git lfs pull`. The topic model
   (441 MB) must be the real file, not a pointer.
2. Check `backend/.env` is present and filled in: `SUPABASE_URL` (the API
   endpoint), `SUPABASE_KEY` (the secret key), and the `TRUSSED_*` keys.
   Without the Trussed keys, stance and classification fall back or stub,
   and live collection fails up front. Do not show the file on screen.
3. From `backend/`, run `pip install -r requirements.txt` if the environment
   is new, then `python app.py`. No success line prints. If the output says
   `is a Git LFS pointer, not the model`, go back to step 1. After the
   warm-up run (step 6), check that the topic row has no grey **stub** tag.
4. From `frontend/`, run `npm install` if the environment is new, then
   `npm run dev`.
5. Open http://localhost:5173. The dashboard should show real article
   counts and charts, not placeholder text.
6. Warm up RoBERTa beforehand. The first sentiment run on a machine
   downloads the model (over 1 GB) and is slow. In the Pipeline runs tab,
   click **Run on 5 stored articles** once, and wait for the run to finish
   (ideally with status `completed`). This writes to the shared database, as
   the run in section 2 step 9 will. Do the warm-up the day before so the
   model download doesn't happen on stage.
7. Do not click **Start a run** during the showcase. It fetches new news,
   and if nothing relevant is found every later stage is skipped.
8. Prepare a backup. Set one filter (for example Stakeholder), copy the
   address bar, and paste it into a note, so the filtered view can be opened
   if the live page fails. Also keep a screenshot of a completed run in the
   Pipeline runs tab.
9. Check the theme. The dark theme follows the operating system setting, and
   there is no toggle in the dashboard. Set the OS before the talk.

## 2. Demo flow (about 9 minutes)

Start on the **Dashboard** tab with the page already loaded.

1. **Opening (Ravi, about 1 min).** Point at the title and tagline,
   "Generative AI in education, as the news and its readers see it," and
   the headline below the top bar.
   Say: "This is news coverage of generative AI in education, and what
   readers say under those articles, collected and analysed automatically."

2. **Filters (Ravi, about 45 s).** In the Filters panel, choose a value
   from **Stakeholder**. Watch the charts change.
   Say: "Every chart and the article table follow these filters." Then click
   **Clear filters**.

3. **Search (Ravi, about 45 s).** Type `cheating` in
   **Search articles and comments** and click **Search**. Scroll to the
   **Comments** section.
   Say: "We can search the article text and the reader comments together."
   Then click **Clear filters**.

4. **Top topics (Esmeralda, about 1 min).** Point at **Top topics**.
   Say: "Each article gets a topic from a saved topic model. The card also
   shows how many articles fit no topic yet."

5. **Sentiment and stance (Ravi, about 1 min).** Point at **Sentiment toward
   GAI in education**, then **Stance toward GAI in education**.
   Say: "Sentiment is the tone of the article. Stance is whether it comes
   down for or against generative AI in education. The stance labels come
   from an LLM, and we have not yet checked them against human labels. That
   check is the next step."

6. **Reader comments (Deena, about 45 s).** Point at **How readers react**.
   Say: "This is the tone of the reader comments, from the articles that have
   comments. Only comments that passed our security screen are counted."

7. **Breakdowns (Ravi, about 1 min).** Scroll to **Sentiment by month** (or
   **Sentiment by quarter** when the span is long), then **Sentiment by
   stakeholder** and **Sentiment by topic**. Hover one month.
   Say: "Each bar is the share of that group's articles that are negative,
   neutral or positive. The headline names the most negative group only when
   there are enough articles to say it."

8. **Articles and export (Ravi, about 30 s).** Point at the **Articles**
   table. Click **Export CSV** to show it downloads the rows on screen.
   Say: "Anyone can take the same list we use into their own spreadsheet."

9. **Pipeline runs (Juan, then the others, about 2.5 min).** Click the
   **Pipeline runs** tab. Click **Run on 5 stored articles**. The run appears
   at `running`, with every stage `pending`, and the **Start a run** button
   reads **Run in progress…**. That is expected: the run continues in the
   background and the page polls it every two seconds.
   Say (Juan): "This run reuses five articles we already have, so it fetches
   nothing new. Collection is the first stage; I will come back to
   classification, which labels each article's stakeholder and source type."
   Say the lines in order while the run goes. The five analysis stages run
   at the same time, so don't wait for each one:
   - Juan: "Classification labels each article's stakeholder and source type
     with the LLM, with a keyword scorer as fallback."
   - MDalien or vmarkkk: "Security screens every article and reader comment
     before any analysis; if screening fails, analysis is skipped."
   - Esmeralda: "Topic uses a saved model. If its file is missing, this stage
     shows the stub tag and says so."
   - Deena: "Sentiment and comment sentiment run RoBERTa, with VADER as a
     fallback."
   - Ravi: "Stance asks the LLM for each article's position, and records the
     method on every row."

10. **Close (Ravi, about 30 s).** When the run shows `completed`, click
    **Dashboard**, reload the page, and point at the figures again.
    Say: "The same pipeline that just ran feeds these charts. Everything you
    saw is from the team's database, and the next steps are the stance
    check and a record of each run's figures."

If the run is still going when step 10 is due, skip the wait and close on the
dashboard. Say: "The run is still finishing; the stage table shows where it is."

## 3. If something goes wrong

**A run stays at `running`.** Runs live inside the server process, so do not
restart `python app.py` during the show: a restart leaves the run stuck, and
a stuck run blocks the next one. Don't edit files, `git pull` or switch
branches in the repo while it runs. Debug mode reloads on any change, which
is a restart. If the stage table has not moved by the time
you need the run, switch to the backup (the filtered-view URL and the
screenshot). Tell Ravi afterwards, who can close the run in the database, as
run #66 was closed by hand.

**A stage shows `skipped`.** An earlier stage found nothing to analyse. On a
run that started with **Start a run** this means no relevant news was found.
Click **Run on 5 stored articles** instead; it reuses stored articles and
fetches nothing.

**No articles show.** Check the Filters panel first: click **Clear filters**.
If the page is empty with no filters, the backend is probably not running.
Check the `python app.py` window. A page started with `run_dev_server.py`
shows no articles by design.

**Topic shows as a stub.** The Pipeline runs tab marks the Topic stage with a
grey **stub** tag. The Top topics card still works, because it reads topics
already in the database. Only new runs on this machine skip topic. The backend
log will say `is a Git LFS pointer, not the model` if the model file is
missing. Fix: `git lfs pull`, then restart `python app.py` between runs (not
during the talk). Otherwise, say plainly that new topics are not available on
this machine.

**The page does not load.** Use the backup URL. If that also fails, show the
screenshot of the dashboard and the completed run.

## 4. Likely audience questions

**Can I compare two stakeholders or two topics at once?**
Not yet. Each filter takes one value. The Sentiment by stakeholder and
Sentiment by topic charts show all groups side by side, which covers most
comparisons.

**Are the stance labels accurate?**
We do not know yet. The labels come from one LLM call per article and have
not been checked against human labels. The stance confidence is the model's
own and is close to the same value for almost every article, so it does not
separate sure labels from unsure ones. The check is planned: hand-label about
50 articles and report the agreement (Cohen's kappa).

**Does a figure change between runs? Can you show trends over time?**
The figures are recalculated from the stored articles each time the dashboard
loads. Nothing records the figures per run, so runs cannot be compared over
time yet. The sentiment by month chart shows trends in the articles' dates,
not in the pipeline's history.

**Is the dashboard up to date after a run?**
Mostly. The data is cached for up to 60 seconds, so a reload right after a run
may show the previous figures for a minute.

**Can we restrict who starts a run?**
Login was dropped from the project's scope by the professors and sponsors on
2026-11-08. Anyone who can reach the app can start a run, and no run asks for
confirmation. Limiting runs to local use is the fix if this changes.

**Why does the headline only name a group sometimes?**
It names a group or topic only when at least 20 articles are involved. That is
a fixed cut-off, not a significance test. At 20 articles, one article still
moves a share by about 5 points.

**Does this cover every outlet?**
No. Articles come from NewsAPI, GNews, eight RSS feeds and The Guardian,
which is fetched by a separate script. Reader comments come only from The
Guardian, so "How readers react" covers a narrower slice of the coverage
than the other charts.

**Can we export more than the table?**
Export CSV gives the article list with the columns on screen. It does not
include full text, reader comments, or per-classifier results.

**Does it scale?**
The filters are applied in Python over the whole stored corpus, behind a
60-second cache. That is fine at the current size, but it will slow down as
the corpus grows, and the article table shows every match with no paging.
