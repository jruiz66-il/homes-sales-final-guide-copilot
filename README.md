# What do Home Sales Tell us Across College Towns? 

## What this site is for

This site is for individuals who are looking to purchase a house in college-town areas. The site allows exploration of housing sales across 18 different colleges and 11 campus areas. Prospective house buyers have the option to select a campus area and city to examine the number of sales with specific preferences. Users can then select a specific campus area, city, and price, and then filter homes based on additional attributes such as the number of bedrooms and whether a household has a garage, basement, or fireplace. 

The site then also provides general insights into housing trends, such as which cities have the highest median sale prices. With additional insights such as any price changes that have occurred throughout a specific year, how many days are there in a market, etc. These insights are provided to allow potential buyers to be able to compare and contrast the different house options within different locations even before having a preference or knowing what they are looking for. Thus, this site aims to help prospective home buyers to make more informed decisions based on the historical data and trends on households that have been in the market and have been purchased. 

## Live site

https://github.com/jruiz66-il/homes-sales-final-guide-copilot

## Data notes

This site uses the "College Town Home Sales Dataset" which includes housing sales from 18 college towns and 11 campus areas. 

**Campus Areas** 
- Purdue University 
- The Pennsylvania State University
- The University of Iowa
- The University of North Carolina at Chapel Hill
- University  of California, Davis
- University of Florida
- University of Georgia
- University of Illinois Urbana - Champaign
- University of Michigan
- University of Virginia
- University of Wisconsin - Madison

Before any analysis was performed on the dataset, there were some data that were excluded to ensure that the results represent the housing market within a specific college town. For this site, only "sale_prices," that is, the price of the house in US dollars, were used if only the sale price was between $10,000 and $5,000,000  

Due to this range of sales, any households that had a listing price below $10,000 or had a higher price than $5,000,000 were removed. Originally, the dataset contained 35,442 households; however, with this range, 71 households were removed, bringing down the total to only 35, 371 households. This was done so that charts that represent the median would accurately represent the date and that way such a high/ low values do not impact the results. The charts in the site utalize the median as the main metric to represent values, as if the mean was used, there would have been a drastic difference which could inaccurately represent overall metrics of households. For example, if all the households were included, the mean would be %509,380.42 but with the restriction, the mean decreased to $500,972,19 which is a $8,408.24 difference. This difference may not seem large; however, it can drastically impact someone's choices regarding where they want to purchase a house.

Additionally, users can find details about the variables included in the site. Such a file can be located in the "Docs" folder and then "data_description_sheet.md"; here users can find the definitions of variables included in the dataset and can also find code to filter data utilizing SQL or Python. 

## Tools we used

 GitHub Copilot on the GitHub Education plan - "GitHub Copilot, Copilot Auto".

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.


