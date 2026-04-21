# trader-behavior-sentiment-analysis
Data analysis of trader behavior vs market sentiment using #Python #Pandas and #Matplotlib
Trader Performance vs Market Sentiment – Data Science Intern Assignment (Primetrade.ai)

This repository contains my solution to the Data Science / Analytics Intern – Round‑0 assignment for Primetrade.ai.
​
The goal is to analyze how Bitcoin market sentiment (Fear/Greed) is related to trader behavior and performance on Hyperliquid, and derive actionable strategy ideas.

1. Objectives of this project
Establish whether a trader's performance results (Profit and Loss (PnL), Win Ratio, and Drawdown Proxy) vary between "Fear" and "Greed" days.

Establish how trader behaviour (how much leverage is used, frequency of trades, long/short bias and position size) is different depending on trader sentiment.

Define trader segments (e.g. High vs low leverage; Frequent vs infrequent traders; Consistent vs inconsistent traders).

Suggest actionable "rules of thumb" which could assist in developing more informed trading strategies.

2. Data Sources
2.1 Bitcoin Market Sentiment
Source data file is the same as the "sentiment.csv" file from the assignment.

Data fields included in source: Date, categorisation of the trader's sentiment (Fear or Greed).

2.2 Previous Trader Activity - Hyperliquid
Source data file is the same as the "trades.csv" file from the assignment.

Data fields included in source (some field names may differ slightly but will be clearly indicated within the notebook comments): Trader/Account ID, Trading Pair (ex. BTC-PERP), Execution Price, Trade Size, Trade Side (Long/Short or Buy/Sell), Time of Trade, Starting Position, Event, Closed PnL, Leverage.

3. Methodology
3.1 Data Loading & Preliminary Analysis
Both data files were loaded using the pandas library.

Documented:
​

Number of rows and columns within each dataframe

Missing value counts for each column

Duplicate rows

This is essential to ensure high-quality data and reproducibility of results, which are crucial criteria for assessment in the assignment.
​

3.2 Time Conversion & Daily Matching
Converted trade_time to pandas datetime type and created a new column 'trade_date' = time.dt.date.

Confirmed that the Date column in the sentiments dataset is also converted to datetime and matched timezone/date format.

Merged both datasets at the daily level, linking the trader information aggregated on a daily basis with the daily sentiment category (fear or greed).
​

3.3 Feature Engineering - Important Features
For each trader-account per day (as well as daily features), the following metrics were generated according to the assignment guidelines:
Daily PnL by trader:

Total closedPnL per account per day.

Trader’s win rate:

Winning positions defined as trades where PnL is >0; win rate = winning trades / total trades per account per day.

Average trade size:

Average size per account per day.

Leverage distribution:

Average & median leverage per account per day; leverage distribution overall.

Total number of trades per day:

Number of trades per account per day.

Ratio of long to short trades:

Ratio between long & short trades per day per account; total ratio as well.

I additionally generated a drawdown feature proxy (e.g. minimum cumulative PnL during the roll period or minimum intraday PnL per trader) to reflect risk/volatility.

4. Analysis & Results (Part B)
4.1 Performance on Fear vs Greed Days
Comparing performance of traders on Fear and Greed days:

​

Graphical comparisons of distribution of daily PnL for each sentiment (boxplot/violin plot).

Bar chart showing average win rate for Fear vs Greed.

Summary table displaying average/median PnL, win rate and drawdown proxy for Fear and Greed.

Key findings (some possible examples; change according to findings you get):

Average daily PnL was higher on Greed days, although risk/variability was also higher.

Win rate was lower on Fear days, but certain conservative traders showed steady PnL.

4.2 Behavior Differences According to Sentiment
In order to understand the differences in trading behavior, I looked at:
​

Trade frequency - # of trades/account/day in Fear vs Greed days.

Usage of leverage - average leverage and distribution by sentiment.

Long/short bias – the long/short ratio according to sentiment day.

Size of positions - average trade size per account/day according to sentiment.

Some findings (adjust according to findings):

Traders traded more often and used higher leverage on Greed days.

Position sizes were smaller and there was a slight shift in long/short ratio on Fear days.

4.3 Trader Segmentation
I segmented traders using simple 2-3 criteria, such as:

High leverage versus low leverage traders

Criteria include leverage quantiles (such as top 25% and bottom 25%).

Frequent versus infrequent traders

Based on the frequency of trades per day.

Winners versus non-winners

Based on consistency in PnL and/or win rate across days.

I analyzed each segment's characteristics:

Daily PnL on Fear vs. Greed days.

Leverage and trade size changes according to sentiment.

Long/short preferences differences.

4.4 Visualizations & Tables
The Jupyter notebook contains 3+ visualizations, including:

​
Boxplot of daily PnL per trader split by Fear/Greed.

Bar plot of daily average leverage on Fear vs. Greed days.

Heatmap or table summary of segments' performance (e.g., high/low leverage on Fear/Greed days).

Each visualization comes with an interpretation in markdown format highlighting its significance for the trading strategy rather than the actual data points.
​

5. Recommendations (Part C)
Given the analysis above, here are two actionable sentiment-related rules of thumbs as requested:
​

Example:

Control Risk On Fear Days

Traders who use high leverage should manage their exposure and decrease leverage on Fear days because the win rate and profitability are relatively poor due to fear-based trading sentiment.

Greed Days: Be Selectively Aggressive

Be more aggressive on segments that show historically consistent profits and win rates on Greed days. These could include more trades and higher leverage on consistent traders but stay conservative on inconsistent traders.

Clearly both strategies relate to the empirical observations made and to the segments identified above.

6. (Optional) Bonus Work
If any extra task was attempted please list below:
​

6.1 Predictive Model (Optional)
Task: predict the profitability bucket / next day profitability level / PnL volatility for each individual trader.

Predictor Features: sentiment label, historical PnL, historical leverage usage, trade frequency, long-short percentage.
​

Model: simple baseline classification model (logistic regression, decision tree, random forest), basic model evaluation metrics

6.2 Trader Behavior Clustering (Optional)
Normalizing behavior features: average leverage, average trade size, trade frequency, long-short ratio, PnL volatility for each trader.


7. Repository Structure
Final structure
trader-behavior-sentiment-analysis
├── data/
├── notebooks/
├── README.md

9. How to Run

8.1 Prerequisites

You need Python 3.8 or higher.

It is recommended that you use an environment.

You can use venv or conda.

8.2 Installation

Open bash and do the following:

* Clone your repository using git clone <your-repo-url>.git

* Change directory to your repository folder using `cd <your-repo-folder>`

### For Windows

Create an environment using



python -m venv venv



Activate it using



venv\Scripts\activate



### For macOS or Linux

Create a virtual environment using



python -m venv venv



Activate it using



source venv/bin/activate


Install the required packages using


pip install -r requirements.txt


A typical `requirements.txt` file looks like this:

* text

* pandas

* numpy

* matplotlib

* seaborn

* jupyter

* scikit-learn    # if you used it for bonus modeling

* streamlit       # if you built a dashboard

8.3 Running the Notebook

bash and type



jupyter notebook


Open `notebooks/primetrade_analysis.ipynb`.

Run all cells from top to bottom.

The notebook will generate charts and tables.

It can also export them to the output folder if you configure it.

9. Notes on Code Style

The notebook has comments.

They explain each transformation and metric calculation.

This makes it easy to follow the reasoning.

Variable names are clear.

For example we use `daily_pnl_by_account` and `leverage_segment`.

This aligns with the focus, on clarity, reasoning and reproducibility.
