# Hotel Summer Data Analysis

## Objective
* Get insights from the year 2016 under resort hotel during summer period (July and August)
* Deduce factors contributing to high cancellation rate
* Provide recommendations/possible Solutions

## About the Dataset
The dataset contains 119391 columns and 17 rows (Booking ID, Hotel, Booking Date, Arrival Date, , Lead Time, Nights, Guests, Distribution Channel, Customer Type, Country, Deposit Type, Avg Daily Rate, Status, Status Update, Cancelled (0/1), Revenue, Revenue Loss).

## About the Project
The project was carried out using Mainly PowerBi, because the data was clean, the project involved creation of visualization and generation of insight, various measures were created in order to enhance the analytics process,
### Measures Used
% Cancelled = 
    DIVIDE([Total Cancelled], [Total # of Transaction], 0)

Average_ADR = 
    AVERAGE(Data[Avg Daily Rate])

Total # of Transaction = COUNTROWS(Data)

Total Cancelled = 
    CALCULATE([Total # of Transaction], Data[Cancelled (0/1)] = 0)

Total Revenue = SUM(Data[Revenue])

Total Revenue Lost = SUM(Data[Revenue Loss])

A custom calendar table was created using the DAX formula; 

Calendar = ADDCOLUMNS(
 CALENDARAUTO(),
    "Year", YEAR([Date]),

    "Month", FORMAT([Date],"mmm"),

    "Month num", MONTH([Date]),

    "quarter", FORMAT([Date], "\QQ"),

    "weekdays", FORMAT([Date],"ddd"),

    "Week num", WEEKDAY([Date]))
and linked to the data table

![Model](https://github.com/RaphDeAnalyst/Hotel_Summer_Data_Analysis/assets/76891015/58a06033-517e-4bef-b376-590af4eb16f3)

The full report is presented [here](https://github.com/RaphDeAnalyst/Hotel_Summer_Data_Analysis/blob/main/Project%20Report.pdf).
![FULLDASHBOARD](https://github.com/RaphDeAnalyst/Hotel_Summer_Data_Analysis/assets/76891015/e70ea1e2-9f4d-4f01-b2f2-2ad1aa031576)
``