# Dashboard User Guide

## Overview
The LendingClub Loan Default Risk Intelligence Dashboard is a professional, interactive web application built with Dash and Plotly. It provides comprehensive analytics for loan default prediction and borrower risk assessment.

**Access Point**: http://127.0.0.1:8050/

---

## Dashboard Layout

### Header Section
- **Title**: "Loan Default Risk Intelligence System"
- **Subtitle**: "Comprehensive KDD Analysis - Lending Club Dataset"

### Key Performance Indicators (KPIs)
Four metric cards displayed at dashboard top:

| KPI | Value | Description |
|-----|-------|-------------|
| Total Loans | 396,030 | Total records in analysis dataset |
| Default Rate | 19.6% | Percentage of loans that defaulted |
| Avg Interest Rate | 12.44% | Mean interest rate across portfolio |
| Avg Loan Amount | $11,197 | Mean loan principal amount |

---

## Tab 1: Exploratory Analysis

### Purpose
Understand default patterns across borrower characteristics and loan features.

### Visualizations

**1. Default Rate by Loan Grade (Bar Chart)**
- X-axis: Loan grade (A through G)
- Y-axis: Default rate (0-100%)
- Color gradient: Red/Yellow/Green scale
- Insight: Clear monotonic increase in default with lower grades
- Grade A: 6.3%, Grade G: 47.8%

**2. Loan Purpose Distribution (Horizontal Bar)**
- Shows loan purposes ranked by default risk
- Top risk: Small business (29.5%)
- Lowest risk: Wedding (12.1%)
- Action: Adjust pricing/approval criteria by purpose

**3. Feature Distribution Analysis**
- **Selector**: Dropdown menu with options
  - Loan Amount
  - Interest Rate
  - DTI Ratio
  - Annual Income
- **Chart Type**: Histogram with status overlay (Fully Paid vs Charged Off)
- **Interaction**: Select feature to update chart in real-time

**4. Feature Correlation Heatmap**
- **Layout**: Lower triangular correlation matrix
- **Colors**: Blue (negative) to Red (positive)
- **Key Findings**:
  - Loan amount & installment: 0.95 (highly correlated)
  - Pub_rec_bankruptcies & total_acc: 0.70 (moderate)
  - Interest rate & default: 0.25 (weak positive)

---

## Tab 2: Borrower Segments

### Purpose
Analyze customer segments and risk-based clustering.

### Section 1: Cluster Profile Cards
- **Card Count**: 2 clusters displayed
- **Information per Card**:
  - Cluster label (risk category)
  - Cluster ID number
  - Number of borrowers
  - Default rate percentage
  - Average interest rate
  - Average DTI
  - Average loan amount

### Section 2: PCA Visualization
- **Chart**: Scatter plot of first two principal components
- **X-axis**: PC1 (explains ~60% variance)
- **Y-axis**: PC2 (explains ~20% variance)
- **Color**: Cluster assignment (viridis colormap)
- **Marker Size**: Fixed for uniform representation
- **Interpretation**: Clusters separated in feature space

### Section 3: Cluster Characteristics
- **Chart Type**: Grouped bar chart
- **Metrics Compared**:
  - Average interest rate
  - Average DTI
  - Average loan amount
- **Groups**: One group per cluster
- **Use Case**: Compare risk profiles across segments

### Section 4: Radar Chart Comparison
- **Selector**: Multi-select dropdown
  - Choose 2+ clusters to compare
- **Metrics**: Interest rate, DTI, annual income, revolving utilization
- **Normalization**: Values scaled to 0-1 range
- **Interpretation**: Visual comparison of cluster profiles

---

## Tab 3: Model Performance

### Purpose
Evaluate and compare three machine learning models.

### Section 1: Model Selection
- **Radio Button Options**:
  - Logistic Regression (baseline)
  - Random Forest (ensemble)
  - XGBoost (boosted trees) - **Recommended**
- **Default Selection**: XGBoost

### Section 2: Individual Model Evaluation
Three visualizations update based on selection:

**1. ROC Curve (Left Panel)**
- **Axes**: False Positive Rate vs True Positive Rate
- **Key Metric**: Area Under Curve (AUC)
- **Color**: Blue line for current model
- **Reference**: Diagonal gray dashed line (random classifier = 0.5 AUC)
- **Interpretation**: Curves toward top-left = better model

**2. Confusion Matrix (Right Panel)**
- **Layout**: 2x2 heatmap
- **Values**: Counts with percentage labels
- **Rows**: Actual class (No Default vs Default)
- **Columns**: Predicted class
- **Color Scale**: Blues (higher counts = darker)
- **Key Metrics**: TN, FP, FN, TP

**3. Metrics Table (Bottom Left)**
- **Columns**: Metric Name, Score (0-1 scale)
- **Metrics Displayed**:
  - Accuracy: Overall correctness
  - Precision: Of predicted defaults, how many actually defaulted
  - Recall: Of actual defaults, how many were caught
  - F1-Score: Harmonic mean of precision & recall
  - AUC-ROC: Discrimination ability

### Section 3: ROC Comparison (Bottom Right)
- **Toggle Button**: "Toggle All ROC Curves"
- **Click Once**: Shows single model (XGBoost)
- **Click Again**: Overlays all three models
- **Colors**: Blue (LR), Green (RF), Red (XGBoost)
- **Use Case**: Visual comparison of model performance

---

## Tab 4: Feature Importance (SHAP)

### Purpose
Understand how individual features influence default predictions.

### Section 1: SHAP Feature Importance
- **Chart Type**: Horizontal bar chart
- **X-axis**: Mean absolute SHAP value (0-1.0)
- **Y-axis**: Features (ranked by importance)
- **Interpretation**: Longer bars = stronger influence on predictions
- **Top Features**: State encodings (geographic location)

### Section 2: SHAP Dependence Plot
- **Feature Selector**: Dropdown menu
  - Choose any of top 15 features
- **Chart Type**: Scatter plot
  - X-axis: Feature value
  - Y-axis: SHAP value
  - Color: Feature value gradient (blue to red)
- **Interpretation**:
  - High SHAP values (positive) = pushes prediction toward default
  - Low SHAP values (negative) = pushes prediction away from default

### Section 3: Interpretation Guide
- **Format**: Alert card with bullet points
- **Content**:
  - Blue = increases default probability
  - Red = decreases default probability
  - Magnitude = strength of influence
  - Dependence = feature value interaction

---

## Tab 5: Pattern Discovery

### Purpose
Identify association rules and frequent patterns in borrower attributes.

### Section 1: Lift Threshold Filter
- **Slider**: Range 1.0 to 3.0
- **Default Value**: 1.2
- **Definition**: Lift > 1 indicates positive association
- **Use**: Adjust to show only strongest rules

### Section 2: Association Rules Scatter Plot
- **X-axis**: Support (0-0.5)
  - Fraction of records matching rule
- **Y-axis**: Confidence (0-1.0)
  - Probability of consequent given antecedent
- **Bubble Size**: Proportional to Lift
- **Bubble Color**: Gradient by lift value
- **Interaction**: Hover to see full rule details

### Section 3: Association Rules Table
- **Default Display**: 10 rows per page
- **Columns**:
  - Antecedents: "If" condition
  - Consequents: "Then" outcome
  - Support: Frequency in dataset
  - Confidence: Conditional probability
  - Lift: Ratio vs random expectation
- **Highlighting**: Rows with Lift > 1.5 highlighted in yellow
- **Sortable**: Click column headers
- **Pagination**: Navigate through all rules

---

## Interpretation Guide

### How to Read the Dashboard

1. **Start with KPIs**: Understand overall portfolio metrics
2. **Explore Patterns**: Use Exploratory Analysis tab
3. **Understand Segments**: Review Borrower Segments
4. **Evaluate Models**: Check Model Performance tab
5. **Gain Insights**: Review SHAP explanations
6. **Discover Rules**: Analyze Pattern Discovery

### Common Questions & Answers

**Q: Which model should we use?**
A: XGBoost (AUC=0.888) offers best performance with good balance between precision (50.6%) and recall (75.8%).

**Q: What determines default risk?**
A: Geographic location (state) is dominant, followed by loan grade and borrower income. See Feature Importance tab.

**Q: Which borrower segments have highest risk?**
A: See Borrower Segments tab for cluster profiles. Higher default rates in lower credit grades.

**Q: What patterns predict defaults?**
A: See Pattern Discovery tab. High DTI + high-risk grade shows 2.47x higher default likelihood.

**Q: How do I interpret SHAP values?**
A: Positive values increase default probability, negative decrease it. See Feature Importance tab for details.

---

## Technical Notes

### Performance
- **Data Size**: 396,030 records (downsampled for SHAP to 2,000)
- **Update Speed**: Immediate for most callbacks (<1 second)
- **Browser Compatibility**: Chrome, Firefox, Safari, Edge (all modern versions)

### Refresh & Persistence
- **Data Refresh**: Dashboard uses in-memory data from notebook
- **Session Persistence**: All selections preserved during session
- **State Reset**: Refresh browser to reset all selections

### Troubleshooting

**Issue**: Dashboard not loading
- Solution: Check that Flask server is running (see terminal output)
- Port 8050 must be available (not in use by other applications)

**Issue**: Charts showing blank
- Solution: Scroll down - charts may be below fold
- Check browser console (F12) for errors

**Issue**: Dropdown selections not working
- Solution: Ensure all stages of notebook executed successfully
- Check notebook kernel is active

---

## Advanced Features

### Real-Time Filtering
- All dropdowns and sliders update visualizations in real-time
- No page reload required
- Instant feedback for exploratory analysis

### Multi-Selection
- Borrower Segments radar chart supports comparing multiple clusters
- Hold Ctrl (or Cmd) to select multiple options

### Data Export
- Hover over charts for tooltip with values
- Right-click chart → "Download plot as png"
- Table data can be copied (select and paste into Excel)

### Responsive Design
- Dashboard adapts to screen size
- Mobile-friendly layout (single column on small screens)
- Zoom-compatible (Ctrl +/- to adjust)

---

## Contact & Support

For questions or issues with the dashboard:
1. Check PROJECT_SUMMARY.md for technical details
2. Review notebook cells for data processing logic
3. Examine callback functions for visualization rules

**Last Updated**: April 4, 2026
