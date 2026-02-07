# Uber-Trip-Analysis_PowerBi

<img width="965" height="603" alt="Screenshot 2026-02-07 213737" src="https://github.com/user-attachments/assets/d7ed406c-4dda-4c08-ac46-52e89d894f5f" />

**1.Problem statement:-**

This project focuses on analyzing Uber trip data using Power Bi to gain insights into booking trends, revenue, and trip efficiency, helping stakeholders make data-driven decisions.

________________________________________

**2.Dataset Description:-**

•	Date – Trip booking date

•	Trip Distance – Distance covered per trip (in miles)

•	Trip Duration – Time taken for each trip

•	Booking Amount – Revenue generated from each ride

•	Payment Type – Type of payment (Card, Cash, PayPal, Google Pay)

•	Trip Type – Day Trip / Night Trip

•	Pickup Location – Starting location

•	Drop-off Location – Ending location

•	Vehicle Type – Uber Black, Comfort, Green, UberX, UberXL

________________________________________

**3.Data Model Setup:-**

Relationships were created as follows:

1.	Trip Details → Location Table via Location ID
2.	Trip Details → Calendar via Date
   
The model diagram shows a star schema connecting fact and dimension tables.

________________________________________

**4.Data Cleaning:-**

Using Power Query Editor:

• Power Query for data transformation and cleaning.

• Data modelling using power BI relationships.

• DAX Functions: SUM, COUNT, AVERAGE, IF.

• Slicers for interactivity and dynamic filtering.

________________________________________

**5.KPI’s:-**

1.	Total Bookings – How many trips were booked over a given period?
2.	Total Booking Value – What is the total revenue generated from all bookings?
3.	Average Booking Value – What is the average revenue per booking?
4.	Total Trip Distance – What is the total distance covered by all trips?
5.	Average Trip Distance – How far are customers traveling on average per trip?
6.	Average Trip Time – What is the average duration of trips?
   
________________________________________

**6. Dashboard Layout:-**

A single dashboard page was designed with clear visuals:

1.	Vehicle Type Analysis(matrix or table visual).
2.	Total Bookings by Day(Area Chart).
3.	Total booking By Location & Most preferred vehicle for Location Pickup(Bar Chart).
4.	Total Booking Amount by Payment type & trip(Donut chart).
   
________________________________________

**7.Additional Enhancements:**

•	Dynamic Title – Update the chart title based on the selected measure.

•	Slicers – Add filters for Date, City, and other interactive filters for deeper analysis.

________________________________________

