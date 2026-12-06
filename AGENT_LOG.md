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

## 2026-12-06: Monthly sales by city and year

- **Asked:**
  ```text
  Read AGENTS.md first. My report page is already on main. Each question must have its own section with user inputs, a written answer, and a chart. Both the written answer and chart must update dynamically whenever the visitor changes the inputs.

  Q9. For a selected city and year, how many sales were recorded in each month, January to December? Use all rows with a sale date. Identify the month with the most sales.

  Requirements:

  Allow visitors to select a city and year.

  Show all twelve months, including months with zero sales.

  Count sales using all rows with a valid sale_date.

  Do not apply the $10,000–$5,000,000 price rule to Q9.

  Identify the month with the highest number of sales. There should be a drop-down for every unique city and then there should also be a drop down for evert available drink. the user should be able to click any combination and there should be a bar chart that updates based on the user choices. The busiest month should be hughlighted in a blue color aas well. The y axis of the visualization should be sales and then the x axis should be the Month of sale with the year that the user picks. Additionally, the title of the bar graph should be "Sales recorded each month in whatever location users picks following with the year. Following with the visualization, I also want you to include a written answer following the visualization and answer the question as well based on the inputs that the user picks and the answer should be based on what the visualization shows. The answer should answer the main question. Additionally, the users should have the option to view the information in a table as well. Where there should be a button labeled “View these numbers as a table as well”

  When you are done, commit the changes and open a pull request into main.
  ```
- **Agent produced:** Added Q9 with dynamic city/year selectors, twelve monthly bars (busiest month in blue), a monthly answer, and a table toggle. Monthly counts use rows with valid `sale_date` values and do not filter by sale price.
- **Checked or changed:** Independently counted CSV rows and verified the chart, answer, and table for Gainesville, FL in 2025 and Davis, CA in 2023, including January and February zero-count months. Gainesville's 2025 total includes five sales outside the $10,000–$5,000,000 range. Confirmed 18 city options, four available years, dynamic table/chart updates, JavaScript syntax, and no browser console errors.

## 2026-12-06: Median campus distance by budget and bedrooms

- **Asked:** "Read AGENTS.md first. My report page is already on main. Q10. For a selected campus area, maximum budget, and minimum number of bedrooms, what is the median distance to campus (miles_to_campus), and how many sales meet the conditions?

Requirements:

Allow visitors to select a campus area.

Allow visitors to enter any maximum budget.

Allow visitors to enter a minimum bedroom count.
After the user is finished writing these 3 commands the visualization and answer should change by itself
Calculate the median miles_to_campus for matching sales.

Display the number of sales meeting the conditions.

For Q10, apply the valid sale-price rule of $10,000 to $5,000,000, inclusive, and ensure the maximum budget includes its endpoint.There should also be a histogram chart for the Distance to campus for matching homes near illinois
When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added Q10 with automatic campus, maximum-budget, and minimum-bedroom filters; a computed matching-sales count and median miles to campus; and a one-mile-bin histogram. Illinois is the default campus, and the valid sale-price and user-budget endpoints are inclusive.
- **Checked or changed:** Independently recalculated Q10 from the CSV: the default Illinois selection has 3,663 qualifying sales and a 2.8-mile median; Illinois with a $250,000 budget and at least 3 bedrooms has 1,502 sales and a 2.7-mile median; Purdue with those filters has 1,218 sales and a 3.4-mile median. In the browser, each input changed the answer and histogram, the chart's 16 bins summed to the displayed count, a zero-budget selection showed zero matches, and the $250,000 endpoint included 36 more qualifying sales than a $249,999.99 budget. Confirmed JavaScript syntax, unique IDs, clean `git diff --check`, and no browser console errors.

## 2026-12-06: Explaining each visualization

- **Asked:** "Read AGENTS.md first. My report page is already on main. Make sure that for each visualization, there is a reason explaining as to why we are seeing the results we are seeing. Do not just simply state the value with another value as the answer. The answer should explain the question and fully provide inisghts for someone who is not familiar with the data. Go back and ensure that the reasoning provided for each answer is enough, even for the visualization where the user can change their own values. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Expanded the written explanations for all ten visualizations with data-derived comparisons, sample sizes, plain-language descriptions of what the measures mean, and relevant dataset limitations. The explanations for the selectable bedroom, price, month/year, and campus-distance analyses update with their selected values.
- **Checked or changed:** Verified all ten answers render from the CSV in the browser, changed Q7–Q10 inputs and confirmed the answer text updates, and checked empty-result states for Q8 and Q10. Confirmed explanatory text for tied results and outlier handling, JavaScript syntax, `git diff --check`, and no browser console errors.

## 2026-12-06: Clarifying the Q10 distance chart

- **Asked:** "Read AGENTS.md first. My report page is already on main. I want to update the visualization and the question in question 10 to "For a chosen campus are, budget and number of bedrooms, how far are the homes? There should be a drop down for the "Campus area" and a maximum budget in US dollars, and then minimum bedroom. There should also be a visualization for The distance to campus matching homes near whatever campus was being chosen. The visualization shoudl also be a bar chart where the x axis in straight-line miles. There should also be an answer provided folliwng the same conditions provided in the previous command. This visualization should answer For a selected campus area, maximum budget, and minimum number of bedrooms, what is the median distance to campus (miles_to_campus), and how many sales meet the conditions?When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Clarified Q10's question and US-dollar budget label, explicitly labeled the bar chart's x-axis as straight-line distance to campus in miles, and aligned its title, accessibility text, and explanation with the requested chart. Preserved the dynamic filters, computed median and count, and inclusive $10,000–$5,000,000 valid-price rule.
- **Checked or changed:** In the browser, the default Illinois selection showed 3,663 sales and a 2.8-mile median; Purdue with a $250,000 maximum and at least 3 bedrooms showed 1,218 sales and a 3.4-mile median. All one-mile bars summed to the displayed matching count, a zero budget showed zero matches, the chart labels changed as expected, and the budget endpoint included 57 additional sales compared with $249,999.99. JavaScript syntax and `git diff --check` passed, with no browser console errors.

## 2026-12-06: Interactive market dashboard filters and map

- **Asked:**
  ```text
  Read AGENTS.md first. My report page is already on main.
  Currently right now the map does not look visually, the map itself should in a light theme and then when the user clicks on the dark mode option tahts in the whole website it should change. The map itself should not be originally in dark mode. Also the map should look large as of right now it is smooshed together; the map should be large enough to be able to be seen clearly. Above th map thgere should be a a section for filters, with the following filters: Campus area being a drop down box, City being a drop down box as well, years of sale, bedrooms, garage, basement, fireplace The default answer should be "any" but users should be able to click on a differnt option if they wnat to. Home feature filter. Filter by garage, basement, or fireplace. Treat blanks as unknown, not as "no": offer Any, Yes, No, and Unknown as choices.
  Shareable filters. The current filter settings are saved in the page address, so opening a copied link shows the same view.
  Side-by-side comparison. Select two campus areas or cities and compare at least their median sale price and number of sales side by side.
  Sortable table. A results table that sorts when a column header is clicked.When you are done, commit the changes and open a pull request into main.
  ```
- **Agent produced:** Reworked the report’s market dashboard with a large light-by-default map that follows the site theme toggle; Any-default campus, city, year, bedroom, and home-feature filters; URL-saved filters and comparison selections; campus/city comparison cards; and a sortable, paginated results table. Empty garage, basement, and fireplace values are preserved as unknown, and the dataset files remain unchanged.
- **Checked or changed:** In the browser, the map rendered at 1,044 × 457 CSS pixels in light mode and changed to its dark palette with the site toggle. The dataset loaded 35,442 sales; the Unknown basement filter returned 14,226 rows, with every displayed basement value labeled Unknown. Garage Unknown returned zero because that source column is 100% filled. Compared Ann Arbor and Madison by city, verified median prices and sales counts updated under shared filters, and reloaded a URL containing all dashboard filters and both comparison locations to confirm they were restored. Sorting sale price worked in both directions, pagination advanced from rows 1–25 to 26–50, JavaScript syntax and `git diff --check` passed, and the browser console had no errors or warnings.

## 2026-12-06: Improving the campus map and market filters

- **Asked:**
  ```text
  Read AGENTS.md first. My report page is already on main. The US Campus area map still need improvements. Currently right now the map is still not clear as it it sill restrained and looks widers, I also want the US map to include the outlines of all the states and make sure that the locations of the scool are being addressed properly as there are some campuses that are not graphed correctly. Above the map I also wat key numbers following the map, taht is when a user clicks on a specifc campus, the numbers should update automatically. There should be metrics based on sales, median sale price, median days in market, and the median proice per sq ft. Abvove the key number updates, there should also be a filter section where on the left side thre is a drop dowmn for campus area, year of sale, bedrooms, garage, and basement, Meanwheile on the left side, the city, minimum price, maximum price, and fireplace. Minimum orice and max price should be boxes where a number can be types in. Additioanlyl, below these filters there should also be range filters with a slider and number inputs for "Distance from campus, in miles" and Year build. There should then be a butten that allows the filters to be reset and there should be a button tht allows users to copy the link for this view and share it to another indviduals and they should get the same view as well. When you are done, commit the changes and open a pull request into main.
  ```
- **Agent produced:** Replaced the approximate, borderless map with a larger state-outline map and campus landmark pins. Added the requested left/right filters, synced distance and build-year slider/number ranges, reset and copy-link buttons, and live sales, median price, median days-on-market, and median price-per-square-foot metrics. All statistics are computed from the CSV; price-per-square-foot excludes missing or zero living area.
- **Checked or changed:** Confirmed the map draws 51 state/DC shapes and 11 campus pins. Clicking the Michigan landmark filters to 3,021 sales and updates all four metrics; independent CSV calculations matched. Verified a combined campus/price/distance/build-year filter returned the expected 215 sales and medians, the share URL restored those filters after reload, slider and number controls stayed synchronized, and Reset restored the full 35,442-sale view. The browser console had no errors or warnings; the five original dataset files were not changed.

## 2026-12-06: Sorting indicators, report methods, and visual design

- **Asked:** "Read AGENTS.md first. My report page is already on main. In the table sales in views, add up ad arrows that allow the users ro click on each column and be able to organize and sort the data. The icon should show the sorted column and the direction as well. Also, add at the end of the website after question 10 a 'Reference' Data and methods section that states the rules you used (the price rule, how days on market is computed, and how missing values are handled) and cites the dataset. The data and methods section should have an explenation based on Price Rule, Days on Market, Palces and Dates, Median, ties and small groups, missing and impossible values, describng rows in tables, the interarctive map, how the numbers were checked, the types of charts that were utalized, and tye dataset citation that was used. Additionally, for all the website make sure to follow these stricts fonts, where the headings are serif font, and the text is sans serif, only the questions and soem part of the answers should be bolded. Overall, there should be a consistent and a small palette for the visualizations and interactive map. #003d5c #594e90 #bc4c96 #ff5f66 #ffa600 use these hex colors where the accent color is used for the answer in visualizations and then then a color os the vo ntrol, and then another color for everything else. Utalize black for all text. Ensure that each visualization has a title, legends, axis When you are done, commit the changes and open a pull request into main."
- **Preference updates:** Use a subset of the supplied palette; preserve dark mode with light text in that theme for contrast.
- **Agent produced:** Added ascending/descending icons and sort-state highlighting to the market-results table; added the Reference / Data and methods section after Question 10; applied serif headings, sans-serif body text, black text in light mode, and a consistent visualization/map palette. Added chart legends and labeled axes where they were missing.
- **Checked or changed:** Verified in the browser that all eight table headers sort in both directions and only the active column shows its direction; all 11 charts have a title, legend, and axis label, and the map has a legend. Confirmed the palette, heading/body font families, light/dark text contrast, and the Q1 chart's rendered layout. JavaScript syntax and `git diff --check` passed; the browser console had no errors, and no dataset files were changed.
