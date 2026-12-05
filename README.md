# Spotify Streaming & Revenue Analytics Dashboard

An interactive **Power BI** dashboard analyzing Spotify user streaming behavior, artist performance, subscription revenue, and ad monetization.

## 📊 Overview
This project transforms raw streaming logs and billing records into visual insights, helping to track user engagement alongside financial metrics like subscription fees, ad revenue, and promotional discounts.

## 🗂️ Data Model
The dashboard connects four core data tables:
* **`Streaming_Logs`**: Tracks playback duration (`ms_Played`) and how streams end (`Reason_End`: `endplay`, `fwdbtn`, `logout`, `trackdone`, `unexpected-exit`).
* **`Monthly_Billing`**: Contains financial metrics including `Monthly_Fee_USD`, `Ad_Revenue_USD`, `Net_Subscription_Revenue_USD`, `Promo_Discount_USD`, and `Payment_Processing_Cost_USD`.
* **`Tracks`**: Song metadata and artist mappings (`Artist_Name`).
* **`Users`**: User demographics (`Age`, `Country`).

## 📈 Key Visualizations & Insights
* **Top Artists by Stream Time**: Horizontal bar chart ranking top-played artists (including Dua Lipa, Coldplay, Arijit Singh, Sabrina Carpenter, Imagine Dragons, Billie Eilish, AP Dhillon, and The Weeknd).
* **Revenue & Cost KPIs**:
  * **Total Ad Revenue**: Gauge chart tracking overall ad revenue (`5.066` USD).
  * **Financial Cards**: Quick summaries for Promo Discount Count (`360`), Net Subscription Revenue (`2.40K` USD), Average Gross Subscription (`7.04` USD), and Total Payment Processing Cost (`137.41` USD).
* **Playback & Engagement Trends**:
  * **Stream Time vs. Ad Revenue**: Area chart correlating milliseconds played with ad revenue generated.
  * **Monthly Fees by Track End Reason**: Treemap breaking down subscription fees across user actions (e.g., completing a track vs. skipping forward).
* **AI-Driven Key Influencers**: Identifies primary factors driving changes in billing months (such as drops in net subscription revenue).
* **Demographics & Geography**:
  * **Geographic Distribution**: Global map displaying user reach across regions.
  * **Listener Age Breakdown**: Donut chart comparing age distribution across major artists.

## 🛠️ Tools Used
* **Microsoft Power BI Desktop** (Data Modeling, DAX, Data Visualization, Key Influencers AI Visual)

## 🚀 How to Use
1. Clone this repository or download the `.pbix` file.
2. Open the file using **Power BI Desktop**.
3. Use the interactive charts and slicers to filter data by artist, country, or playback behavior.
