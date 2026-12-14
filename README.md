# UK Train Performance: Delays, Cancellations and Revenue

Where do UK train journeys go wrong, how often, and what does it cost? This project turns 31,653 train tickets (January to April 2024) into an interactive Tableau dashboard that answers those questions in a few clicks.

**Live dashboard:** _add your Tableau Public link here_ (publish with File → Save to Tableau Public)
**Dataset:** [`data/UK_Trains_Clean.csv`](data/UK_Trains_Clean.csv)

![UK Train Performance dashboard](images/dashboard.png)

## Project Objective

To analyse UK rail journeys from 1 January to 30 April 2024, find out which routes, ticket types, travel times and purchase channels are linked to the most delays and cancellations, and show how disruption connects to revenue and refund requests.

## KPIs (Key Performance Indicators)

- Number of journeys
- Total revenue (£)
- On-time rate (%)
- Cancellation rate (%)
- Refund request rate (%)
- Average delay when a train is late (minutes)
- Monthly revenue and on-time trend
- Delay and cancellation reasons
- Route reliability (share of journeys delayed or cancelled)
- Travel demand by weekday and departure hour
- Revenue by ticket type and class

## Process

1. **Checked the data first.** I looked for duplicate transactions (none), blank values and inconsistent labels in all 18 original columns.
2. **Cleaned and standardised it.**
   - Merged duplicate spellings of the same delay reason: "Signal failure" became "Signal Failure", "Staff Shortage" became "Staffing", and "Weather Conditions" became "Weather".
   - Unified "Edinburgh" and "Edinburgh Waverley".
   - Replaced blank Railcard values with "None" and blank delay reasons with "No Delay".
   - Left Actual Arrival Time empty for cancelled journeys, because those trains never arrived.
3. **Created new fields** to make the analysis easier: Delay (min), Scheduled Duration, Route, Journey Month, Weekday, Departure Hour, Days Booked in Advance, Peak Period, Price Band, and 1/0 flags for delayed, cancelled and refunded journeys.
4. **Built six views in Tableau** and combined them into one dashboard with filters for month, ticket class, railcard and departure station.

The full list of cleaning steps is on the "Cleaning Log" sheet of [`data/UK_Trains_Clean.xlsx`](data/UK_Trains_Clean.xlsx).

## Dashboard Interaction

The dashboard is built around one question: where and when does the service break down?

- **KPI strip:** journeys, revenue, on-time rate, cancellation rate, refund rate and average delay. All six update with every filter.
- **Monthly Trend:** monthly revenue as bars with the on-time rate as a line.
- **Delay Reasons:** the recorded causes of disruption, from most to least common.
- **Route Reliability:** the least reliable busy routes (300+ tickets), ranked by the share of journeys delayed or cancelled.
- **When Do Passengers Travel?:** a weekday by hour heat map that shows the morning and evening peaks.
- **Ticket Mix:** revenue by ticket type (Advance, Off-Peak, Anytime), split by First Class and Standard.
- **Filters:** Railcard, Ticket Class, Departure Station and Journey Month apply to every chart at once.
- **Click to explore:** selecting a route or a delay reason filters the rest of the dashboard to it.

## Project Insights

- **86.8% of journeys ran on time.** 5.9% were cancelled, and 3.5% ended in a refund request. When trains were late, the average delay was 42 minutes.
- **Two routes drive the reliability problem.** Liverpool Lime Street → London Euston had 80.1% of its journeys delayed or cancelled, and Manchester Piccadilly → London Euston had 70.4%. Among busy routes (300+ tickets), the median route is disrupted only about 9% of the time.
- **That one Liverpool route is also a revenue heavyweight.** Liverpool Lime Street → London Euston brought in about £113,000, the second-highest of any route, so its problems hit income directly.
- **Weather is the most recorded cause of disruption (1,372 journeys),** followed by signal failure (970), staffing (809), technical issues (707) and traffic (314).
- **Cancellations are concentrated in signalling and staffing.** Signal failure (519) and staffing (454) account for the most cancelled journeys, while weather (445) is a close third.
- **Peak travel is the riskiest.** 16.2% of peak-time journeys (06:00 to 09:59 and 16:00 to 18:59) were delayed or cancelled, against 9.4% off-peak. The busiest departure hours are 6am, 6pm, 5pm and 7am.
- **Buying online goes with fewer problems.** 7.7% of online purchases were disrupted, compared with 20.9% of tickets bought at the station. This probably reflects which routes and times each channel is used for, but the gap is large enough to be worth a closer look.
- **Higher-priced tickets are exposed to more risk.** Tickets of £100 or more were disrupted 50.4% of the time, against under 11% for tickets of £25 or less. The pattern follows the long-distance routes above.
- **Refunds follow disruption.** Every refund request in the data comes from a delayed or cancelled journey, but only 26.8% of disrupted journeys led to a request, so many affected passengers never ask.
- **Weekday barely matters.** Disruption sits between 11.9% (Friday) and 14.0% (Tuesday), so time of day and route matter far more than the day of the week.

## Conclusions

- Reliability is a route problem, not a network-wide problem. A small number of routes explain most of the disruption.
- Peak-time services and tickets bought at the station carry noticeably more disruption.
- Weather matters most overall, but cancellations are driven by signal failures and staffing, which are issues operators can influence.
- Fewer than three in ten disrupted passengers ask for a refund, which suggests an opportunity for clearer communication or automatic compensation.

## Recommendations

- **For operators:** put engineering and timetable attention on the Euston routes from Liverpool and Manchester first, since that is where the biggest reliability gains are.
- **For planning teams:** add staffing and signalling resilience at peak hours, when the most passengers are exposed.
- **For customer service:** make refund and compensation claims easier, for example through proactive messages when a train is delayed or cancelled.
- **For analysts:** extend the data beyond April 2024 to see whether the same routes stay unreliable across seasons.

## Limitations

- The data covers four months only, so seasonal patterns can't be judged.
- Correlations (for example, online purchases and fewer disruptions) don't prove cause.
- Delay and cancellation reasons are as recorded in the source data.

## Future Scope

- Add weather, strike and engineering-works data to test the causes directly.
- Add a longer time range for year-on-year comparison.
- Add passenger-compensation costs to measure the financial impact of disruption.

## Repository Structure

```
data/       cleaned dataset (CSV and Excel with Cleaning Log)
tableau/    calculated fields used in the workbook (add the .twbx here)
docs/       standalone web version of the dashboard (index.html)
images/     dashboard screenshots
```

## Tools

Python (pandas) for cleaning, Tableau for the dashboard, Chart.js for the web version.

## About

Built by _your name_. Questions or feedback are welcome, so please open an issue or get in touch.
