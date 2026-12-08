# Uber Ride Analytics Dashboard | Power BI

An interactive Power BI dashboard that analyzes Uber ride bookings: completed vs. unsuccessful rides, revenue, distance, vehicle performance, top locations and customer/driver ratings.

> **Credit:** I built this dashboard by following the tutorial [Power BI Dashboard Design: Real-World Uber Data Analysis Project Tutorial](https://youtu.be/lkMYkUMz4RM) by **The Developer** (YouTube). The dataset and design assets come from the tutorial's resources, so they are not included in this repository.

## Dashboard preview
**Home page**
![Home page](Screenshots/home-page.png)

**Overview page**
![Overview page](Screenshots/overview-page.png)

## Key numbers shown in the dashboard
| Metric | Value |
|---|---|
| Completed rides | 93K |
| Unsuccessful rides (cancelled or incomplete) | 57K |
| Total bookings | 150K |
| Revenue | 52M |
| Total distance | 2.51M |
| Average ride distance | 24.64 |
| Average customer rating | 4.40 |
| Average driver rating | 4.23 |

## What the data shows
- **Vehicle types:** Auto (13M), Bike (11M) and Go Mini (10M) bring about 65% of revenue. Uber XL is the lowest at 2M.
- **Unsuccessful rides:** About 38% of bookings did not complete (57K of 150K).
- **Trend:** Monthly revenue stays steady at roughly 4M, and monthly completed rides stay between about 7,100 and 8,200.
- **Locations:** Khandsa is the top pickup location (600 rides) and Ashram is the top drop location (592 rides).

## How it was built
- **Power Query:** loaded the Excel data, promoted headers and set the data types.
- **Data model:** `Uber` (main data), `Calender` (date table), `IMG` (vehicle images) and a `_Measures` table.
- **DAX:** measures such as `Booking_Count`, `Completed_Bookings`, `Lost_Bookings`, `Booking_Value`, `Total_Distance` and `Average_Distance`, plus a field parameter that lets the user switch trends between **Month** and **Quarter**. See [DAX_measures.md](DAX_measures.md).
- **Visuals:** KPI cards, donut charts for ride status, area and column charts for monthly trends, a revenue bar chart by vehicle type, a vehicle selector, and customer/driver rating cards.

## Tools
Power BI Desktop, Power Query, DAX, Excel
