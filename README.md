# ☕Sedukopi-Business-Performance-Analysis
<img width="1610" height="432" alt="Sedukopi (2)" src="https://github.com/user-attachments/assets/01f13088-f0ad-4abc-a661-4c7b5aa54440" />

Sedukopi is a self-initiated data analysis project that explores the business performance of a coffee shop chain operating across multiple locations. Using Microsoft Excel, the project examines operational and transaction data to uncover business patterns and provide insights into seven key areas: outlet revenue performance, best-selling menu items, peak operating hours, revenue trends, customer payment preferences, order types, and menu revenue contribution. The goal is to turn raw data into meaningful findings that can help improve operational efficiency and support better business decisions.

# 🛢Database-Scheme
<img width="857" height="571" alt="Sedukopi (3)" src="https://github.com/user-attachments/assets/d438ce75-a4c1-4bf8-be13-d4534dc4fdd3" />

| File | Description |
|---|---|
| [`menu_items.csv`](menu_items.csv) | Contains menu item information, including item names, categories, selling prices, cost prices, availability status, and calorie counts. Used for menu performance, pricing, and profitability analysis. |
| [`order_details.csv`](order_details.csv) | Contains individual transaction details, including order IDs, menu item IDs, quantities, unit prices, subtotals, and order notes. Used to analyze product sales, transaction composition, and purchasing patterns. |
| [`orders.csv`](orders.csv) | Contains transaction records, including order dates, times, outlet IDs, total amounts, payment methods, order types, and staff IDs. Used for sales performance, revenue trends, and transaction analysis. |
| [`outlets.csv`](outlets.csv) | Contains outlet information, including outlet names, locations, addresses, managers, opening dates, operational status, and seating capacity. Used for outlet performance and operational analysis. |
| [`staff.csv`](staff.csv) | Contains employee records, including staff names, roles, assigned outlets, hiring dates, monthly salaries, and employment status. Used for workforce and staffing analysis. |

## 🔎Data-Overview
<img width="4757" height="354" alt="data overview" src="https://github.com/user-attachments/assets/12d4073e-d192-4d9c-b00e-1b3928d02f0b" />

The dataset captures Sedukopi's sales from January 2022 to March 2025, covering 5000 orders and generating Rp392.91 million in total revenue. The average order value was Rp78,581, while the median stood at approximately Rp64,000, suggesting that a relatively small number of high-value orders pushed the average upward.

Of the 20 outlets, 18 recorded transactions, while 70 out of 80 menu items were sold at least once.

## ❓The-Business-Question
1. Which Branch has the Highest and Lowest Income?
2. Which menus are the best-sellers for each category?
3. When is the busiest time?
4.  Is the Revenue Still Growing or started to slow down?
5.  Is digital diplacing cash as the payment method?
6.  Which order type has the most sales?
7.  Are a few menu items driving most of the revenue?

### ❶Which-Outlets-has-the-Most-Highest-and-Lowest-Revenue?
<img width="1920" height="517" alt="Sedukopi (5)" src="https://github.com/user-attachments/assets/cf95ed86-fa3f-4754-a98d-661d0beb0f0e" />

In the overall revenue ranking, Senopati takes the lead with Rp25.53 million, while the three newest outlets, Setia Budi Medan, Pettarani, and Margonda, sit at the bottom with Rp16-17 million each. However, all three only opened in 2023, giving them just 22-26 months of operating compared to the full 39-month period.

Once revenue is adjusted for active operaing months, the ranking tells a different story. Pettarany (Rp749K/month), Malioboro (Rp746K/month), Polonia (Rp731K/month) and Margonda (Rp728K/month) move to the top of the list.

The outlets showing weaker performance are actually the longer-established ones: Sudirman (Rp532K/month), Dago (Rp543K), Blok M (Rp562K), and Thamrin (Rp567K). The gap between the highest- and lowest-performing outlets is approximately 40%.

Two other outlets, Sudirman Jogja and Panakkukang, were temporarily closed and recorded no transactions during the analysis period.

>[!NOTE]
> The average receipt value is fairly consistent across all outlets (ranging from IDR 72.6 thousand in Darmo to IDR 84.3 thousand in Tunjungan). Therefore, what distinguishes top-performing outlets from underperforming ones is the volume of incoming orders, rather than the size of individual customer purchases. New outlets outside of Jakarta are attracting orders at a faster rate than long-established flagship locations in Central Jakarta.

> If average order values are similar across outlets, the next question is: **what are customers actually ordering? Which menu items are the most popular among them?**

### ❷Which-Menus-are-the-Best-Sellers-for-each-Category?
<img width="1920" height="999" alt="Sedukopi (4)" src="https://github.com/user-attachments/assets/b6be5294-070c-4007-b98b-c424a18dce5e" />

The top-selling items in each category are **Matcha Espresso Fusion** (Coffee, 180 servings), **Strawberry Smoothie** (Non-Coffee, 174), **Croissant Butter** (Food, 176), and **Cheese Cake Slice** (Snack, 177).

Interestingly, the Coffee category winner is one of the cheapest options at Rp27K. Meanwhile, **Club Sandwich**, despite ranking only third in Food by units sold, generates the highest revenue across the entire menu at Rp11.95 million.

The gap between the best- and worst-selling items within each category is relatively narrow. In Coffee, for example, the top item sold 180 servings compared to 127 for the lowest-ranked item. This suggests that no available menu item is significantly underperforming in terms of sales volume.

Gross margins are also remarkably consistent across all categories, hovering around 70%. This means servings contribute to gross profit at roughly the same rate, regardless of category.

>[!NOTE]
> Ten menu items never appeared in any recorded transaction, and all were marked as unavailable (is_available = false) in the menu database: Kopi Susu Gula Aren, Kopi Susu Pandan, Dirty Chai, Hazelnut Latte, French Press, Thai Tea, Jasmine Tea, Chicken Rice Bowl, Burger Beef Classic, and Banana Cake. Notably, this list includes Kopi Susu Gula Aren, a drink commonly considered a signature offering among local coffee shops.

### ❸When is the busiest time?
<img width="1080" height="720" alt="Peak Hour" src="https://github.com/user-attachments/assets/e3663e76-f007-41f6-a063-e7e4a8eb3255" />
<img width="1785" height="352" alt="Sedukopi (6)" src="https://github.com/user-attachments/assets/8f44ad38-1b78-4944-8cec-90fd9d68b5ba" />

The sales pattern is remarkably consistent, with three distinct peak periods: morning (07:00–09:00), lunchtime (12:00–14:00), and after-work hours (17:00–20:00). Together, these seven hours account for 77.4% of total orders and 77.6% of revenue.

During peak hours, an average of approximately 550 orders is recorded per hour, compared to just 125 during quieter periods, making peak-hour activity roughly 4.4 times higher.

Day of the week has relatively little impact on sales. Sunday leads with 760 orders, only 7.5% more than Monday's 707 orders.

The category mix also remains stable throughout the day, with Coffee consistently accounting for 35–38% of servings. This suggests that ingredient preparation does not need to vary significantly by time of day; the main adjustment should be in preparation volume to accommodate changing demand.

<img width="807" height="418" alt="tabel rawan sibuk" src="https://github.com/user-attachments/assets/9b52608e-3924-4e70-92e7-0cf9609324c1" />

>[!NOTE]
> Seven outlets have only one active barista: Blok M, Riau, Tunjungan, Darmo, Polonia, Setia Budi Medan, and Margonda. With three distinct peak periods spread across a 13-hour operating window (07:00–20:00), a single barista cannot realistically cover all shifts.
> Staffing distribution is also uneven across certain outlets. Setia Budi Medan, for example, has three supervisors for every one barista, while Darmo has two managers for a single barista.
> This highlights a potential operational bottleneck: staffing capacity during peak hours may be one of Sedukopi's main constraints on handling customer demand.


