Readme for Project by Team # 11 -- John Pretz & Manas Sahoo

About the project - 

This project intends to study the different forms of NLP methods available - Statistical (Logistic Regression), Neural (BiLSTM-CNN), Transformer-based (FinBERT variants) - and measure their performance on a financial text dataset of over 1.4 million records. After measuring their performance, the models would be tested on a real-life use case. As part of the real-life use case, company news is accumulated for the Magnificent 7 companies (Apple, Google, Nvidia, Amazon, Meta, Microsoft, and Tesla) and the sentiments about the company news are predicted using the 5 different models used. After that, we intend to test the hypothesis to check if sentiments about a company drive the short-term (next day) share prices or not. Through this phase, we measure which models are best able to predict next-day stock price trends best using the sentiment analysis of news articles of the prior day.

About the Team - 

    - John Pretz is a Director with the IRS with multiple years of experience in leading teams delivering secure, sustained innovative projects.

    - Manas Sahoo is a Product Manager with First Tech Federal Credit Union and has multiple years of Product Management, Process Transformation and AI implementation experience.

Instructions for the different Jupyter notebooks - 

As the project consists of 5 different Jupyter notebooks, we thought it is best to provide instructions for each file, the data files and model files needed for the same for easier access. We have already kept the Jupyter files numbered so in this document, we will list which notebook would need which files or give out an output.

    1. 1_Data_accumulation.ipynb - The files for this notebook are:

        a. Input - Fin_tweets.parquet

        b. Input - All-data.csv

        c. Input - Sent-train.csv

        d. Input - Sent-valid.csv

        e. Output -- all-data.parquet

    2. 2_Custom_FinBERT_For_Sentiments.ipynb - The files for this notebook are:

        a. Input -- all-data.parquet

        b. Output - finbert_fine_tuned.zip (Custom FinBERT model and weights)

    3. 3_FSA_comparison_across_models.ipynb - The files for this notebook are

        a. Input -- all-data.parquet

        b. Input -- finbert_fine_tuned.zip (Custom FinBERT model and weights)

        c. Output -- LR_Fold.zip (Logistic Regression model and weights)

        d. Output -- BiLSTM_CNN.zip (BiLSTM-CNN model and weights)

        e. Output -- finbert_sent_save_path.zip (FinBERT (sentiment) model)

        f. Output -- finbert_tone_saved_model.zip (FinBERT (tone) model)

    4. 4_Stock_news_accumulator.ipynb - The files for this notebook are:

        a. Input - mag7_news.parquet

        b. Input - market_news.parquet

        c. Input - mag7_news.parquet (Updated with latest data)

        d. Input - market_news.parquet (Updated with latest data)

    5. 5_Stock_price_prediction_FSA_Group_11.ipynb - The files for this notebook are:

        a. Input - mag7_news.parquet

        b. Input - market_news.parquet

The input files are all within the same folder as the notebook as per the references within each notebook.
