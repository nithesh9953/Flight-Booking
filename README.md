# Flight-Booking
✈️ Flight Ticket Price Prediction Model

An end-to-end Machine Learning regression project that predicts dynamic airline ticket prices across major Indian carriers based on flight route, timing, class, duration, and days left before departure.

📊 Dataset Overview

• Total Records: 300,153 flight bookings
• Features Analyzed: 11 attributes including airline (SpiceJet, AirAsia, Vistara, etc.), flight, source_city, destination_city, departure_time, arrival_time, class (Economy/Business), duration, and days_left.
• Target Variable: price (Ticket price in INR)

🛠️ Methodology & Preprocessing

1. Data Cleaning: Removed redundant index columns (Unnamed: 0) and verified zero missing or duplicate records across all 300k+ entries.
2. Multicollinearity Check (VIF): Calculated Variance Inflation Factor across features and removed stops (VIF = 1.30) to reduce feature redundancy while maintaining clean VIF scores (< 1.06) across remaining predictors.
3. Feature Encoding & Scaling: Applied LabelEncoder to categorical columns and standardized numerical inputs using StandardScaler after an 80/20 train-test split (random_state=42).

📈 Model Performance Comparison


Model	R² Score	MAE (₹)	MAPE	RMSE (₹)
Linear Regression
	0.8978	4,464.13	34.59%	7,259.24
Decision Tree Regressor
	0.9825	908.59	6.09%	3,003.46
Random Forest Regressor
	0.9893	875.20	5.85%	2,343.97

📈 Model Performance ComparisonExport to Sheets

💡 Key Insights & Takeaways

• Non-Linear Pricing Dynamics: Tree-based ensemble models (Random Forest at 98.93% R²) dramatically outperformed Linear Regression (89.78% R²), reducing Mean Absolute Error from ₹4,464 down to ₹875.
• Primary Price Drivers: Ticket class (Economy vs. Business) and days_left before departure exert the strongest non-linear impact on fare surges.

🧰 Tech Stack

• Language: Python 3
• Libraries: Pandas, NumPy, Scikit-learn, Statsmodels, Matplotlib, Seaborn
• Environment: Google Colab / Jupyter Notebook
