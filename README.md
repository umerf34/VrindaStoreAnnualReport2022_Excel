# Vrinda Store annual report, 2022

I wanted a straight answer on the 2022 orders: who was buying, from which states, and which channels actually moved the sales. This is the Excel report I put together for that.

Women, mostly aged 30-49, and mostly through Amazon, Myntra and Flipkart. Maharashtra, Karnataka and Uttar Pradesh were the top three states.

![Vrinda Store Annual Report 2022 dashboard](Visual%20Summary.png)

## The data

There are two workbooks here.

`Vrinda Store Data Analysis_rawdata.xlsx` is the original file. 31,047 order lines. One sheet with the orders, and a second sheet that only has a YouTube link for the project walkthrough (`https://www.youtube.com/watch?v=gTK5rNhWJyA`).

`Vrinda Store Data Analysis_final.xlsx` is the cleaned copy, with the pivot tables and the dashboard.

Each row has order id, customer id, gender, age, date, status, channel, SKU, category, size, qty, amount in INR, and shipping city/state. All of it is India. Amount across the file is ₹2,11,76,377.

I didn't find a license or source note in the repo, so I'm leaving the data as it came in the project workbook.

## What I did

The raw Gender column had `M` and `W` mixed in with Men and Women. 116 rows. I mapped those so the same people wouldn't split into four groups on the pivot.

Then I added two columns on the cleaned sheet:

- Age group: Teenager 18-29, Adult 30-49, Senior 50 and above
- Month, taken from the order date

After that it was pivot tables. Sales vs orders by month, men vs women, order status, top 5 states, age vs gender, and channel. The dashboard has Month and Channel slicers.

Most orders were delivered: 28,641 out of 31,047, about 92%. I left cancelled, returned and refunded rows in the sales totals.

## What I found

Women brought in about 64% of sales, ₹1,35,62,773. Men were about 36%, ₹76,13,604. The dashboard pie is 64 / 36.

Adults aged 30-49 were half of sales, 50%. On the age vs gender chart, which counts orders rather than amount, adult women alone are about 35% of orders.

Maharashtra ₹29,82,659, Karnataka ₹26,46,358 and Uttar Pradesh ₹21,04,659. Together that's about 36.5% of sales. Telangana and Tamil Nadu come next.

Amazon, Myntra and Flipkart were about 80% of orders and about 80% of sales. Amazon alone was around 35.5%.

March was the best month, ₹19,28,793 from 2,819 orders. November was the weakest, ₹16,14,656. Sales were stronger in the first half and slid after August.

If I had to pick one group for 2023, it would still be women aged 30-49, with spend on Amazon, Myntra and Flipkart, especially in those three states. That's a targeting note from this file, not a tested campaign.

## Opening the files

Excel is enough. Open the final workbook and start on the Dasboard sheet. Yes, the sheet name is misspelled. The slicers there are Month and Channel.

There's no code to run.

## What I'd do next

A few things I didn't clean up.

The Date column only has the 4th, 5th and 6th of each month. That can't be right for a full year of orders. The Month field still runs Jan to Dec, so the monthly chart is usable, but I wouldn't trust anything at day level.

Two category values are typed as "Womenestern Dress". Small, but I left them.

Sales totals include cancelled, returned and refunded orders, about ₹14.7 lakh. For a cleaner 2023 view I'd redo the pivots on delivered orders only.

I'd also look at category and size. Sets and kurtas are most of the rows, and I barely touched that.

Repeat customers are another gap. There are 28,437 customer ids and 28,471 distinct order ids, so almost everyone shows up once. That might be how the sample was built, not real buying behaviour. I didn't check it properly.
