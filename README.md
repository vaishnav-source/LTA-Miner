# ***The Spirits Connection: Discovering Liquor Pairing Trends***
>Market Basket Analysis using Association Rule Mining
 
**[🔗 Live Demo](https://lta-miner-arm-and-mba-in-ml-1.onrender.com)**
 
| Home | Recommendations |
| :---: | :---: |
| ![Home](Home.png) | ![Recommendations](Recom.png) |
 
## 📌 Overview
 
This project analyzes customer purchasing patterns in a liquor retail environment using Market Basket Analysis (MBA) and Association Rule Mining.
A small synthetic dataset of 500 liquor-related transactions (whisky, rum, vodka, wine, mixers, snacks, etc.) was prepared to support pattern discovery.
 
### Using the Apriori algorithm, the project uncovers:
 
* Frequently purchased liquor combinations
* Popular liquor–mixer pairings
* Cross-selling opportunities with snacks
* Hidden relationships useful for marketing and store optimization
 
### The insights help retailers:
 
* Improve product placement
* Create promotional combo offers
* Enhance customer experience with smart recommendations
* Support data-driven decision-making
 
## 🧹 Data Preparation
 
>To ensure accurate results, the dataset underwent multiple preprocessing steps:
 
* Data cleaning
* Standardizing transaction formats
* Grouping similar items
* Structuring data for Association Rule Mining
 
Since the data is synthetic, the patterns demonstrate the method rather than real customer behaviour.
 
## 🧠 Techniques Used
 
* Market Basket Analysis (MBA)
* Association Rule Mining
* Apriori Algorithm (minimum support 0.001, confidence 0.05, lift 1.0)
* Frequent Itemset Mining
* Data Preprocessing & Transaction Formatting
 
### 🔍 Key Results
 
* Identified liquor–mixer combinations
* Found snack items bought with specific drinks
* Insights useful for combo-offer creation and recommendation systems
* Demonstrated how pattern mining works on small datasets
 
### 📂 Project Structure
 
```
📦 LTA_Miner_ARM_and_MBA_in_ML/
│
├── 📂 data/
│   └── 📄 liquor_transactions_separated.csv
│
├── 📂 liquor_miner/
│   ├── 📂 rules/
│   │   ├── 📄 __init__.py
│   │   └── 📄 routes.py
│   │
│   ├── 📂 templates/
│   │   ├── 🧩 base.html
│   │   ├── 🏠 home.html
│   │   ├── ⭐ recommend.html
│   │   ├── 🥂 combo_offers.html
│   │   ├── 📋 rules.html
│   │   ├── 📊 result.html
│   │   └── ℹ️ about.html
│   │
│   ├── 📄 __init__.py
│   └── 📄 analysis.py
│
├── 📄 requirements.txt
└── ▶️ run.py
```
 
### 🚀 How to Run
 
```bash
git clone https://github.com/vaishnav-source/LTA_Miner_ARM_and_MBA_in_ML.git
cd LTA_Miner_ARM_and_MBA_in_ML
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python run.py
```
 
Then open `http://127.0.0.1:5000`.
 
### 📦 Technologies Used
 
* Python
* Flask
* Pandas
* NumPy
* apyori (Apriori)
* Gunicorn
 
## 📝 Conclusion
 
This project demonstrates how Market Basket Analysis can be applied to liquor retail. Using data-driven techniques, retailers can plan inventory, spot buying patterns, and create promotional bundles.
 