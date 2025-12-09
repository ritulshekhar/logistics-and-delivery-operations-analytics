# Logistics & Delivery Performance Analytics Dashboard

📦 A comprehensive operations-analytics dashboard built in Tableau Public to monitor delivery performance, SLA compliance, delay causation, and geographic delivery insights for a logistics network.

---

## 🔗 Live Dashboard  
👉 Tableau Public:  
https://public.tableau.com/app/profile/ritul.shekhar/viz/LogisticsandDeliveryOperationsAnalytics/LogisticsDeliveryPerformanceAnalyticsDashboard

---

## 🎯 Purpose

This dashboard helps operations and supply-chain teams to:

- Track on-time delivery rate and SLA compliance  
- Understand delay patterns (distance vs delay, warehouse performance)  
- Identify geographic hot-spots with poor delivery performance  
- Monitor shipment volumes and warehouse load  
- Support data-driven decisions for routing, logistics optimization, and resource allocation  

---

## 📊 Visualizations & Insights

| Section | Visualization / KPI |
|--------|---------------------|
| **KPI Summary** | On-Time Delivery Rate, Average Delay (Days), Total SLA Breaches |
| **Warehouse Performance** | Shipment Volume by Warehouse |
| **Distance Analysis** | Delivery Delay vs Distance scatter + trend line |
| **Geographic SLA Map** | On-Time Delivery % by Destination City (choropleth map) |
| **Time Trend Analysis** | Monthly On-Time Delivery Trend line chart |

---

## 🔎 Key Insights (Synthetic Data)

- On-time delivery rate indicates overall SLA compliance; reveals demand on warehouse–destination routes.  
- Longer-distance shipments show increased delivery delays → need for routing or logistics optimization.  
- Some cities/regions exhibit lower on-time percentages — useful for targeting logistics improvements or alternate carriers.  
- Warehouse-by-volume visualization helps balance load and plan resource allocation.  
- Month-over-month trend helps identify seasonal peaks and SLA risk periods.  

With real data, this framework becomes highly useful for logistics managers, operations analysts, and supply-chain decision makers.

---

## 🧱 Data & Tech Stack

| Component | Tool / Format |
|----------|----------------|
| Dashboard | Tableau Public |
| Data Storage | CSV |
| Data Fields | Shipment IDs, Warehouse & Destination Info, Distance, Order & Delivery Dates, SLA, etc. |

Dataset (synthetic for demo) includes:
- ~60,000 shipments  
- ~15 warehouses  
- Multiple destination cities  
- Delivery dates, distance, SLA compliance  

---
