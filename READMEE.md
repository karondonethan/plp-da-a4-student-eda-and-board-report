# Student Performance EDA and Duka Board Report

Two engagements delivered in one repository for Week 4.

## Engagements
- **County Education Office (seed 55):** EDA of 1,200 students to find which learners are most at risk and what is associated with better results. See `student_eda.ipynb`.
- **Duka Electronics Board (seed 2026):** a one-page visual report on H1 2026 sales (1 Jan to 29 Jun) with a storyboard, five charts and a before/after chart makeover. See `board_report.ipynb` and `dashboard.md`.

## How to run
```bash
pip install -r requirements.txt
python generate_data.py          # creates student_performance.csv and duka_sales.csv
```
Then open `student_eda.ipynb` and `board_report.ipynb` and choose **Restart and Run All**. Charts are saved to `figures/` and `reports/`.

## Five key EDA insights
1. 8.2% of learners are At Risk (99 of 1,200), 56.0% are Meeting and 35.8% are Exceeding.
2. The strongest correlates of average score are study hours (r = 0.70), attendance rate (r = 0.36) and private school (r = 0.27).
3. County differences are small: Nairobi has the highest At Risk share (9.2%) and Nakuru the lowest (6.4%), but each county has only 13 to 19 At Risk learners.
4. Public-school learners are far more likely to be At Risk (10.9% vs 1.5%). Private schools average 5.5 points higher, and the gap persists in every attendance band and study-hours quartile.
5. Each extra weekly study hour is associated with about 2.1 more points of average score (R2 = 0.50). This is an association, not proof of cause.

## Board report
![Duka board report](reports/duka_board_report.png)

## Board Summary (150 words)
Duka Electronics sold KES 71.8 million of goods in the first half of 2026 across 1,000 orders. Sales were steady between the first and second quarters, but monthly revenue has slipped since April: June was 19% lower (KES 10.9 million, down from KES 13.5 million). Almost all of that fall came from laptops. Laptops are only 21% of items sold but 58% of income, so when laptop sales drop, the whole business feels it. Nairobi is our biggest branch with 36% of revenue, nearly twice Mombasa. Eldoret and Kisumu have fallen most since April, by 52% and 34%, while Nakuru grew 20%. For the second half of the year we suggest three steps: protect laptop sales, especially in Nairobi; find out why Eldoret and Kisumu slowed; and learn what Nakuru does well. These figures show what happened, not why, so test each step on a small scale before spreading it.
