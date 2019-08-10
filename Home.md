# OneMBA Marketing research on Burger King locations

# Introduction
For my MBA at the [OneMBA at the RSM](https://www.rsm.nl/mba/global-executive-onemba) I investigated Burger King as part of the Marketing curriculum. 

The 4Ps (Product, Place, Price, Promotion) make up a typical marketing mix. 
For the Place attribute I looked at Burger King location in The Netherlands:
* What is the point of sale for Burger King? 
* What are the decision criteria for Burger King to decide in a specific location?

# Way of working
![](https://github.com/leonsmiers/burgerking-Google-datascience/blob/master/wow-bk-research.jpg)
For every Burger King location in The Netherlands the following 12 features are investigated:
* Shopping nearby:  Department stores / Shops
* Travel proximity: Subway station / Train station / Metro / Airport / Gas station 
* Restaurant proximity: McDonalds / KFC / Subway / Five Guys/ Number of restaurants nearby 
* All proximity checks are within 500 meters 
* One exception gas station within 300 meters

I used a combination of Google Place APIs and Data Science (Python) to investigate this topic.
> Warning:
The Google APIs are NOT free of usage [Google Pricing, 2019](https://cloud.google.com/maps-platform/pricing/sheet/). The Google Cloud Dashboard billing information DOES NOT PROVIDE real time insight in the usage. I found out the hard way there is a lag of (at least) several hours. Officially it even takes 48 hours to settle the bill. Google reimbursed the money as a one-off service

This codebase contains 2 Jupiter notebooks, one Excel summary and 2 xlsx files output files

(1) Jupiter notebooks
* All Python based
* Burger King locations.ipynb
Uses Google Place APIs googlemaps library 
Output: set of CSV files containing location detail information for every company investigated
* Investigate BK Data.ipynb
Data Science classification code
sklearn RandomForest

(2) Output results (Excel and CSV)
* Burger King NL places.xlsx
* Output from "Burger King locations.ipynb"
Y-score-McD.xlsx
Y-score-BK.xlsx
X-scores-McD.xlsx
X-scores-BK.xlsx