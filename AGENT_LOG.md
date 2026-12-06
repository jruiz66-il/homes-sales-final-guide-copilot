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

## 2026-12-06: Campus-area property tax burden

- **Asked:** "Read AGENTS.md first. My report page is already on main. Q6. For each campus area, what is the total annual property tax as a percent of the total sale price? Add up tax_annual_amount and add up sale_price for the campus area, then divide the first sum by the second.

Use rows with:

A valid sale_price from $10,000 to $5,000,000, inclusive.

A tax_annual_amount greater than 0.

A tax_annual_amount less than 10% of the sale price.

Identify the campus area with the highest tax burden and the one with the lowest. The visualization should be a dot chart Following with the visualization, I also want you to include a written answer following the visualization and answer the question as well. The answer should answer the main question. Additionally, the users should have the option to view the information in a table as well. Where there should be a button labeled “View these numbers as a table as well”

When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added Q6 with an accessible dot chart, a computed high/low answer, and a toggleable table of qualifying sale counts and summed taxes/prices. All figures are calculated in the browser from the CSV using the requested filters.
- **Checked or changed:** Independently recalculated the campus aggregates from the CSV. University of Illinois Urbana-Champaign has the highest burden (1.9298%); Purdue University has the lowest (0.6301%). The browser rendered 11 dots and 11 table rows; the table toggle expanded and collapsed, and the console reported no errors. JavaScript syntax and `git diff --check` passed.

## 2026-12-06: City median prices by bedroom count

- **Asked:**
  ```text
  Read AGENTS.md first. My report page is already on main. Q7. For a selected number of bedrooms (exactly that number), which city has the lowest median sale price? Show every city's median sale price and number of sales for that bedroom count.

  Requirements:

  Allow visitors to select an exact bedroom count. There should be an option where the user can click a drop down box and be able to change the amount of bedrooms abd the date thus should then change.

  Calculate the median sale price for each city using only sales with that exact bedroom count.

  Show the number of sales used for each city.

  Identify the city with the lowest median sale price. Based on when the user changes the amout of bedrooms the types of answers should also change and the visualization following should also change. The visualization should be a bar chart Following with the visualization, I also want you to include a written answer following the visualization and answer the question as well. The answer should answer the main question. Additionally, the users should have the option to view the information in a table as well. Where there should be a button labeled “View these numbers as a table as well”

  When you are done, commit the changes and open a pull request into main.
  ```
- **Agent produced:** Added Q7 with an exact-bedroom selector, city median-price bars and counts, a lowest-price answer, and a table that updates with the selection. It uses the report's $10,000–$5,000,000 valid-price range and lists cities with zero qualifying sales in the table.
- **Checked or changed:** Independently computed medians from the CSV and verified the displayed lowest results for 1, 2, 3, and 34 bedrooms. In the browser, changing the selector updated the answer, chart, and 18-row table; cities without one-bedroom sales appeared with zero counts. JavaScript syntax, unique IDs, `git diff --check`, and the browser console passed.

## 2026-12-06: City median days on market by price range

- **Asked:**
  ```text
  Read AGENTS.md first. My report page is already on main. Q8. For a selected price range, which city has the shortest median days on market? Show every city's median days on market and the number of sales used.

  Requirements:

  Allow visitors to enter any minimum and maximum price, not only preset ranges.

  Include both endpoints of the selected price range.

  Calculate days on market as contract_date minus list_date.

  Only include rows with both dates.

  Identify the city with the shortest median days on market.

   apply the valid sale-price rule of $10,000 to $5,000,000, inclusive. Do not count sales outside that scope, even if a visitor enters a higher price.
  The user should be able to write a minimum price and a maximum price on their own and the visualization should the show and change based on the users input. The visualization should also be a dot. Where there is a line for each location connecting to the dot and then the shortest medians should also be colored Following with the visualization, I also want you to include a written answer following the visualization and answer the question as well. The answer should answer the main question. Additionally, the users should have the option to view the information in a table as well. Where there should be a button labeled “View these numbers as a table as well”

  When you are done, commit the changes and open a pull request into main.
  ```
- **Agent produced:** Added Q8 with editable price inputs, a per-city days-on-market dot chart and counts, a shortest-median answer, and a table toggle. Filters include both entered endpoints while capping eligible prices at $10,000–$5,000,000 and excluding rows missing either date.
- **Checked or changed:** Independently recomputed all 18 city medians and counts from the CSV (28,028 qualifying dated sales); the browser output matched. Verified that a $1,000,000–$1,000,000 range includes that endpoint, a maximum above $5 million returns the same results as the cap, an out-of-scope range returns no sales, the table toggles, and the browser console is clean.
