# Coke-Time-Series
Preforming a time series analysis of historical Coca-Cola stock prices and predicting the future prices.
Written in R.

Grabbed the stock prices from Kaggle and decided to use the closing prices of each day.
Sorted and cleaned the data and started to fit the data and find all the outliers.
Data did not fit a traditional ACF and PACF fit even with pulling the outliers to adjust the fit.
Decided to try ARCH and GARCH and GARCH was the best fit.
Then predicted the next 20 closing prices and grabbed the next 20 prices to see how close the estimate was. 
It even covered a split in the stock, so it worked pretty well.

Interestingly, the outliers found Black Monday clearly, but 9/11 was not clearly shown due to the markets being closed and being able to take the shock.
