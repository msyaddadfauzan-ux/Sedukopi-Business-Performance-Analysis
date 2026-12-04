# ☕Sedukopi-Business-Performance-Analysis
<img width="1610" height="432" alt="Sedukopi (2)" src="https://github.com/user-attachments/assets/01f13088-f0ad-4abc-a661-4c7b5aa54440" />

Sedukopi is a self-initiated data analysis project that explores the business performance of a coffee shop chain operating across multiple locations. Using Microsoft Excel, the project examines operational and transaction data to uncover business patterns and provide insights into seven key areas: outlet revenue performance, best-selling menu items, peak operating hours, revenue trends, customer payment preferences, order types, and menu revenue contribution. The goal is to turn raw data into meaningful findings that can help improve operational efficiency and support better business decisions.

## 🔎Data-Overview
<img width="4757" height="354" alt="data overview" src="https://github.com/user-attachments/assets/12d4073e-d192-4d9c-b00e-1b3928d02f0b" />

The dataset captures Sedukopi's sales from January 2022 to March 2025, covering 5000 orders and generating Rp392.91 million in total revenue. The average order value was Rp78,581, while the median stood at approximately Rp64,000, suggesting that a relatively small number of high-value orders pushed the average upward.

Of the 20 outlets, 18 recorded transactions, while 70 out of 80 menu items were sold at least once.

## 🛢Database-Scheme
<img width="857" height="571" alt="Sedukopi (3)" src="https://github.com/user-attachments/assets/d438ce75-a4c1-4bf8-be13-d4534dc4fdd3" />

The business operates 20 outlets across eight cities, from Senopati to Pettarani. The dataset covers 5,000 transactions and 8,123 order-item records between January 2022 and March 2025, alongside supporting data on 20 outlets, 120 employees, and 80 menu items. Before the analysis, the data was thoroughly validated to ensure consistency and reliability. Transaction totals matched the sum of their respective item subtotals, recorded selling prices aligned with the menu prices, and no transactions were found before the respective outlets began operating.

## ❓The-Business-Question
1. Which Branch has the Highest and Lowest Income?
2. Which menus are the best-sellers for each category?
3. When is the busiest time?
4.  Is the Revenue Still Growing or started to slow down?
5.  Is digital diplacing cash as the payment method?
6.  Which order type has the most sales?
7.  Are a few menu items driving most of the revenue?

### ❶Which-Outlets-has-the-Most-Highest-and-Lowest-Revenue?
<img width="1280" height="720" alt="branch outlet" src="https://github.com/user-attachments/assets/94a9b9a0-023b-4400-9800-9ff846c6a4c8" />   <img width="1280" height="720" alt="branch revenue per month" src="https://github.com/user-attachments/assets/7de1657b-dba7-46ac-903b-94cfec669214" />

In the overall revenue ranking, Senopati takes the lead with Rp25.53 million, while the three newest outlets, Setia Budi Medan, Pettarani, and Margonda, sit at the bottom with Rp16-17 million each. However, all three only opened in 2023, giving them just 22-26 months of operating compared to the full 39-month period.

Once revenue is adjusted for active operaing months, the ranking tells a different story. Pettarany (Rp749K/month), Malioboro (Rp746K/month), Polonia (Rp731K/month) and Margonda (Rp728K/month) move to the top of the list.

The outlets showing weaker performance are actually the longer-established ones: Sudirman (Rp532K/month), Dago (Rp543K), Blok M (Rp562K), and Thamrin (Rp567K). The gap between the highest- and lowest-performing outlets is approximately 40%.

Two other outlets, Sudirman Jogja and Panakkukang, were temporarily closed and recorded no transactions during the analysis period.

> The average receipt value is fairly consistent across all outlets (ranging from IDR 72.6 thousand in Darmo to IDR 84.3 thousand in Tunjungan). Therefore, what distinguishes top-performing outlets from underperforming ones is the volume of incoming orders, rather than the size of individual customer purchases. New outlets outside of Jakarta are attracting orders at a faster rate than long-established flagship locations in Central Jakarta.

### ❷Which-Menus-are-the-Best-Sellers-for-each-Category?
<img width="1920" height="999" alt="Sedukopi (4)" src="https://github.com/user-attachments/assets/b6be5294-070c-4007-b98b-c424a18dce5e" />

The top-selling items in each category are **Matcha Espresso Fusion** (Coffee, 180 servings), **Strawberry Smoothie** (Non-Coffee, 174), **Croissant Butter** (Food, 176), and **Cheese Cake Slice** (Snack, 177).

Interestingly, the Coffee category winner is one of the cheapest options at Rp27K. Meanwhile, **Club Sandwich**, despite ranking only third in Food by units sold, generates the highest revenue across the entire menu at Rp11.95 million.

The gap between the best- and worst-selling items within each category is relatively narrow. In Coffee, for example, the top item sold 180 servings compared to 127 for the lowest-ranked item. This suggests that no available menu item is significantly underperforming in terms of sales volume.

Gross margins are also remarkably consistent across all categories, hovering around 70%. This means servings contribute to gross profit at roughly the same rate, regardless of category.





