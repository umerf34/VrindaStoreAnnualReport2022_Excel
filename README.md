# Vrinda Store annual report, 2022

I wanted a straight answer on the 2022 orders: who was buying, from which states, and which channels actually moved the sales. This is the Excel report I put together for that.

Women, mostly aged 30-49, and mostly through Amazon, Myntra and Flipkart. Maharashtra, Karnataka and Uttar Pradesh were the top three states.

![Vrinda Store Annual Report 2022 dashboard](Visual%20Summary.png)

## The data

There are two workbooks here.

`Vrinda Store Data Analysis_rawdata.xlsx` is the original file. 31,047 order lines. One sheet with the orders, and a second sheet that only has a YouTube link for the project walkthrough (`https://www.youtube.com/watch?v=gTK5rNhWJyA`).

`Vrinda Store Data Analysis_final.xlsx` is the cleaned copy, with the pivot tables and the dashboard.

Each row has order id, customer id, gender, age, date, status, channel, SKU, category, size, qty, amount in INR, and shipping city/state. All of it is India. Amount across the file is ₹2,11,76,377.

I didn't find a license or source note in the repo, so I'm leaving the data as it came in the project workbook. No extra disclosure was written on the files either.

## What I did

The raw Gender column had `M` and `W` mixed in with Men and Women. 116 rows. I mapped those so the same people wouldn't split into four groups on the pivot.

Then I added two columns on the cleaned sheet:

- Age group: Teenager 18-29, Adult 30-49, Senior 50 and above
- Month, taken from the order date

After that it was pivot tables. Sales vs orders by month, men vs women, order status, top 5 states, age vs gender, and channel. The dashboard has Month and Channel slicers.

Most orders were delivered: 28,641 out of 31,047, about 92%. I left cancelled, returned and refunded rows in the sales totals.
