# Skills Pack

Every reusable skill I own, one folder per skill, each holding its own `SKILL.md`.

Built from my Notion **📚 Prompt Library** (18 skills) plus one method skill from **🎬 CONTENT LAB**.
Each `SKILL.md` keeps its own YAML frontmatter (name, description) and the full instructions.

## Skills

| Folder | Prompt title | What it does |
| --- | --- | --- |
| `content-rewards-ranking-3day` | 🇺🇸 3 Days US \| Best Campaigns | Ranks every qualifying organic TikTok clipping campaign launched in the last 3 days on Content Rewards, US audience judged from the rules, with a TOP 3 carrying reference video links, then saves the report in Notion and Drive in place of its previous one. |
| `content-rewards-ranking-20day` | 🇺🇸 20 Days US \| Best Campaigns | Same ranking job over the last 20 days, ranked by CPM then views then remaining budget, TOP 3 with reference videos, saved and replacing the previous report. |
| `content-rewards-ranking-3day-fr` | 🇫🇷 3 Days FR \| Best Campaigns | The 3-day ranking, with every campaign judged on a French audience (France, then Belgium, Switzerland, Luxembourg, Monaco). |
| `content-rewards-ranking-20day-fr` | 🇫🇷 20 Days FR \| Best Campaigns | The 20-day ranking, with every campaign judged on a French audience. |
| `campaign-reference-file` | 📌 Reference File \| One Campaign | Builds one permanent reference file for a single campaign: joins it, reads the rules, fills every field from the campaign or an official source, saves it and clears older references. |
| `campaign-picker` | ⚖️ Campaign Picker \| Best 5 · 2 · 1 | Takes the 3-day and 20-day reports, drops duplicates and invalid campaigns, and returns the best 5, the best 2 of those, and the single best one. |
| `content-rewards-cleanup` | 🧹 Content Rewards Campaign Cleanup & Safe Exit | Reviews every joined campaign and leaves only the ones confirmed to have zero activity, keeping anything with activity or uncertain status. |
| `prompt-editor` | 🛠 PROMPT EDITOR \| Edit Existing | Applies one requested change to an existing prompt and returns the whole new prompt plus a short list of what changed. |
| `save-prompt-as-asset` | 🔄 SAVE PROMPT AS ASSET \| Any Project | Saves any prompt verbatim as an asset in a named project: SKILL.md, TXT and PDF in Drive plus a Notion page with the full prompt and links. |
| `save-account` | 🔐 SAVE ACCOUNT \| One Account | Files one account's info in the ACCOUNT HUB project, one page per platform and account, with TXT and PDF in Drive and no passwords. |
| `antigem-security-quiz` | 🛡️ AntiGem Security Quiz Assistant | Reads an AntiGem security quiz screenshot and answers each question with the right option and a two-line Darija reason. |
| `content-lab-source-to-pages` | 🎬 CONTENT LAB \| Courses · Tools · Sources | Turns one video, post or site into a source page plus one page per tool, course, method or link, with TXT, PDF and SKILL in Drive. |
| `niche-finder` | 🔍 NICHE FINDER \| Reference Channels | Finds and ranks 10 short-form reference channels for a campaign, then delivers the best 5, the best 3, and a paste-ready block of video links. |
| `skill-builder` | 🧠 SKILL BUILDER \| Campaign PDF \| Editing Skill | Turns a campaign PDF, a reference prompt and reference videos into a clipping SKILL.md, an Antigravity production prompt and a rules checklist. |
| `clip-factory` | 🎬 CLIP FACTORY \| Setup + Produce 10 → 5 → 1 | Sets up the machine, then cuts 10 candidate clips from one campaign's allowed footage, ranks them to 5, and renders the one picked. |
| `add-app-or-site` | ➕ Add App or Site \| Essential Apps Pack | Adds apps and websites to the right page of My Essential Apps Pack, with verified official links and no duplicates, then rebuilds TXT, PDF and Google Doc. |
| `connect-app` | 🔗 Connect App \| Direct Link | Sends the official secure connection link for any app, then confirms the connection in one line once it is authorized. |
| `antigravity-android-install` | 🎥 Techhelper \| YouTube (CONTENT LAB) | Installs and sets up Google Antigravity on an Android phone with the Antigem APK, including the fixes for the "App not installed" error. |
| `files-links` | 🔗 FILES LINKS \| Clean + Unify | Finds one named Notion page, turns every raw file URL in its Files list into a short label carrying the link, mirrors the same shape in its Google Doc, then sweeps every page in the named projects for the same problem and adds the missing Files sections. |

## Notes

- Folder names are clean slugs: lowercase, hyphens, no emoji, no spaces.
- The prompt text itself is never edited here; it stays exactly as saved in Notion and Drive.
- The AntiGem plugin sits in `plugin/`: `manifest.json` plus `skills/*.md`, packed as `plugin/skills-pack-1.2.1.zip` (manifest version 1.2.1).
