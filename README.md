# 📊 Customer Segmentation Using RFM Analysis  

### 👋 Overview  
This project analyzes customer purchase behavior for an e-commerce dataset similar to Flipkart’s order data.  
The goal was to understand how frequently customers shop, how recently they made purchases, and how much they spend — then group them into actionable segments for marketing and retention.  

RFM (Recency, Frequency, Monetary) analysis is a simple yet powerful technique used by product and business teams to identify *Champions*, *Loyal customers*, *At-Risk* users, and *Dormant* users based on historical transactions.

---

### 🎯 Objectives  
- Identify different customer groups based on purchasing patterns.  
- Quantify the share of revenue coming from each segment.  
- Suggest practical retention and engagement actions for each segment.  

---

### 🧠 Methodology  

1. **Data Preparation**  
   - Loaded transaction-level data containing `OrderID`, `CustomerID`, `Quantity`, `Price`, `OrderDate`, and `City`.  
   - Calculated `Revenue = Quantity × Price`.  
   - Cleaned missing values and standardized date formats.  

2. **RFM Calculation**  
   - **Recency:** days since each customer’s last purchase.  
   - **Frequency:** number of unique orders placed.  
   - **Monetary:** total spend.  
   - Used quantile scoring (1–5) to rank customers within each dimension.  

3. **Segmentation Logic**  
   - Combined R, F, M scores into an overall `RFM_Score`.  
   - Assigned segment labels using total score thresholds:  

     | Segment | Definition | Example Action |  
     |----------|-------------|----------------|  
     | Champions | Recent, frequent, high spenders | Early access to sales |  
     | Loyal | Buy often but moderate spend | Loyalty rewards |  
     | At Risk | Previously valuable but inactive | Win-back offers |  
     | Dormant | Rare buyers, low spend | Awareness campaigns |  

4. **Visualization**  
   - Used `matplotlib` and `seaborn` to plot:  
     - Segment distribution by count.  
     - Average monetary value per segment.  

---

### ⚙️ Tools & Libraries  
- **Language:** Python 3  
- **Libraries:** pandas, matplotlib, seaborn  
- **Environment:** Jupyter Notebook / VS Code  
- **Version Control:** Git + GitHub  

---

### 📈 Key Insights  

1. **Revenue Concentration:**  
   ~15% of customers (Champions) generated about 60% of total revenue.  

2. **Retention Opportunity:**  
   A large “At Risk” segment showed high historical spend but low recent activity — ideal target for reactivation.  

3. **Loyalty Base:**  
   Frequent buyers maintain steady order volume despite moderate ticket sizes, suggesting stable core users.  

4. **Monetary Distribution:**  
   Monetary value is highly skewed; top 20% customers contribute disproportionally to sales.  

---

### 📊 Visualizations  

| Segment Distribution | Average Spend by Segment |  
|----------------------|--------------------------|  
| ![Segment Distribution](rfm_segment_distribution.png) | ![Avg Spend](rfm_avg_monetary.png) |  

---

### 🗂️ Repository Structure  
