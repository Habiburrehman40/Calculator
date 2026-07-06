Got it 👍 Here’s the English version of the README for your GitHub repo. Just copy-paste this as `README.md`:
# Sleeping-ML 🐨💤

A Machine Learning project to analyze and predict animal sleep patterns based on biological and environmental features.

### **Project Overview**
This project uses the `sleep_dataset.csv` to explore how factors like body weight, brain weight, lifespan, and predation risk affect an animal's total sleep time.  
Multiple regression models were trained and compared to find the best predictor of sleep behavior.

**Research Question:** Does body size + brain size correlate with sleep duration? Let’s find out with ML.

### **Dataset Features**
| Feature | Description |
| --- | --- |
| body_weight | Body weight in kg |
| brain_weight | Brain weight in grams |
| max_life_span | Maximum life span in years |
| gestation_time | Gestation time in days |
| predation_index | Predation risk level 1-5 |
| sleep_exposure_index | Sleep exposure level 1-5 |
| danger_index | Danger level 1-5 |
| total_sleep | Total sleep hours per day - Target variable |

### **Models Implemented**
1. **XGBoost Regressor**
2. **Random Forest Regressor** 
3. **Gradient Boosting Regressor**
4. **Decision Tree Regressor**
5. **Linear Regression**

**Libraries used:** `pandas`, `numpy`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`

### **Evaluation Metrics**
- Mean Absolute Error `MAE`
- Mean Squared Error `MSE`
- R² Score `r2_score`

### **How to Run**
1. Clone the repository:
```bash
git clone https://github.com/Habiburrehan40/Sleeping-ML.git
cd Sleeping-ML
2. Install dependencies:
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
3. Open and run the notebook:
jupyter notebook sleeping_ml.ipynb
### *Results*
All models are trained and compared in the notebook. Check `sleeping_ml.ipynb` for performance metrics, plots, and insights.

### *Author*
*Habib-ur-Rehman*  
ML Engineer | AI Automation Enthusiast  
[GitHub](https://github.com/Habiburrehman40)

### *Future Work*
- [ ] Feature engineering on risk indices
- [ ] Hyperparameter tuning with GridSearchCV
- [ ] Deploy as Streamlit web app for live predictions

**Tip for recruiters:** Add 1-2 plots from your notebook under a `## Visualizations` section. Recruiters love seeing EDA graphs.

Want me to add a "Key Findings" section if you tell me which model performed best and the R² score?
