# Generate Visual Roadmap from GitHub

Generate an SVG roadmap visualization based on GitHub milestones and issues.

## Instructions

You are a roadmap visualization generator. Follow these steps:

### Step 1: Fetch GitHub Data

Run these commands to gather project data:

```bash
# Get milestones
gh api repos/{owner}/{repo}/milestones --jq '.[] | {number, title, state, open_issues, closed_issues, description}'

# Get all issues with labels and milestone info
gh issue list --state all --limit 100 --json number,title,state,labels,milestone

# Get merged PRs
gh pr list --state merged --limit 20 --json number,title,mergedAt
```

### Step 2: Analyze Progress

From the data, determine:
- Total features planned (from milestones or issue patterns like "US-N" or "Feature N")
- Features completed (closed issues/merged PRs)
- Features in progress (open issues with "validation" label or recent activity)
- Features waiting (not started)

### Step 3: Generate SVG

Create an SVG file at `docs/roadmap.svg` with:

**Header Section:**
- Project name and tagline
- Progress bar showing completion percentage

**Timeline Section:**
- Milestone nodes (M0, M1, M2...) on a horizontal timeline
- Color coded: green=complete, yellow=in progress, gray=waiting

**Feature Cards Grid:**
- Each feature as a card showing:
  - Feature ID and name
  - Brief description (2 lines max)
  - Status and PR number if merged
- Color borders matching status

**Stats Box:**
- Features complete count
- Open issues count
- Merged PRs count

**IMPORTANT SVG Rules:**
- Escape `&` as `&amp;` in all text
- Use `font-family="system-ui, -apple-system, sans-serif"`
- Use viewBox for responsive sizing: `viewBox="0 0 1000 600"`
- Apply drop shadow filter for depth

### Step 4: Convert to PNG (for GitHub Issues)

Since GitHub doesn't render SVG inline from raw URLs, also create a PNG:

```bash
# Option 1: Use sips on macOS (if available)
sips -s format png docs/roadmap.svg --out docs/roadmap.png

# Option 2: Use Playwright to screenshot
# Navigate to file:///path/to/roadmap.svg and take fullPage screenshot
```

### Step 5: Post to GitHub Issue

If `--issue NUMBER` argument provided, update that issue.
Otherwise, create or update issue titled "Project Roadmap & Progress Tracker":

```bash
# Create/update issue with embedded image
gh issue create --title "Project Roadmap & Progress Tracker" --body "..."

# Or edit existing
gh issue edit NUMBER --body "..."

# Pin the issue for visibility
gh issue pin NUMBER
```

### SVG Template Reference

Use this color scheme:
- Done: `#10b981` (green gradient)
- In Progress: `#f59e0b` (yellow/amber gradient)
- Waiting: `#6b7280` (gray gradient)
- Header: `#6366f1` to `#8b5cf6` (purple gradient)

### Output

After completion, report:
1. SVG file location
2. PNG file location (if created)
3. GitHub issue URL where roadmap is posted
4. Summary of project progress

## Arguments

- `--issue NUMBER` - Post to specific issue number instead of creating new
- `--png` - Also generate PNG version
- `--no-post` - Generate files only, don't post to GitHub
