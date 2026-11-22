# DAX Measures and Calculated Columns

Used in the Uber Ride Analytics Dashboard.

## Measures (`_Measures` table)

| Measure | DAX | What it does |
|---|---|---|
| Booking_Count | `DISTINCTCOUNT(Uber[Booking ID])` | Counts unique bookings |
| Completed_Bookings | `CALCULATE([Booking_Count], Uber[Booking Status] = "Completed")` | Bookings that were completed |
| Lost_Bookings | `CALCULATE([Booking_Count], Uber[Booking Status] <> "Completed")` | Unsuccessful bookings (cancelled or incomplete) |
| Booking_remove_status_filter | `CALCULATE([Booking_Count], ALL(Uber[Booking Status]))` | Total bookings, ignoring the status filter (used as the full circle in the donut charts) |
| Booking_Value | `SUM(Uber[Booking Value])` | Total revenue |
| Total_Distance | `SUM(Uber[Ride Distance])` | Total distance of all rides |
| Average_Distance | `AVERAGE(Uber[Ride Distance])` | Average distance per ride |

## Date table (`Calender`) columns

| Column | DAX |
|---|---|
| Month | `FORMAT(Calender[Date], "mmm")` |
| MonthIndex | `MONTH(Calender[Date])` |
| Quarter | `"Q" & QUARTER(Calender[Date])` |
| QuaterIndex | `QUARTER(Calender[Date])` |

## Field parameter (Month / Quarter switch)

```dax
Date Axis = {
    ("Month", NAMEOF('Calender'[Month]), 0),
    ("Quarter", NAMEOF('Calender'[Quarter]), 1)
}
```

It lets the user switch the trend charts between monthly and quarterly view with one button.
