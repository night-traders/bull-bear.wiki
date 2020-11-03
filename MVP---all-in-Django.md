Models

Roman - front end - home page with news

Adam - deploy prediction model

Chuck - Watch list page


stock Table: (get from companyprofile2 from finnhub)
- stock_name: 
- company_name: 

User searches for a ticker name - saves it to DB
from the DB we run the prediction model 

prediction_model:
- adam's app


User log in
home page shows top news

Watchlist page shows saved Stocks (if any) - get request
 in this page:
 - user can search for a company by ticker - POST request
 - user can save ticker name and company name to DB - Stocks table 
 - display news based on saved stocks (stretch goal)

Post request to prediction API 
- {ticker name- from Stock table, current_date} - 
 * possibly send response from finnhub API candlestick data

response = 7 days of prediction and will be saved to prediction table

MVP tomorrow - show results for all stocks in stock table
matplotlib finance 

(stretch goal)
check if there is prediction for ticker and current date: 
  if not: calls stock_prediction algo 
Prediction Table:
- ticker_name: amaz
- date_predicted: current date
- for each day (1-7)
  - day1 open: 
  - day1 close: 
  - day1 high:
  - day1 low:
  - day1 volume:

create stockprediction.py inside bull_and_bear app
- its input will be a stock ticker
- output will be 2 months historical price + seven days of prediction inside a df
- it will be displayed on the front end using mpl
this file will be imported to views.py

Dockerize and Deploy (Heroku)

