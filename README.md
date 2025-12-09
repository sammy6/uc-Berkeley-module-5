# Will the Customer Accept the Coupon?
## Practical Application 1 – Data Analysis Project

### **Project Overview**
This project explores factors influencing whether a driver accepts a coupon while driving. Using survey data from the UCI Machine Learning Repository, we analyze differences between customers who accepted a coupon and those who declined. The goal is to use Python, Pandas, and visualizations to uncover behavioral patterns and insights.

---

## **Dataset Summary**
The dataset contains **12,684 records** with attributes including:
- Demographics (age, gender, income, marital status)
- Driving context (destination, time, weather, temperature, passenger)
- Behavioral habits (visits to bars, restaurants, coffee houses)
- Coupon type offered (5 categories)
- Acceptance (Y = 1) or Rejection (Y = 0)

Missing values were handled by:
- Dropping the nearly empty `car` column  
- Dropping rows with small-percentage missing values

---

# **Bar Coupon Investigation (Guided Section)**

### **Key Findings**
- **Bar coupon acceptance:** **41.19%**
- **Heavy bar-goers (>3 times/month):** 76% acceptance  
- **Light bar-goers (≤3 times/month):** 37% acceptance

### **Additional Comparisons**
| Group | Acceptance Rate |
|-------|-----------------|
| Bar >1/month AND age >25 | **68.98%** |
| Others | **33.77%** |
| Bar >1/month, no kids, not widowed | **70.94%** |
| Others | **29.70%** |
| Combined OR-conditions target group | **58.71%** |
| Others | **29.99%** |

### **Bar Coupon Hypothesis**
Drivers who accept bar coupons tend to be:
- Regular bar-goers  
- Over age 25  
- Not driving with kids  
- Traveling with partners or friends  
- Frequently visiting budget restaurants  
- Socially active and spontaneous  

These factors make them more likely to accept bar coupons.

---

# **Independent Investigation: Coffee House Coupons**

### **1. Coffee House Coupon Acceptance**
- Acceptance rate: **49.63%**

### **2. Acceptance by Visit Frequency**
| Group | Acceptance |
|--------|------------|
| Heavy visitors (4–8 or >8 visits/month) | **67.26%** |
| Light/rare visitors | **44.59%** |

### **3. Acceptance by Time of Day**
| Time | Acceptance |
|------|-------------|
| **10AM** | **63.48%** |
| **2PM** | **54.55%** |
| 7AM | 44% |
| 6PM | 41.23% |
| 10PM | 42.91% |

### **4. Acceptance by Passenger Type**
| Passenger | Acceptance |
|-----------|------------|
| Partner | **56.70%** |
| Friends | **59.74%** |
| Kids | 47.15% |
| Alone | **43.39%** |

---

# **Summary of Findings: Coffee House Coupon Behavior**

### **Most Likely to Accept**
- Regular coffee-shop visitors  
- Drivers traveling **with friends or partners**  
- Drivers traveling during **late morning or early afternoon**

### **Least Likely to Accept**
- Drivers traveling **alone**  
- Drivers traveling **with kids**  
- Drivers who **rarely visit** coffee shops  

---

# **Hypothesis: Who Accepts Coffee House Coupons?**
Drivers who accept Coffee House coupons tend to be **frequent coffee drinkers**, often traveling with **friends or a partner**. They typically redeem coupons in the **late morning or early afternoon**, when coffee consumption peaks. These individuals show **social or routine-based behaviors**, making them more responsive to coffee-related promotions.

---

## **Repository Structure**
```
project/
│── data/
│   └── coupons.csv
│── notebook/
│   └── coupon_analysis.ipynb
│── README.md
```

---

## **Recommendations**
- Build predictive models (logistic regression or random forest)
- Explore time-based coupon strategy optimization
- Segment customers for targeted coupon delivery
- Analyze cross-coupon acceptance patterns
