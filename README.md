# Electricity Prices in Spain (PVPC) – EDA 2025

This project analyzes hourly electricity prices in the Spanish regulated market (PVPC) during 2025 (January to July), using public data from Red Eléctrica de España (ESIOS API).

## 📌 Project Goals

- Identify cheapest hours to consume electricity
- Understand daily and monthly patterns
- Simulate potential savings by shifting consumption
- Visualize peak and off-peak volatility

## 📊 Dataset

- **Source**: [ESIOS API](https://api.esios.ree.es/)
- **Period**: January 1st – July 31st, 2025
- **Zone**: Spanish Peninsula
- **Frequency**: Hourly

## 🧪 Analysis Overview

- ⏰ Cheapest hour: 3:00–5:00 AM
- 💸 Most expensive moment: January 1st at 09:00, over 0.40 €/kWh
- 📉 Clear off-peak trends between 00:00–07:00
- 📆 January and February are the most expensive months

## 🗂 Project Structure

├── data/
│ └── pvpc_2025_jan_jul_clean.csv
├── notebooks/
│ ├── analysis.ipynb
│ └── API.ipynb ← (excluded from Git)
├── requirements.txt
├── .gitignore
└── README.md


## 🛠️ Technologies

- Python 3.10
- Pandas, Seaborn, Matplotlib
- Requests, Dotenv
- Jupyter Notebook

## 🚫 Notes

- The `.env` and `API.ipynb` are excluded from Git for security and simplicity.
- Data was retrieved using a custom Python script from the [ESIOS API](https://api.esios.ree.es/).

## 👤 Author

**Juan Manuel Cano** – Data Scientist  
[LinkedIn](https://linkedin.com/in/juacanom) • [Portfolio](https://github.com/JuanmaCM7)


