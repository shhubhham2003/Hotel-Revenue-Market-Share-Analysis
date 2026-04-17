# Hospitality-Revenue-Analytics-Dashboard

Comprehensive Power BI analytics solution for a multi-property hotel chain network (May–Jul). Features interactive dashboards, 25+ custom DAX measures, and a star schema data model covering revenue performance, booking trends, occupancy analysis, cancellation patterns, and WoW operational insights across Luxury and Business properties.


## Youtube Video Link: https://www.youtube.com/watch?v=kDuBB-03-1Q


## Dashboards

![Dashboard](https://github.com/user-attachments/assets/f94704eb-4142-47bc-a110-869fc4defb8b)


## Data Model

<img width="1920" height="1080" alt="Screenshot (262)" src="https://github.com/user-attachments/assets/bab22acc-ac98-4bf6-978b-55c9aba6f608" />


## Key Measures Used
```dax
-- Revenue
Revenue = SUM(fact_bookings[revenue_realized])
ADR = DIVIDE([Revenue],[Total Bookings],0)
RevPAR = DIVIDE([Revenue],[Total Capacity])

-- Bookings
Total Bookings = COUNT(fact_bookings[booking_id])
Total Capacity = SUM(fact_aggregated_bookings[capacity])
Total Succesful Bookings = SUM(fact_aggregated_bookings[successful_bookings])
Cancellation % = DIVIDE([Total cancelled bookings],[Total Bookings])
No Show rate % = DIVIDE([Total no show bookings],[Total Bookings])
Realisation % = 1-([Cancellation %]+[No Show rate %])
Occupancy % = DIVIDE([Total Succesful Bookings],[Total Capacity],0)

-- Daily Metrics
No of days = DATEDIFF(MIN(dim_date[date]),MAX(dim_date[date]),DAY)+1
DSRN = DIVIDE([Total Capacity],[No of days])
DBRN = DIVIDE([Total Bookings],[No of days])
DURN = DIVIDE([Total Checked Out],[No of days])

-- WoW Changes
Revenue WoW change % =
Var selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn]))
var revcw = CALCULATE([Revenue],dim_date[wn]=selv)
var revpw = CALCULATE([Revenue],FILTER(ALL(dim_date),dim_date[wn]=selv-1))
return DIVIDE(revcw,revpw,0)-1

Occupancy WoW change % =
Var selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn]))
var revcw = CALCULATE([Occupancy %],dim_date[wn]=selv)
var revpw = CALCULATE([Occupancy %],FILTER(ALL(dim_date),dim_date[wn]=selv-1))
return DIVIDE(revcw,revpw,0)-1

ADR WoW change % =
Var selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn]))
var revcw = CALCULATE([ADR],dim_date[wn]=selv)
var revpw = CALCULATE([ADR],FILTER(ALL(dim_date),dim_date[wn]=selv-1))
return DIVIDE(revcw,revpw,0)-1

Revpar WoW change % =
Var selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn]))
var revcw = CALCULATE([RevPAR],dim_date[wn]=selv)
var revpw = CALCULATE([RevPAR],FILTER(ALL(dim_date),dim_date[wn]=selv-1))
return DIVIDE(revcw,revpw,0)-1

Realisation WoW change % =
Var selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn]))
var revcw = CALCULATE([Realisation %],dim_date[wn]=selv)
var revpw = CALCULATE([Realisation %],FILTER(ALL(dim_date),dim_date[wn]=selv-1))
return DIVIDE(revcw,revpw,0)-1

DSRN WoW change % =
Var selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn]))
var revcw = CALCULATE([DSRN],dim_date[wn]=selv)
var revpw = CALCULATE([DSRN],FILTER(ALL(dim_date),dim_date[wn]=selv-1))
return DIVIDE(revcw,revpw,0)-1

DBRN WoW change % =
Var selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn]))
var revcw = CALCULATE([DBRN],dim_date[wn]=selv)
var revpw = CALCULATE([DBRN],FILTER(ALL(dim_date),dim_date[wn]=selv-1))
return DIVIDE(revcw,revpw,0)-1
``` 


## Key Findings

- **Weekend occupancy consistently higher** — Weekends outperform weekdays across all property categories
- **Direct bookings underperform** — Third-party platforms drive higher booking volume than direct channels
- **Luxury properties lead revenue** — Luxury category generates significantly higher RevPAR than Business
- **RT1 rooms most utilized** — Standard room type holds highest booking share across all properties
- **Cancellation rate impacts realisation** — High cancellation % directly suppresses revenue realized vs generated
- **Mumbai and Delhi top performing cities** — Contribute highest share of total network revenue


## Tools Used
- Power BI (PL-300 Certified)
- Microsoft Co-pilot (AB-730 Certified)


## License

This project is for portfolio and educational purposes. Data has been anonymized.
