# skills-in-chrome

An agent skill that turns an AI prompt you keep retyping on web pages into a reusable Skill in Chrome (Gemini in Chrome). It decides whether the prompt belongs in a Chrome Skill, a Chrome Skill with reference files, a coding-agent skill, or no skill at all. For a Chrome Skill it drafts a page-aware `SKILL.md` (name, a description that says when to use it, short instructions, optional reference files), checks it against Chrome's documented limits with a script, and gives the verified steps to save it, run it with `/` or `+`, test it and manage it. It drafts only and never changes your browser.

```
npx skills add arm-pz/skills-in-chrome
```

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). The checker needs `python3` (standard library only).

Check it loaded: the skill `skills-in-chrome` appears in your agent's skill list.

## Ask it things like

- "Save this prompt as a Chrome skill: work out the protein per serving on any recipe page."
- "I'm tired of pasting the same prompt on every product page."
- "Make a Gemini in Chrome skill that compares products across my open tabs."
- "Should this prompt be a Chrome Skill or a Claude Code skill?"

## How it works

1. **Decide where the prompt belongs.** Page and tab reading jobs go to Chrome Skills; jobs that need scripts, a repo or a terminal go to a coding-agent skill; one-off questions need no skill.
2. **Collect the inputs.** The repeated prompt, the kind of pages, the output wanted, fixed context such as a style guide, and whether it spans tabs.
3. **Draft the Chrome skill.** Written for the current page and shared tabs, for a type of task rather than one page, with the trigger in the description so Gemini can apply it automatically.
4. **Check the draft.**

   ```
   python3 scripts/check_chrome_skill.py <skill-folder>/
   python3 -m unittest discover -s scripts
   ```

   The checker enforces Chrome's documented rules (name up to 64 characters, lowercase letters, numbers and hyphens; description up to 1024 characters; `metadata` as strings; no script or code files) and warns about missing triggers, instructions that send Gemini away from the page, fields Chrome drops on import, and undocumented reference formats.
5. **Save, run, test and manage.** Steps come only from Google's Help Center and blog posts, with a note where the rollout means an older layout may still show.

Worked drafts are in [`references/examples.md`](references/examples.md).

## Chrome Skills vs coding-agent skills

Chrome Skills and agent `SKILL.md` skills share a file format, but not a job. A Chrome Skill runs inside Gemini in Chrome on the page you are viewing and any shared tabs, and can be picked with `/` or `+` or applied automatically. Chrome imports skills in the open SKILL.md format, but keeps only `name`, `description` and `metadata`, and refuses skills that contain script or code files. A coding-agent skill can run scripts, work in a repo and use a terminal. This skill routes between the two; it does not replace `prompts-to-skill` or `draft-skill`.

## What it does not do

- Build coding-agent skills from a list of prompts: use `prompts-to-skill`.
- Build a coding-agent skill from a plain idea: use `draft-skill`.
- Tune an existing agent skill: use `tune-skill`.
- Automate the browser, or change Chrome or its settings for you.

## Credit

Based on Google's Skills in Chrome, from News from Google's X Article "70 of our most helpful tips and prompts of 2026", item 6: [x.com/NewsFromGoogle/status/2135763894199050439](https://x.com/NewsFromGoogle/status/2135763894199050439). Details come from Google's own pages:

- Chrome blog, "Turn your best AI prompts into one-click tools in Chrome" (Apr 14, 2026): [blog.google](https://blog.google/products-and-platforms/products/chrome/skills-in-chrome/)
- Chrome blog, "Get more done in Chrome with 3 updates to skills" (Dec 10, 2026): [blog.google](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- Chrome Help Center, "Customize your Gemini in Chrome experience": [support.google.com/chrome/answer/16988996](https://support.google.com/chrome/answer/16988996)
- Chrome for Developers, "Build and import agent skills in Gemini in Chrome" (Nov 17, 2026): [developer.chrome.com](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)

This skill restates that guidance in its own words. Unofficial; not affiliated with Google. Skills updates roll out gradually, so menus can differ between Chrome installs.

## Nearby names

`litingyes/chrome-skills` is an unrelated repo of agent skills for Chrome, and `haigpapa/gemini-chrome-skills` is a collection of ready-made Gemini in Chrome skills. This repo is `skills-in-chrome`, a Skillsmith skill that helps you design your own Chrome Skills.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Routing decision, inputs, drafting rules, checker, save/run/test steps, output shape |
| `scripts/check_chrome_skill.py` | Checks a drafted Chrome skill against Chrome's documented rules |
| `scripts/test_check_chrome_skill.py` | 23 tests: `python3 -m unittest discover -s scripts` |
| `references/chrome-skills-guide.md` | Verified UI steps, requirements, format rules and limits |
| `references/examples.md` | Worked drafts: recipe macros, tab comparison, style guide, and a hand-off case |
| `references/source-notes.md` | Sources and credit |
| `references/trigger-cases.md` | 12 trigger cases |
| `evals/evals.json` | Eval prompts for the skill itself |

## License

MIT-0. See `LICENSE`.
