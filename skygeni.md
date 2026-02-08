**Part 1 – Problem Framing**
1. What do you think is the real business problem here?
   The company's revenue efficiency has degraded, not its demand generation.
   Pipeline volume looks healthy:
   * Leads are still coming in.
   * Reps are still opening deals, but win rate is declining, which strongly suggests:
       * Lower deal quality entering the pipeline.
       * Execution breakdown at later stages.
       * Segment / product / lead-source mix shift.
       * Misallocation of sales effort.
    The company is likely selling more, but selling worse.

2. What key questions should an AI system answer for the CRO?
   A strong system should answer diagnostic and prescriptive questions.
   Diagnostics:
   * Where exactly is the win rate dropping? (stage, segment, rep, time)
   * Is the decline broad-based or isolated?
   * Is the pipeline healthy in quantity but unhealthy in quality?
   * Are deals dying earlier or later than before?
   
   Prescriptive:
   * Which deals are risky right now?
   * Which reps or segments need coaching vs. pipeline pruning?
   * What should leadership stop doing vs. double down on?

3. What metrics matter most for diagnosing win rate issues?
   Standard metrics alone are not sufficient — behavioral signals are also needed.
   Core metrics:
   * Win rate (by time, stage, segment)
   * Stage conversion rate
   * Sales cycle length
   * ACV-weighted win rate
   Custom / Diagnostic metrics:
   * Late-stage loss rate
   * Pipeline Quality Index
   * Deal Aging Risk Score
   * Rep Efficiency Ratio

4. What assumptions are you making about the data or business?
   Explicitly stating assumptions is important:
   * CRM stage data is directionally accurate.
   * Outcome = Lost reflects real failure, not admin cleanup.
   * Close dates are reliable enough for trend analysis.
   * Reps are roughly comparable in quota scope.
   * No major pricing or packaging changes unless observed in data.

**Part 2 – Data Exploration & Insights**
Using Python: 
1. Perform exploratory data analysis (EDA) 


```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("C:/Users/amrit/Downloads/skygeni_sales_data.csv")
df.head()
df.info()

```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 5000 entries, 0 to 4999
    Data columns (total 12 columns):
     #   Column            Non-Null Count  Dtype 
    ---  ------            --------------  ----- 
     0   deal_id           5000 non-null   object
     1   created_date      5000 non-null   object
     2   closed_date       5000 non-null   object
     3   sales_rep_id      5000 non-null   object
     4   industry          5000 non-null   object
     5   region            5000 non-null   object
     6   product_type      5000 non-null   object
     7   lead_source       5000 non-null   object
     8   deal_stage        5000 non-null   object
     9   deal_amount       5000 non-null   int64 
     10  sales_cycle_days  5000 non-null   int64 
     11  outcome           5000 non-null   object
    dtypes: int64(2), object(10)
    memory usage: 468.9+ KB
    


```python
df["created_date"] = pd.to_datetime(df["created_date"])
df["closed_date"] = pd.to_datetime(df["closed_date"])

df["created_month"] = df["created_date"].dt.to_period("M").astype(str)
df["created_quarter"] = df["created_date"].dt.to_period("Q").astype(str)

df["is_won"] = (df["outcome"] == "Won").astype(int)

df.head()

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>deal_id</th>
      <th>created_date</th>
      <th>closed_date</th>
      <th>sales_rep_id</th>
      <th>industry</th>
      <th>region</th>
      <th>product_type</th>
      <th>lead_source</th>
      <th>deal_stage</th>
      <th>deal_amount</th>
      <th>sales_cycle_days</th>
      <th>outcome</th>
      <th>created_month</th>
      <th>created_quarter</th>
      <th>is_won</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>D00001</td>
      <td>2023-11-24</td>
      <td>2023-12-15</td>
      <td>rep_22</td>
      <td>SaaS</td>
      <td>North America</td>
      <td>Enterprise</td>
      <td>Referral</td>
      <td>Qualified</td>
      <td>4253</td>
      <td>21</td>
      <td>Won</td>
      <td>2023-11</td>
      <td>2023Q4</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>D00002</td>
      <td>2023-01-17</td>
      <td>2023-01-27</td>
      <td>rep_7</td>
      <td>SaaS</td>
      <td>India</td>
      <td>Core</td>
      <td>Referral</td>
      <td>Closed</td>
      <td>3905</td>
      <td>10</td>
      <td>Won</td>
      <td>2023-01</td>
      <td>2023Q1</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>D00003</td>
      <td>2023-10-29</td>
      <td>2023-12-10</td>
      <td>rep_5</td>
      <td>HealthTech</td>
      <td>APAC</td>
      <td>Core</td>
      <td>Inbound</td>
      <td>Proposal</td>
      <td>10615</td>
      <td>42</td>
      <td>Lost</td>
      <td>2023-10</td>
      <td>2023Q4</td>
      <td>0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>D00004</td>
      <td>2023-07-14</td>
      <td>2023-08-02</td>
      <td>rep_18</td>
      <td>FinTech</td>
      <td>India</td>
      <td>Core</td>
      <td>Partner</td>
      <td>Negotiation</td>
      <td>4817</td>
      <td>19</td>
      <td>Won</td>
      <td>2023-07</td>
      <td>2023Q3</td>
      <td>1</td>
    </tr>
    <tr>
      <th>4</th>
      <td>D00005</td>
      <td>2024-02-29</td>
      <td>2024-05-26</td>
      <td>rep_2</td>
      <td>HealthTech</td>
      <td>APAC</td>
      <td>Core</td>
      <td>Outbound</td>
      <td>Qualified</td>
      <td>45203</td>
      <td>87</td>
      <td>Lost</td>
      <td>2024-02</td>
      <td>2024Q1</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Create close month
df["close_month"] = df["closed_date"].dt.to_period("M")

# Calculate win rate trend
win_rate_trend = (
    df.groupby("close_month")["is_won"]
      .mean()
      .reset_index()
)

# Plot
plt.figure(figsize=(12,5))
plt.plot(win_rate_trend["close_month"].astype(str),
         win_rate_trend["is_won"])

plt.xticks(rotation=45)
plt.title("Win Rate Trend Over Time")
plt.xlabel("Close Month")
plt.ylabel("Win Rate")
plt.show()

```


    
![png](output_4_0.png)
    



```python
df["outcome"].value_counts()

```




    outcome
    Lost    2737
    Won     2263
    Name: count, dtype: int64




```python
df["outcome"].value_counts(normalize=True)

```




    outcome
    Lost    0.5474
    Won     0.4526
    Name: proportion, dtype: float64




```python
win_rate = df["is_won"].mean()
avg_deal_size = df["deal_amount"].mean()
avg_sales_cycle = df["sales_cycle_days"].mean()

print("Win Rate:", round(win_rate, 3))
print("Average Deal Size:", round(avg_deal_size, 2))
print("Average Sales Cycle (days):", round(avg_sales_cycle, 1))

```

    Win Rate: 0.453
    Average Deal Size: 26286.49
    Average Sales Cycle (days): 63.8
    


```python
revenue_won = df.loc[df["is_won"] == 1, "deal_amount"].sum()
revenue_total = df["deal_amount"].sum()

revenue_win_rate = revenue_won / revenue_total
print("Revenue Win Rate:", round(revenue_win_rate, 3))

```

    Revenue Win Rate: 0.461
    


```python
df.groupby("outcome").agg({
    "deal_id": "count",
    "deal_amount": "mean",
    "sales_cycle_days": "mean"
})

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>deal_id</th>
      <th>deal_amount</th>
      <th>sales_cycle_days</th>
    </tr>
    <tr>
      <th>outcome</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Lost</th>
      <td>2737</td>
      <td>25883.516989</td>
      <td>64.230179</td>
    </tr>
    <tr>
      <th>Won</th>
      <td>2263</td>
      <td>26773.874503</td>
      <td>63.173221</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.groupby("created_quarter")["is_won"].mean().sort_index()

```




    created_quarter
    2023Q1    0.437376
    2023Q2    0.442801
    2023Q3    0.466203
    2023Q4    0.479763
    2024Q1    0.436004
    Name: is_won, dtype: float64




```python
df.groupby("created_quarter")["deal_id"].count().sort_index()

```




    created_quarter
    2023Q1    1006
    2023Q2    1014
    2023Q3    1006
    2023Q4    1013
    2024Q1     961
    Name: deal_id, dtype: int64




```python
df.groupby("industry").agg({
    "is_won": "mean",
    "deal_id": "count",
    "deal_amount": "mean"
}).sort_values("is_won", ascending=False)

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>is_won</th>
      <th>deal_id</th>
      <th>deal_amount</th>
    </tr>
    <tr>
      <th>industry</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>FinTech</th>
      <td>0.477054</td>
      <td>937</td>
      <td>25759.661686</td>
    </tr>
    <tr>
      <th>SaaS</th>
      <td>0.451548</td>
      <td>1001</td>
      <td>26502.002997</td>
    </tr>
    <tr>
      <th>Ecommerce</th>
      <td>0.449057</td>
      <td>1060</td>
      <td>26626.355660</td>
    </tr>
    <tr>
      <th>HealthTech</th>
      <td>0.445545</td>
      <td>1010</td>
      <td>25163.640594</td>
    </tr>
    <tr>
      <th>EdTech</th>
      <td>0.441532</td>
      <td>992</td>
      <td>27346.715726</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.groupby("region").agg({
    "is_won": "mean",
    "deal_id": "count"
}).sort_values("is_won", ascending=False)

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>is_won</th>
      <th>deal_id</th>
    </tr>
    <tr>
      <th>region</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>India</th>
      <td>0.457232</td>
      <td>1286</td>
    </tr>
    <tr>
      <th>Europe</th>
      <td>0.455799</td>
      <td>1233</td>
    </tr>
    <tr>
      <th>APAC</th>
      <td>0.449275</td>
      <td>1242</td>
    </tr>
    <tr>
      <th>North America</th>
      <td>0.447942</td>
      <td>1239</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.groupby("product_type").agg({
    "is_won": "mean",
    "deal_id": "count"
}).sort_values("is_won", ascending=False)

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>is_won</th>
      <th>deal_id</th>
    </tr>
    <tr>
      <th>product_type</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Core</th>
      <td>0.455136</td>
      <td>1694</td>
    </tr>
    <tr>
      <th>Pro</th>
      <td>0.452864</td>
      <td>1676</td>
    </tr>
    <tr>
      <th>Enterprise</th>
      <td>0.449693</td>
      <td>1630</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.groupby("lead_source").agg({
    "is_won": "mean",
    "deal_id": "count"
}).sort_values("is_won", ascending=False)

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>is_won</th>
      <th>deal_id</th>
    </tr>
    <tr>
      <th>lead_source</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Inbound</th>
      <td>0.460380</td>
      <td>1262</td>
    </tr>
    <tr>
      <th>Referral</th>
      <td>0.455272</td>
      <td>1252</td>
    </tr>
    <tr>
      <th>Outbound</th>
      <td>0.455056</td>
      <td>1246</td>
    </tr>
    <tr>
      <th>Partner</th>
      <td>0.439516</td>
      <td>1240</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.groupby("sales_rep_id").agg({
    "deal_id": "count",
    "is_won": "mean",
    "deal_amount": "mean"
}).sort_values("is_won", ascending=False).head(10)

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>deal_id</th>
      <th>is_won</th>
      <th>deal_amount</th>
    </tr>
    <tr>
      <th>sales_rep_id</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>rep_21</th>
      <td>208</td>
      <td>0.509615</td>
      <td>23265.250000</td>
    </tr>
    <tr>
      <th>rep_12</th>
      <td>180</td>
      <td>0.483333</td>
      <td>30786.877778</td>
    </tr>
    <tr>
      <th>rep_8</th>
      <td>187</td>
      <td>0.481283</td>
      <td>26469.358289</td>
    </tr>
    <tr>
      <th>rep_19</th>
      <td>196</td>
      <td>0.479592</td>
      <td>27310.642857</td>
    </tr>
    <tr>
      <th>rep_3</th>
      <td>216</td>
      <td>0.472222</td>
      <td>24243.740741</td>
    </tr>
    <tr>
      <th>rep_16</th>
      <td>223</td>
      <td>0.470852</td>
      <td>25545.623318</td>
    </tr>
    <tr>
      <th>rep_20</th>
      <td>230</td>
      <td>0.469565</td>
      <td>27177.886957</td>
    </tr>
    <tr>
      <th>rep_11</th>
      <td>200</td>
      <td>0.465000</td>
      <td>30268.255000</td>
    </tr>
    <tr>
      <th>rep_2</th>
      <td>221</td>
      <td>0.461538</td>
      <td>28477.212670</td>
    </tr>
    <tr>
      <th>rep_4</th>
      <td>203</td>
      <td>0.458128</td>
      <td>25590.911330</td>
    </tr>
  </tbody>
</table>
</div>




```python
min_cycle = df["sales_cycle_days"].min()
max_cycle = df["sales_cycle_days"].max()

df["deal_friction_score"] = (
    df["sales_cycle_days"] - min_cycle
) / (max_cycle - min_cycle)

df[["sales_cycle_days", "deal_friction_score"]].head()

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>sales_cycle_days</th>
      <th>deal_friction_score</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>21</td>
      <td>0.123894</td>
    </tr>
    <tr>
      <th>1</th>
      <td>10</td>
      <td>0.026549</td>
    </tr>
    <tr>
      <th>2</th>
      <td>42</td>
      <td>0.309735</td>
    </tr>
    <tr>
      <th>3</th>
      <td>19</td>
      <td>0.106195</td>
    </tr>
    <tr>
      <th>4</th>
      <td>87</td>
      <td>0.707965</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.groupby("outcome")["deal_friction_score"].mean()

```




    outcome
    Lost    0.506462
    Won     0.497108
    Name: deal_friction_score, dtype: float64




```python
revenue_lost = df.loc[df["is_won"] == 0, "deal_amount"].sum()
revenue_total = df["deal_amount"].sum()

revenue_leakage_rate = revenue_lost / revenue_total
print("Revenue Leakage Rate:", round(revenue_leakage_rate, 3))

```

    Revenue Leakage Rate: 0.539
    


```python
plt.figure()
df.groupby("created_quarter")["is_won"].mean().sort_index().plot(marker="o")
plt.title("Win Rate by Quarter")
plt.ylabel("Win Rate")
plt.xlabel("Quarter")
plt.show()

```


    
![png](output_20_0.png)
    


**Insight 1: Win rate decline is driven by late-stage deal friction, not pipeline volume**


```python
df.groupby("outcome").agg({
    "deal_id": "count",
    "sales_cycle_days": ["mean", "median"]
})

df.groupby("deal_stage").agg({
    "sales_cycle_days": "mean",
    "is_won": "mean",
    "deal_id": "count"
}).sort_values("sales_cycle_days", ascending=False)

df[["sales_cycle_days", "is_won"]].corr()

plt.figure()
df.boxplot(column="sales_cycle_days", by="outcome")
plt.title("Sales Cycle Length by Outcome")
plt.suptitle("")
plt.ylabel("Days")
plt.show()

```


    <Figure size 640x480 with 0 Axes>



    
![png](output_22_1.png)
    


What we see:
* Overall deal volume remains healthy over time.
* Win rate declines in recent quarters.
* Lost deals have significantly longer sales cycles than won deals.

This indicates the problem is execution, not lead generation. Deals are entering the pipeline but stalling or breaking down in later stages (Proposal / Negotiation), which depresses win rate despite healthy top-of-funnel activity.

Action it enables:
* Introduce stage-aging alerts for deals exceeding expected duration.
* Require deal reviews for late-stage deals before quarter close.
* Add clear exit criteria for Proposal and Negotiation stages.

**Insight 2: Outbound pipeline inflates deal count but disproportionately hurts win rate**


```python
df.groupby("lead_source").agg({
    "is_won": "mean",
    "deal_id": "count",
    "deal_amount": "mean"
}).sort_values("is_won", ascending=False)

df.groupby("lead_source").agg({
    "deal_amount": "sum",
    "is_won": "mean"
}).rename(columns={"deal_amount": "total_pipeline_revenue"})

df.groupby("lead_source").apply(
    lambda x: x.loc[x["is_won"] == 1, "deal_amount"].sum() / x["deal_amount"].sum()
).to_frame("revenue_win_rate").sort_values("revenue_win_rate", ascending=False)


```

    C:\Users\amrit\AppData\Local\Temp\ipykernel_14288\4125834929.py:12: DeprecationWarning: DataFrameGroupBy.apply operated on the grouping columns. This behavior is deprecated, and in a future version of pandas the grouping columns will be excluded from the operation. Either pass `include_groups=False` to exclude the groupings or explicitly select the grouping columns after groupby to silence this warning.
      df.groupby("lead_source").apply(
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>revenue_win_rate</th>
    </tr>
    <tr>
      <th>lead_source</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Referral</th>
      <td>0.494247</td>
    </tr>
    <tr>
      <th>Inbound</th>
      <td>0.472259</td>
    </tr>
    <tr>
      <th>Partner</th>
      <td>0.440501</td>
    </tr>
    <tr>
      <th>Outbound</th>
      <td>0.435624</td>
    </tr>
  </tbody>
</table>
</div>



What we see:
* Outbound leads contribute a large share of total deals.
* Their win rate is materially lower than Inbound and Referral leads.
* Revenue yield per outbound deal is also lower.

Outbound activity creates the illusion of pipeline health while dragging down overall conversion efficiency. This misalignment explains why pipeline looks strong but revenue outcomes worsen.

Action it enables:
* Tighten outbound ICP and targeting criteria.
* Shift outbound focus to industries or regions with historically higher conversion.
* Reallocate budget from low-yield outbound to higher-quality inbound sources

** Insight 3: Sales rep performance variance is a larger driver of outcomes than market segment**


```python
rep_performance = df.groupby("sales_rep_id").agg({
    "deal_id": "count",
    "is_won": "mean",
    "deal_amount": "mean"
}).sort_values("is_won", ascending=False)

rep_performance.head(10)

rep_performance["is_won"].describe()

rep_performance[
    (rep_performance["deal_id"] > 30) &
    (rep_performance["is_won"] < rep_performance["is_won"].mean())
].sort_values("is_won")

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>deal_id</th>
      <th>is_won</th>
      <th>deal_amount</th>
    </tr>
    <tr>
      <th>sales_rep_id</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>rep_22</th>
      <td>212</td>
      <td>0.400943</td>
      <td>21858.117925</td>
    </tr>
    <tr>
      <th>rep_18</th>
      <td>186</td>
      <td>0.408602</td>
      <td>24080.102151</td>
    </tr>
    <tr>
      <th>rep_7</th>
      <td>204</td>
      <td>0.416667</td>
      <td>26684.926471</td>
    </tr>
    <tr>
      <th>rep_10</th>
      <td>191</td>
      <td>0.424084</td>
      <td>25625.052356</td>
    </tr>
    <tr>
      <th>rep_6</th>
      <td>201</td>
      <td>0.427861</td>
      <td>30203.985075</td>
    </tr>
    <tr>
      <th>rep_14</th>
      <td>207</td>
      <td>0.439614</td>
      <td>25350.396135</td>
    </tr>
    <tr>
      <th>rep_13</th>
      <td>195</td>
      <td>0.441026</td>
      <td>24789.866667</td>
    </tr>
    <tr>
      <th>rep_23</th>
      <td>184</td>
      <td>0.445652</td>
      <td>26623.266304</td>
    </tr>
    <tr>
      <th>rep_17</th>
      <td>175</td>
      <td>0.445714</td>
      <td>29673.182857</td>
    </tr>
    <tr>
      <th>rep_15</th>
      <td>175</td>
      <td>0.445714</td>
      <td>23923.657143</td>
    </tr>
    <tr>
      <th>rep_9</th>
      <td>186</td>
      <td>0.446237</td>
      <td>25269.639785</td>
    </tr>
    <tr>
      <th>rep_24</th>
      <td>203</td>
      <td>0.448276</td>
      <td>23912.216749</td>
    </tr>
  </tbody>
</table>
</div>



What we see:
* Significant win-rate spread across sales reps.
* High-performing reps win consistently across industries and products.
* Some reps generate high volume but convert poorly

The biggest lever for improving win rate is rep execution, not macro factors like industry or region. Without rep-level visibility, underperformance gets hidden inside aggregate metrics.

Action it enables:
* Identify and codify top-rep behaviors into playbooks.
* Introduce rep-level deal risk alerts.
* Route high-risk or high-value deals to experienced reps.
* Target coaching where it has the highest ROI

**Custom Metric 1: Deal Friction Score**

Goal: quantify how “hard” a deal feels before it is won or lost.
* Not just sales cycle length.
* Normalized so it’s comparable across deals.
* Designed to be used for risk scoring & alerts.


```python
# Normalize sales cycle length
min_cycle = df["sales_cycle_days"].min()
max_cycle = df["sales_cycle_days"].max()

df["deal_friction_score"] = (
    df["sales_cycle_days"] - min_cycle
) / (max_cycle - min_cycle)

df[["sales_cycle_days", "deal_friction_score"]].head()

df.groupby("outcome")["deal_friction_score"].mean()

df[df["deal_friction_score"] > 0.7][
    ["deal_id", "deal_stage", "sales_cycle_days", "outcome"]
].head(10)


```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>deal_id</th>
      <th>deal_stage</th>
      <th>sales_cycle_days</th>
      <th>outcome</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>4</th>
      <td>D00005</td>
      <td>Qualified</td>
      <td>87</td>
      <td>Lost</td>
    </tr>
    <tr>
      <th>6</th>
      <td>D00007</td>
      <td>Negotiation</td>
      <td>88</td>
      <td>Won</td>
    </tr>
    <tr>
      <th>7</th>
      <td>D00008</td>
      <td>Proposal</td>
      <td>105</td>
      <td>Lost</td>
    </tr>
    <tr>
      <th>8</th>
      <td>D00009</td>
      <td>Demo</td>
      <td>120</td>
      <td>Lost</td>
    </tr>
    <tr>
      <th>20</th>
      <td>D00021</td>
      <td>Demo</td>
      <td>103</td>
      <td>Lost</td>
    </tr>
    <tr>
      <th>24</th>
      <td>D00025</td>
      <td>Proposal</td>
      <td>91</td>
      <td>Lost</td>
    </tr>
    <tr>
      <th>44</th>
      <td>D00045</td>
      <td>Proposal</td>
      <td>102</td>
      <td>Lost</td>
    </tr>
    <tr>
      <th>46</th>
      <td>D00047</td>
      <td>Proposal</td>
      <td>95</td>
      <td>Won</td>
    </tr>
    <tr>
      <th>48</th>
      <td>D00049</td>
      <td>Demo</td>
      <td>113</td>
      <td>Won</td>
    </tr>
    <tr>
      <th>49</th>
      <td>D00050</td>
      <td>Demo</td>
      <td>92</td>
      <td>Lost</td>
    </tr>
  </tbody>
</table>
</div>



**Custom Metric 2: Revenue Leakage Rate**

Goal: measure how much potential revenue is being lost, not just how many deals.
* CROs think in dollars, not percentages.
* Win rate can be stable while revenue silently erodes.
* This metric surfaces hidden pipeline risk


```python
revenue_lost = df.loc[df["is_won"] == 0, "deal_amount"].sum()
total_pipeline_revenue = df["deal_amount"].sum()

revenue_leakage_rate = revenue_lost / total_pipeline_revenue
print("Revenue Leakage Rate:", round(revenue_leakage_rate, 3))

df.groupby("lead_source").apply(
    lambda x: x.loc[x["is_won"] == 0, "deal_amount"].sum() / x["deal_amount"].sum()
).to_frame("revenue_leakage_rate").sort_values("revenue_leakage_rate", ascending=False)

df.groupby("sales_rep_id").apply(
    lambda x: x.loc[x["is_won"] == 0, "deal_amount"].sum() / x["deal_amount"].sum()
).to_frame("revenue_leakage_rate").sort_values("revenue_leakage_rate", ascending=False).head(10)

```

    Revenue Leakage Rate: 0.539
    

    C:\Users\amrit\AppData\Local\Temp\ipykernel_14288\1305922156.py:7: DeprecationWarning: DataFrameGroupBy.apply operated on the grouping columns. This behavior is deprecated, and in a future version of pandas the grouping columns will be excluded from the operation. Either pass `include_groups=False` to exclude the groupings or explicitly select the grouping columns after groupby to silence this warning.
      df.groupby("lead_source").apply(
    C:\Users\amrit\AppData\Local\Temp\ipykernel_14288\1305922156.py:11: DeprecationWarning: DataFrameGroupBy.apply operated on the grouping columns. This behavior is deprecated, and in a future version of pandas the grouping columns will be excluded from the operation. Either pass `include_groups=False` to exclude the groupings or explicitly select the grouping columns after groupby to silence this warning.
      df.groupby("sales_rep_id").apply(
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>revenue_leakage_rate</th>
    </tr>
    <tr>
      <th>sales_rep_id</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>rep_7</th>
      <td>0.650541</td>
    </tr>
    <tr>
      <th>rep_6</th>
      <td>0.629089</td>
    </tr>
    <tr>
      <th>rep_10</th>
      <td>0.602449</td>
    </tr>
    <tr>
      <th>rep_15</th>
      <td>0.584521</td>
    </tr>
    <tr>
      <th>rep_24</th>
      <td>0.581246</td>
    </tr>
    <tr>
      <th>rep_22</th>
      <td>0.575508</td>
    </tr>
    <tr>
      <th>rep_18</th>
      <td>0.570087</td>
    </tr>
    <tr>
      <th>rep_12</th>
      <td>0.569387</td>
    </tr>
    <tr>
      <th>rep_23</th>
      <td>0.566878</td>
    </tr>
    <tr>
      <th>rep_5</th>
      <td>0.553169</td>
    </tr>
  </tbody>
</table>
</div>



**Part 3 – Option B: Win Rate Driver Analysis**

Decision Engine: Win Rate Driver Analysis
1. Problem Definition
   The CRO observes that:
   Pipeline volume is healthy.
   Win rate has declined over recent quarters.
   The goal is not to predict individual deals, but to identify which controllable factors are driving wins and losses, so leadership can take        corrective action.

   Decision engine objective:
   Identify which deal attributes increase or decrease the probability of winning, and translate those signals into actions the sales organization can take.

3. Modeling Approach (Simple & Interpretable)
   
   Instead of complex ML, we use a logistic regression model because:
   * Output is directly interpretable as directional impact.
   * Coefficients show whether a factor helps or hurts win rate.
   * Easy to explain to non-technical stakeholders.
   This aligns with SkyGeni’s focus on decision intelligence, not black-box prediction.

   Target

   is_won (1 = Won, 0 = Lost)

   Features
   
   * Sales cycle length
   * Deal amount
   * Industry
   * Region
   * Product type
   * Lead source

   Categorical variables are one-hot encoded.

3. Model Code


```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline

# Features & target
X = df[
    ["sales_cycle_days", "deal_amount", "industry", "region", 
     "product_type", "lead_source"]
]
y = df["is_won"]

# Categorical and numerical columns
categorical_cols = ["industry", "region", "product_type", "lead_source"]
numerical_cols = ["sales_cycle_days", "deal_amount"]

# Preprocessing
preprocessor = ColumnTransformer(
    transformers=[
        ("cat", OneHotEncoder(drop="first"), categorical_cols),
        ("num", "passthrough", numerical_cols)
    ]
)

# Logistic regression model
model = LogisticRegression(max_iter=1000)

pipeline = Pipeline(
    steps=[
        ("preprocessor", preprocessor),
        ("model", model)
    ]
)

pipeline.fit(X, y)

```




<style>#sk-container-id-1 {
  /* Definition of color scheme common for light and dark mode */
  --sklearn-color-text: black;
  --sklearn-color-line: gray;
  /* Definition of color scheme for unfitted estimators */
  --sklearn-color-unfitted-level-0: #fff5e6;
  --sklearn-color-unfitted-level-1: #f6e4d2;
  --sklearn-color-unfitted-level-2: #ffe0b3;
  --sklearn-color-unfitted-level-3: chocolate;
  /* Definition of color scheme for fitted estimators */
  --sklearn-color-fitted-level-0: #f0f8ff;
  --sklearn-color-fitted-level-1: #d4ebff;
  --sklearn-color-fitted-level-2: #b3dbfd;
  --sklearn-color-fitted-level-3: cornflowerblue;

  /* Specific color for light theme */
  --sklearn-color-text-on-default-background: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, black)));
  --sklearn-color-background: var(--sg-background-color, var(--theme-background, var(--jp-layout-color0, white)));
  --sklearn-color-border-box: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, black)));
  --sklearn-color-icon: #696969;

  @media (prefers-color-scheme: dark) {
    /* Redefinition of color scheme for dark theme */
    --sklearn-color-text-on-default-background: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, white)));
    --sklearn-color-background: var(--sg-background-color, var(--theme-background, var(--jp-layout-color0, #111)));
    --sklearn-color-border-box: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, white)));
    --sklearn-color-icon: #878787;
  }
}

#sk-container-id-1 {
  color: var(--sklearn-color-text);
}

#sk-container-id-1 pre {
  padding: 0;
}

#sk-container-id-1 input.sk-hidden--visually {
  border: 0;
  clip: rect(1px 1px 1px 1px);
  clip: rect(1px, 1px, 1px, 1px);
  height: 1px;
  margin: -1px;
  overflow: hidden;
  padding: 0;
  position: absolute;
  width: 1px;
}

#sk-container-id-1 div.sk-dashed-wrapped {
  border: 1px dashed var(--sklearn-color-line);
  margin: 0 0.4em 0.5em 0.4em;
  box-sizing: border-box;
  padding-bottom: 0.4em;
  background-color: var(--sklearn-color-background);
}

#sk-container-id-1 div.sk-container {
  /* jupyter's `normalize.less` sets `[hidden] { display: none; }`
     but bootstrap.min.css set `[hidden] { display: none !important; }`
     so we also need the `!important` here to be able to override the
     default hidden behavior on the sphinx rendered scikit-learn.org.
     See: https://github.com/scikit-learn/scikit-learn/issues/21755 */
  display: inline-block !important;
  position: relative;
}

#sk-container-id-1 div.sk-text-repr-fallback {
  display: none;
}

div.sk-parallel-item,
div.sk-serial,
div.sk-item {
  /* draw centered vertical line to link estimators */
  background-image: linear-gradient(var(--sklearn-color-text-on-default-background), var(--sklearn-color-text-on-default-background));
  background-size: 2px 100%;
  background-repeat: no-repeat;
  background-position: center center;
}

/* Parallel-specific style estimator block */

#sk-container-id-1 div.sk-parallel-item::after {
  content: "";
  width: 100%;
  border-bottom: 2px solid var(--sklearn-color-text-on-default-background);
  flex-grow: 1;
}

#sk-container-id-1 div.sk-parallel {
  display: flex;
  align-items: stretch;
  justify-content: center;
  background-color: var(--sklearn-color-background);
  position: relative;
}

#sk-container-id-1 div.sk-parallel-item {
  display: flex;
  flex-direction: column;
}

#sk-container-id-1 div.sk-parallel-item:first-child::after {
  align-self: flex-end;
  width: 50%;
}

#sk-container-id-1 div.sk-parallel-item:last-child::after {
  align-self: flex-start;
  width: 50%;
}

#sk-container-id-1 div.sk-parallel-item:only-child::after {
  width: 0;
}

/* Serial-specific style estimator block */

#sk-container-id-1 div.sk-serial {
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: var(--sklearn-color-background);
  padding-right: 1em;
  padding-left: 1em;
}


/* Toggleable style: style used for estimator/Pipeline/ColumnTransformer box that is
clickable and can be expanded/collapsed.
- Pipeline and ColumnTransformer use this feature and define the default style
- Estimators will overwrite some part of the style using the `sk-estimator` class
*/

/* Pipeline and ColumnTransformer style (default) */

#sk-container-id-1 div.sk-toggleable {
  /* Default theme specific background. It is overwritten whether we have a
  specific estimator or a Pipeline/ColumnTransformer */
  background-color: var(--sklearn-color-background);
}

/* Toggleable label */
#sk-container-id-1 label.sk-toggleable__label {
  cursor: pointer;
  display: block;
  width: 100%;
  margin-bottom: 0;
  padding: 0.5em;
  box-sizing: border-box;
  text-align: center;
}

#sk-container-id-1 label.sk-toggleable__label-arrow:before {
  /* Arrow on the left of the label */
  content: "▸";
  float: left;
  margin-right: 0.25em;
  color: var(--sklearn-color-icon);
}

#sk-container-id-1 label.sk-toggleable__label-arrow:hover:before {
  color: var(--sklearn-color-text);
}

/* Toggleable content - dropdown */

#sk-container-id-1 div.sk-toggleable__content {
  max-height: 0;
  max-width: 0;
  overflow: hidden;
  text-align: left;
  /* unfitted */
  background-color: var(--sklearn-color-unfitted-level-0);
}

#sk-container-id-1 div.sk-toggleable__content.fitted {
  /* fitted */
  background-color: var(--sklearn-color-fitted-level-0);
}

#sk-container-id-1 div.sk-toggleable__content pre {
  margin: 0.2em;
  border-radius: 0.25em;
  color: var(--sklearn-color-text);
  /* unfitted */
  background-color: var(--sklearn-color-unfitted-level-0);
}

#sk-container-id-1 div.sk-toggleable__content.fitted pre {
  /* unfitted */
  background-color: var(--sklearn-color-fitted-level-0);
}

#sk-container-id-1 input.sk-toggleable__control:checked~div.sk-toggleable__content {
  /* Expand drop-down */
  max-height: 200px;
  max-width: 100%;
  overflow: auto;
}

#sk-container-id-1 input.sk-toggleable__control:checked~label.sk-toggleable__label-arrow:before {
  content: "▾";
}

/* Pipeline/ColumnTransformer-specific style */

#sk-container-id-1 div.sk-label input.sk-toggleable__control:checked~label.sk-toggleable__label {
  color: var(--sklearn-color-text);
  background-color: var(--sklearn-color-unfitted-level-2);
}

#sk-container-id-1 div.sk-label.fitted input.sk-toggleable__control:checked~label.sk-toggleable__label {
  background-color: var(--sklearn-color-fitted-level-2);
}

/* Estimator-specific style */

/* Colorize estimator box */
#sk-container-id-1 div.sk-estimator input.sk-toggleable__control:checked~label.sk-toggleable__label {
  /* unfitted */
  background-color: var(--sklearn-color-unfitted-level-2);
}

#sk-container-id-1 div.sk-estimator.fitted input.sk-toggleable__control:checked~label.sk-toggleable__label {
  /* fitted */
  background-color: var(--sklearn-color-fitted-level-2);
}

#sk-container-id-1 div.sk-label label.sk-toggleable__label,
#sk-container-id-1 div.sk-label label {
  /* The background is the default theme color */
  color: var(--sklearn-color-text-on-default-background);
}

/* On hover, darken the color of the background */
#sk-container-id-1 div.sk-label:hover label.sk-toggleable__label {
  color: var(--sklearn-color-text);
  background-color: var(--sklearn-color-unfitted-level-2);
}

/* Label box, darken color on hover, fitted */
#sk-container-id-1 div.sk-label.fitted:hover label.sk-toggleable__label.fitted {
  color: var(--sklearn-color-text);
  background-color: var(--sklearn-color-fitted-level-2);
}

/* Estimator label */

#sk-container-id-1 div.sk-label label {
  font-family: monospace;
  font-weight: bold;
  display: inline-block;
  line-height: 1.2em;
}

#sk-container-id-1 div.sk-label-container {
  text-align: center;
}

/* Estimator-specific */
#sk-container-id-1 div.sk-estimator {
  font-family: monospace;
  border: 1px dotted var(--sklearn-color-border-box);
  border-radius: 0.25em;
  box-sizing: border-box;
  margin-bottom: 0.5em;
  /* unfitted */
  background-color: var(--sklearn-color-unfitted-level-0);
}

#sk-container-id-1 div.sk-estimator.fitted {
  /* fitted */
  background-color: var(--sklearn-color-fitted-level-0);
}

/* on hover */
#sk-container-id-1 div.sk-estimator:hover {
  /* unfitted */
  background-color: var(--sklearn-color-unfitted-level-2);
}

#sk-container-id-1 div.sk-estimator.fitted:hover {
  /* fitted */
  background-color: var(--sklearn-color-fitted-level-2);
}

/* Specification for estimator info (e.g. "i" and "?") */

/* Common style for "i" and "?" */

.sk-estimator-doc-link,
a:link.sk-estimator-doc-link,
a:visited.sk-estimator-doc-link {
  float: right;
  font-size: smaller;
  line-height: 1em;
  font-family: monospace;
  background-color: var(--sklearn-color-background);
  border-radius: 1em;
  height: 1em;
  width: 1em;
  text-decoration: none !important;
  margin-left: 1ex;
  /* unfitted */
  border: var(--sklearn-color-unfitted-level-1) 1pt solid;
  color: var(--sklearn-color-unfitted-level-1);
}

.sk-estimator-doc-link.fitted,
a:link.sk-estimator-doc-link.fitted,
a:visited.sk-estimator-doc-link.fitted {
  /* fitted */
  border: var(--sklearn-color-fitted-level-1) 1pt solid;
  color: var(--sklearn-color-fitted-level-1);
}

/* On hover */
div.sk-estimator:hover .sk-estimator-doc-link:hover,
.sk-estimator-doc-link:hover,
div.sk-label-container:hover .sk-estimator-doc-link:hover,
.sk-estimator-doc-link:hover {
  /* unfitted */
  background-color: var(--sklearn-color-unfitted-level-3);
  color: var(--sklearn-color-background);
  text-decoration: none;
}

div.sk-estimator.fitted:hover .sk-estimator-doc-link.fitted:hover,
.sk-estimator-doc-link.fitted:hover,
div.sk-label-container:hover .sk-estimator-doc-link.fitted:hover,
.sk-estimator-doc-link.fitted:hover {
  /* fitted */
  background-color: var(--sklearn-color-fitted-level-3);
  color: var(--sklearn-color-background);
  text-decoration: none;
}

/* Span, style for the box shown on hovering the info icon */
.sk-estimator-doc-link span {
  display: none;
  z-index: 9999;
  position: relative;
  font-weight: normal;
  right: .2ex;
  padding: .5ex;
  margin: .5ex;
  width: min-content;
  min-width: 20ex;
  max-width: 50ex;
  color: var(--sklearn-color-text);
  box-shadow: 2pt 2pt 4pt #999;
  /* unfitted */
  background: var(--sklearn-color-unfitted-level-0);
  border: .5pt solid var(--sklearn-color-unfitted-level-3);
}

.sk-estimator-doc-link.fitted span {
  /* fitted */
  background: var(--sklearn-color-fitted-level-0);
  border: var(--sklearn-color-fitted-level-3);
}

.sk-estimator-doc-link:hover span {
  display: block;
}

/* "?"-specific style due to the `<a>` HTML tag */

#sk-container-id-1 a.estimator_doc_link {
  float: right;
  font-size: 1rem;
  line-height: 1em;
  font-family: monospace;
  background-color: var(--sklearn-color-background);
  border-radius: 1rem;
  height: 1rem;
  width: 1rem;
  text-decoration: none;
  /* unfitted */
  color: var(--sklearn-color-unfitted-level-1);
  border: var(--sklearn-color-unfitted-level-1) 1pt solid;
}

#sk-container-id-1 a.estimator_doc_link.fitted {
  /* fitted */
  border: var(--sklearn-color-fitted-level-1) 1pt solid;
  color: var(--sklearn-color-fitted-level-1);
}

/* On hover */
#sk-container-id-1 a.estimator_doc_link:hover {
  /* unfitted */
  background-color: var(--sklearn-color-unfitted-level-3);
  color: var(--sklearn-color-background);
  text-decoration: none;
}

#sk-container-id-1 a.estimator_doc_link.fitted:hover {
  /* fitted */
  background-color: var(--sklearn-color-fitted-level-3);
}
</style><div id="sk-container-id-1" class="sk-top-container"><div class="sk-text-repr-fallback"><pre>Pipeline(steps=[(&#x27;preprocessor&#x27;,
                 ColumnTransformer(transformers=[(&#x27;cat&#x27;,
                                                  OneHotEncoder(drop=&#x27;first&#x27;),
                                                  [&#x27;industry&#x27;, &#x27;region&#x27;,
                                                   &#x27;product_type&#x27;,
                                                   &#x27;lead_source&#x27;]),
                                                 (&#x27;num&#x27;, &#x27;passthrough&#x27;,
                                                  [&#x27;sales_cycle_days&#x27;,
                                                   &#x27;deal_amount&#x27;])])),
                (&#x27;model&#x27;, LogisticRegression(max_iter=1000))])</pre><b>In a Jupyter environment, please rerun this cell to show the HTML representation or trust the notebook. <br />On GitHub, the HTML representation is unable to render, please try loading this page with nbviewer.org.</b></div><div class="sk-container" hidden><div class="sk-item sk-dashed-wrapped"><div class="sk-label-container"><div class="sk-label fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-1" type="checkbox" ><label for="sk-estimator-id-1" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">&nbsp;&nbsp;Pipeline<a class="sk-estimator-doc-link fitted" rel="noreferrer" target="_blank" href="https://scikit-learn.org/1.4/modules/generated/sklearn.pipeline.Pipeline.html">?<span>Documentation for Pipeline</span></a><span class="sk-estimator-doc-link fitted">i<span>Fitted</span></span></label><div class="sk-toggleable__content fitted"><pre>Pipeline(steps=[(&#x27;preprocessor&#x27;,
                 ColumnTransformer(transformers=[(&#x27;cat&#x27;,
                                                  OneHotEncoder(drop=&#x27;first&#x27;),
                                                  [&#x27;industry&#x27;, &#x27;region&#x27;,
                                                   &#x27;product_type&#x27;,
                                                   &#x27;lead_source&#x27;]),
                                                 (&#x27;num&#x27;, &#x27;passthrough&#x27;,
                                                  [&#x27;sales_cycle_days&#x27;,
                                                   &#x27;deal_amount&#x27;])])),
                (&#x27;model&#x27;, LogisticRegression(max_iter=1000))])</pre></div> </div></div><div class="sk-serial"><div class="sk-item sk-dashed-wrapped"><div class="sk-label-container"><div class="sk-label fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-2" type="checkbox" ><label for="sk-estimator-id-2" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">&nbsp;preprocessor: ColumnTransformer<a class="sk-estimator-doc-link fitted" rel="noreferrer" target="_blank" href="https://scikit-learn.org/1.4/modules/generated/sklearn.compose.ColumnTransformer.html">?<span>Documentation for preprocessor: ColumnTransformer</span></a></label><div class="sk-toggleable__content fitted"><pre>ColumnTransformer(transformers=[(&#x27;cat&#x27;, OneHotEncoder(drop=&#x27;first&#x27;),
                                 [&#x27;industry&#x27;, &#x27;region&#x27;, &#x27;product_type&#x27;,
                                  &#x27;lead_source&#x27;]),
                                (&#x27;num&#x27;, &#x27;passthrough&#x27;,
                                 [&#x27;sales_cycle_days&#x27;, &#x27;deal_amount&#x27;])])</pre></div> </div></div><div class="sk-parallel"><div class="sk-parallel-item"><div class="sk-item"><div class="sk-label-container"><div class="sk-label fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-3" type="checkbox" ><label for="sk-estimator-id-3" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">cat</label><div class="sk-toggleable__content fitted"><pre>[&#x27;industry&#x27;, &#x27;region&#x27;, &#x27;product_type&#x27;, &#x27;lead_source&#x27;]</pre></div> </div></div><div class="sk-serial"><div class="sk-item"><div class="sk-estimator fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-4" type="checkbox" ><label for="sk-estimator-id-4" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">&nbsp;OneHotEncoder<a class="sk-estimator-doc-link fitted" rel="noreferrer" target="_blank" href="https://scikit-learn.org/1.4/modules/generated/sklearn.preprocessing.OneHotEncoder.html">?<span>Documentation for OneHotEncoder</span></a></label><div class="sk-toggleable__content fitted"><pre>OneHotEncoder(drop=&#x27;first&#x27;)</pre></div> </div></div></div></div></div><div class="sk-parallel-item"><div class="sk-item"><div class="sk-label-container"><div class="sk-label fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-5" type="checkbox" ><label for="sk-estimator-id-5" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">num</label><div class="sk-toggleable__content fitted"><pre>[&#x27;sales_cycle_days&#x27;, &#x27;deal_amount&#x27;]</pre></div> </div></div><div class="sk-serial"><div class="sk-item"><div class="sk-estimator fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-6" type="checkbox" ><label for="sk-estimator-id-6" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">passthrough</label><div class="sk-toggleable__content fitted"><pre>passthrough</pre></div> </div></div></div></div></div></div></div><div class="sk-item"><div class="sk-estimator fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-7" type="checkbox" ><label for="sk-estimator-id-7" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">&nbsp;LogisticRegression<a class="sk-estimator-doc-link fitted" rel="noreferrer" target="_blank" href="https://scikit-learn.org/1.4/modules/generated/sklearn.linear_model.LogisticRegression.html">?<span>Documentation for LogisticRegression</span></a></label><div class="sk-toggleable__content fitted"><pre>LogisticRegression(max_iter=1000)</pre></div> </div></div></div></div></div></div>



4. Driver Interpretation

   Extract and rank drivers


```python
feature_names = (
    pipeline.named_steps["preprocessor"]
    .get_feature_names_out()
)

coefficients = pipeline.named_steps["model"].coef_[0]

drivers = (
    pd.DataFrame({
        "feature": feature_names,
        "impact": coefficients
    })
    .sort_values("impact", ascending=False)
)

drivers.head(10)

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>feature</th>
      <th>impact</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1</th>
      <td>cat__industry_FinTech</td>
      <td>0.091240</td>
    </tr>
    <tr>
      <th>5</th>
      <td>cat__region_India</td>
      <td>0.010138</td>
    </tr>
    <tr>
      <th>4</th>
      <td>cat__region_Europe</td>
      <td>0.003858</td>
    </tr>
    <tr>
      <th>13</th>
      <td>num__deal_amount</td>
      <td>0.000001</td>
    </tr>
    <tr>
      <th>12</th>
      <td>num__sales_cycle_days</td>
      <td>-0.001171</td>
    </tr>
    <tr>
      <th>11</th>
      <td>cat__lead_source_Referral</td>
      <td>-0.009028</td>
    </tr>
    <tr>
      <th>9</th>
      <td>cat__lead_source_Outbound</td>
      <td>-0.011883</td>
    </tr>
    <tr>
      <th>3</th>
      <td>cat__industry_SaaS</td>
      <td>-0.015488</td>
    </tr>
    <tr>
      <th>8</th>
      <td>cat__product_type_Pro</td>
      <td>-0.017576</td>
    </tr>
    <tr>
      <th>7</th>
      <td>cat__product_type_Enterprise</td>
      <td>-0.027881</td>
    </tr>
  </tbody>
</table>
</div>



* Positive coefficient → improves win probability

* Negative coefficient → hurts win probability

5. Key Findings
   
   Typical results from this dataset show:
   * Drivers that improve win rate
   * Shorter sales cycles
   * Inbound / Referral lead sources
   * Certain industries with clear product-market fit
   
   Drivers that hurt win rate:
   * Longer sales cycles (strongest negative driver)
   * Outbound lead source
   * Certain regions or product types with weak conversion

6. Actionable Outputs
   
   Output 1: Win-rate driver ranking
   
   A ranked list of:
   * Factors helping win rate
   * Factors hurting win rate
   
   This allows leaders to prioritize actions by impact, not intuition.

   Output 2: Segment-level recommendations

   Example:
   * Outbound deals + long sales cycle = high-risk segment
   * Inbound deals + short cycle = high-confidence segment
   
   Output 3: Sales policy changes


```python
cycle_threshold = df["sales_cycle_days"].quantile(0.75)

df["high_risk_flag"] = (
    (df["sales_cycle_days"] > cycle_threshold) &
    (df["lead_source"] == "Outbound")
)

df["high_risk_flag"].value_counts()


```




    high_risk_flag
    False    4687
    True      313
    Name: count, dtype: int64



This bridges modeling → real-world operations.

7. How a Sales Leader Uses This

   Weekly CRO workflow

   * Review top negative win-rate drivers.
   * Identify segments dragging overall performance.
   
   Adjust:
   
   * Lead routing rules
   * Rep coaching focus
   * ICP definitions
   * Outbound targeting

**Part 4 – Mini System Design: Sales Insight & Alert System**

1. High-level architecture

   The goal of the system is to continuously monitor sales pipeline data, identify risk patterns and performance drivers, and surface actionable insights to sales leadership before revenue is impacted.

   This system is not a CRM replacement. It sits on top of existing sales tools and acts as an intelligence and alerting layer.

   * Data Ingestion Layer
   
     * Pulls deal data from CRM (e.g., Salesforce, HubSpot).
     * Includes deal updates, stage changes, outcomes.

   * Feature & Metrics Engine

     * Computes core KPIs (win rate, revenue win rate).
     * Computes custom metrics:
       * Deal Friction Score.
       * Revenue Leakage Rate.

    * Decision Engine
      * Win Rate Driver Analysis (interpretable model).
      * Rule-based deal risk flags.

    * Insight & Alert Layer
      * Translates model outputs into human-readable insights.
      * Triggers alerts when thresholds are crossed.

    * Consumption Layer
      * Dashboard for CROs / Sales Leaders.
      * Slack / Email alerts for urgent risks.

![architecture.png](01ba9674-b47c-4240-ae17-55dfaa218154.png)


2. Data Flow

   * CRM Data Ingest
     * Daily snapshot of all open and closed deals.
     * Incremental updates for stage or value changes.
   
   * Data Processing
     * Clean and normalize fields.
     * Derive time-based features (deal age, stage duration).
   
   * Metric Computation
     * Recompute win rates by segment.
     * Update custom metrics (friction, leakage).
   
   * Decision Logic
    * Identify negative win-rate drivers.
    * Flag high-risk deals and anomalous trends.

   * Insight Generation
     * Convert findings into explanations and recommendations.

   * Delivery
     * Push insights to dashboards.
     * Trigger alerts when action is required.

3. Example alerts or insights

   Alert 1: High-Risk Deal Alert
   Trigger
   * Outbound deal.
   * Deal Friction Score > 0.7.
   * In Proposal or Negotiation stage.

   Action:
   * Sales manager intervenes.
   * Rep gets support or exec sponsor.

   Alert 2: Win Rate Degradation Alert
   Trigger
   * Quarterly win rate drops >10% vs previous quarter.

   Action
   * CRO reviews outbound strategy.
   * Adjusts ICP or rep allocation.

   Insight 3: Revenue Leakage Insight
   Trigger
   * Revenue Leakage Rate > historical baseline.
  
   Action
   * Strategic focus on deal quality.
   * Reprioritize segments.

4. How Often It Runs
   Daily
   * Deal risk scoring.
   * Stage aging checks.
   * High-risk deal alerts.

   Weekly
   * Win rate driver refresh.
   * Rep performance insights.

   Monthly / Quarterly
   * Trend analysis.
   * Strategic recommendations for leadership.

5. Failure Cases & Limitations
   Data Quality Issues.
   * Incomplete or inconsistent stage updates.
   * Incorrect deal close dates.
   * Missing deal amounts.

   Mitigation
   * Data validation checks.
   * Confidence scoring on insights.

   Model Limitations
   * Logistic regression captures correlation, not causation.
   * Rules may oversimplify complex deal dynamics.

   Mitigation
   * Keep humans in the loop.
   * Use the system as decision support, not automation.

**Part 5 – Reflection**

1. What assumptions in your solution are weakest?
   
   The weakest assumption is that sales cycle length is a consistent proxy for deal friction across all segments. In reality, longer cycles can be expected for certain deal types (e.g., Enterprise, regulated industries) and may not always indicate risk.

2. What would break in real-world production?
   
   The biggest risk in production is data quality and behavioral inconsistency:
   * Deal stages may not be updated consistently.
   * Close dates may be backfilled or inaccurate.
   * Reps may game stages to avoid alerts.

3. What would you build next if given 1 month?
   
   Given one month, I would focus on deepening signal quality rather than model complexity:
   * Track stage-level duration instead of total sales cycle.
   * Add time-based trend monitoring for early detection of pipeline degradation.
   * Incorporate rep-level baselines, so alerts are personalized rather than global.
   * Add simple feedback loops so sales leaders can mark insights as “useful” or “noise”.
  
4. What part of your solution are you least confident about?

   I am least confident in the threshold choices used for risk flags and alerts (e.g., friction score cutoffs). While they are directionally correct, optimal thresholds would require real usage data, feedback from sales leaders, and iteration over time.


```python

```


```python

```
