# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-12-05: Comparing city mean-price ranks

- **Asked:** "Q3. Rank the cities by mean sale price twice: once using all rows, and once using only sales with a sale_price from $10,000 to $5,000,000, inclusive. Which cities change rank, and by how many positions? Rank 1 is the highest mean

Show both rankings clearly and make it easy to compare the changes in rank. Use city and state together as the city identifier. There should be a slope chart as a visualization that shows how each city moves in a rank utilizing different colors. Utalize the blue color to represent when a city was ranked up and use a green color to represent when a city was ranked down and then use a gray color to represent that they are the same rank"
- **Agent produced:** Added a Q3 comparison with complete rankings, mean prices, rank movement, and a color-coded slope chart calculated from the CSV in the browser.
- **Checked or changed:** Recalculated rankings directly from all 35,442 CSV rows and verified the rendered page has 18 table rows and 18 chart lines. Athens moves down 2 places; Madison and State College each move up 1. The first attempt to read `AGENTS.md` used an incorrect absolute path; caught the mismatch with `pwd` and then read the repository file before editing.
