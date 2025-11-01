# Stock market prediction

_Data Science, Big Data and AI Master's Final Project_

## project presentation

This Project was based on trying to predict Apple's stock prices using Microsoft and Nvidia stock information and the sentiment score of documents that reported news of events happening around the world that could be of any relevance to alter the stock market implementing a ARIMAX (ARIMA that uses exogenous variables) and a Seq2Seq model based on Transformers.


## Data 

The data used in this project was obtained through the polygon.io API in Python, using the code *acciones.ipynb*,only accesible by subscription.

The sentiment score data was obtained from the *https://www.gdeltproject.org/*, using Google BigQuery API for Pyspark, using the code *gdelt_data.ipynb*. Be aware that there is around 5 million registers.


## Methodology

- Data extraction and data cleaning
- Feature engeneering (log returns, volatility, overnight gaps, sin/cos day and hour, moving averages, momentum)
- Model implementation and validation
- Review of model performance

## Tools

`Python`, `Pandas`, `Tensorflow`, `Keras`, `scikit-learn`, `matplotlib`, `statsmodels`

## Results

ARIMAX model (1,0,1) with no seasonal component showed a RMSE of 0.002162 and a MAE of 0.001284 on the validation set. This model presented a slight overestimation when predicting

Seq2Seq models best performance presented a RMSE of 0.85825 and a MAE of 0.5168 on the validation set. These models learn to predict an almost straight line around 0 to minimize the error



## Author

*Victor López*
[LinkedIn](https://linkedin.com/in/victor-lopez-lopez) | [Email](mailto:lopezzvictor21@gmail.com)


