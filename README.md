# Job Search Skills for Claude

A collection of four independent skills that turn Claude into a job search co-pilot. Each skill handles a different part of the job search workflow — from finding roles and analyzing fit to filling out applications and finding referrals.

Built for [Cowork](https://claude.ai) and [Claude Code](https://docs.claude.com/en/docs/claude-code).

## The Skills

| Skill | What it does |
|-------|-------------|
| **[job-analyzer](./job-analyzer/)** | Analyzes a job posting against your resume, suggests targeted resume tweaks, drafts an intro email, researches the company, and gives an honest compatibility assessment. |
| **[job-crawler](./job-crawler/)** | Crawls a company's careers page (Lever, Greenhouse, Ashby, etc.), filters for relevant roles, and ranks the top 3 matches against your background. |
| **[job-form-filler](./job-form-filler/)** | Navigates to a job application form and fills out every field using your profile data and resume. Stops before submitting so you always review first. |
| **[network-finder](./network-finder/)** | Searches your LinkedIn connections and an optional referral spreadsheet to find warm intro paths at a target company. |

Each skill works independently — install one or all four.

## Quick Start

### 1. Copy skills to your skills directory

```bash
# Clone the repo
git clone https://github.com/sameergdogg/job-search-skills.git

# Copy the skills you want (example: all four)
cp -r job-search-skills/job-analyzer ~/.claude/skills/
cp -r job-search-skills/job-crawler ~/.claude/skills/
cp -r job-search-skills/job-form-filler ~/.claude/skills/
cp -r job-search-skills/network-finder ~/.claude/skills/
```

> **Note:** The exact skills directory path depends on your setup. For Cowork, skills live in your mounted `.skills/skills/` folder.

### 2. Configure your profile

Copy the example config and fill in your details:

```bash
cp config.yaml.example ~/.claude/skills/config.yaml
```

Edit `config.yaml` with your personal info, resume Google Doc ID, skill domains, and preferences. See [config.yaml.example](./config.yaml.example) for documentation on every field.

**Or skip this step entirely** — each skill will walk you through a guided setup on first run, asking only for the fields it needs and saving them to `config.yaml` automatically.

### 3. Use the skills

Just talk to Claude naturally:

- *"Check out what Stripe has open"* → triggers **job-crawler**
- *"What do you think of this role? [paste URL]"* → triggers **job-analyzer**
- *"Fill this out for me: [application URL]"* → triggers **job-form-filler**
- *"Do I know anyone at Airbnb?"* → triggers **network-finder**

## Configuration

All four skills share a single `config.yaml` file stored one level above the individual skill folders. This means you configure your profile once and all skills use it.

The config covers:

- **Personal info** — name, email, phone, location, links
- **Resume** — Google Doc ID, variant names, profile summary
- **Achievements** — optional brag doc / achievement tracker
- **Skill domains** — your transferable skills for job matching
- **Preferences** — experience level, location filters, primary specialty
- **Network** — referral spreadsheet URL, LinkedIn profile
- **EEO** — voluntary demographic preferences for application forms

See [config.yaml.example](./config.yaml.example) for the full schema with comments.

## Requirements

- **Claude** via Cowork or Claude Code with browser tools enabled
- **Google Drive** access for resume documents (the skills fetch your resume via Google Drive)
- **LinkedIn** login in the browser (for network-finder)
- **Browser tools** (read_page, get_page_text, form_input, etc.) — these come standard with Cowork and Claude Code

## How It Works

These skills are pure markdown instruction files (SKILL.md) that teach Claude specialized workflows. There's no code to install or dependencies to manage — just copy the folders and go.

Each skill:
1. Reads your config on startup (or guides you through first-run setup)
2. Fetches your resume and relevant documents from Google Drive
3. Uses browser tools and web search to gather information
4. Presents results in a scannable format in the chat

## Contributing

Contributions welcome! If you improve a workflow, add support for a new ATS platform, or build a new job search skill, please open a PR.

## License

MIT — see [LICENSE](./LICENSE).
