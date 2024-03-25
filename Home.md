# Yahoo Finance prediction
<img width="792" alt="image" src="https://github.com/akshayavaradu/yahoo-finance-prediction/assets/132922913/1ce1ba41-07b2-4574-ba7a-d20648eb2a3e">

## Aim:
1. To predict the stock price of Google for the next 12 months using 3 Univariate time series models (ARIMA, Exponential smoothing and Prophet)  and multivariate time series model(for multivariate, used TSLA ticker as the counter variable) and evaluate which model performs better
2. Use an API to show the final results and make a streamlit app out of it
## Output :
1. Prophet is having better metrics than ARIMA and Exponential smoothing due to its property of considering holiday seasons and other niche metrics
2. API Link (It will run only in local host- postman) - for running it, you need to copy the code in VS and run it (Ex: http://localhost:8000/exponential_smoothing) 
3. Streamlit APP: Connected to the github code
## Required Files :
1. Source file [Colab notebook](https://colab.research.google.com/drive/1Is6s1-qpP354ys9yR6biTN_NzAsCNlgI#scrollTo=oy3z8MHuz7zl)
2. API Outputs 
[Yahoo_prediction.postman_collection.json](https://github.com/akshayavaradu/yahoo-finance-prediction/files/14731327/Yahoo_prediction.postman_collection.json)
3. Streamlit APP [URL](https://yahoo-stock-prediction.streamlit.app/)
4. Github final py file [Link](https://github.com/akshayavaradu/yahoo-finance-prediction/blob/main/yahoo.py)
## Useful resources 
1. https://www.youtube.com/watch?v=Lh9LY5YoH0I&list=PLqYFiz7NM_SMC4ZgXplbreXlRY4Jf4zBP
2. https://www.youtube.com/watch?v=-r7wB9DJtiU&list=PL3N9eeOlCrP5cK0QRQxeJd6GrQvhAtpBK
3. https://www.youtube.com/watch?v=DtCPLDuzk8M
4. https://www.youtube.com/watch?v=r0s4slGHwzE&list=PLeo1K3hjS3uvMADnFjV1yg6E5nVU4kOob
5. https://www.analyticsvidhya.com/blog/2017/04/40-questions-on-time-series-solution-skillpower-time-series-datafest-2017/