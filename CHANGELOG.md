# Changelog

## 0.1.0 (2026-12-25)

- Initial release. Turns an AI prompt you keep retyping on web pages into a reusable Skill in Chrome (Gemini in Chrome): decides whether it belongs in Chrome Skills or a coding-agent skill, drafts a page-aware Chrome skill, checks it against Chrome's documented limits, and gives verified steps to save, run with / or +, test and manage it. Drafts only.
- Source credit: News from Google (@NewsFromGoogle), X Article "70 of our most helpful tips and prompts of 2026", item 6, https://x.com/NewsFromGoogle/status/2135763894199050439, and Google's Chrome blog, Help Center and Chrome for Developers pages on Skills in Chrome. Guidance restated in our own words.
- `scripts/check_chrome_skill.py`: checks name, description, metadata, unsupported fields and script files. Standard library only.
- Tests: 23 script tests pass; `check_skill.py` 0 fail, 0 warn; 12 trigger cases reviewed by hand, not executed in a live session.
