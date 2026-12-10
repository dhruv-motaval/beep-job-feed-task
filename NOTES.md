# NOTES

- Broke: `normalize_city` looked up aliases with the raw text but the keys are lowercase, so Bangalore, Delhi, Gurgaon and Navi Mumbai were never mapped. Now lowercased before lookup.
- Broke: `min_years` took the last number, so "0-2 yrs" and "1-3 years" freshers were dropped. Now the smallest number.
- Broke: `dedupe` was case-sensitive and used the raw city. Now lowercase company and title plus the normalized city, which also collapses the `?utm_source=feed` copies.
- Added `search()` (city, title-only `role_contains`, `fresher_only=True`, newest first by `posted_on`) and `app.py` (FastAPI `GET /jobs?city=&q=`).
- Threw away: my first idea of sorting inside `dedupe()`. It crashed the dedupe test (no `posted_on` there), so the sort lives in `search()`.
- Live on Vercel: https://beep-job-feed-task.vercel.app/docs (try `/jobs?city=Pune&q=analyst`).
- Not done: no pagination, no response model, no new tests for `search()`. Run from the repo root as `python -m pytest -q`.
- AI used: Claude Code to read the task, rebuild the starter repo, diagnose the failures and review. I wrote the code in the repo myself from its proposals; the prompts are in the form.
- `tests/test_feed.py` is unchanged and all 3 tests pass.
