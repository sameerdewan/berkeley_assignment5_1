# Coupon Acceptance Analysis Project

## Summary of Findings

This project analyzes customer acceptance patterns for in-vehicle coupon distribution using data from the UCI Machine Learning Repository. The analysis examines 12,684 survey responses to understand what factors drive coupon acceptance across five types of establishments.

### Key Findings:

#### Overall Performance
- **Overall acceptance rate: 56.84%** across all coupon types
- Significant variation by coupon type, ranging from 41% to 73.5%

#### Coupon Type Rankings (by acceptance rate):
1. **Carry out & Take away: 73.5%** - Convenience is king
2. **Restaurant(<$20): 70.7%** - Value proposition resonates
3. **Coffee House: 49.9%** - Time-sensitive, habit-driven
4. **Restaurant($20-50): 44.1%** - Income-dependent
5. **Bar: 41.0%** - Highly context-dependent

### Major Insights:

#### 🎯 Primary Success Factors:
- **Existing habits are the strongest predictor**: Regular customers show 2x higher acceptance
- **Context matters**: Passenger type, time of day, and destination significantly impact acceptance
- **Price sensitivity**: Lower-priced offers have ~30% higher acceptance than expensive ones

#### 📊 Specific Discoveries:

**Bar Coupons:**
- Frequent visitors (>3x/month) show 76% acceptance vs 37% for infrequent visitors
- Presence of children reduces acceptance from 71% to 33%
- Young adults (<30) are prime targets

**Coffee House Coupons:**
- Regular coffee drinkers show 66% acceptance vs 35% for occasional drinkers
- Morning hours (10AM) optimal with 64% acceptance for flexible schedules
- Young professionals (21-30) are key demographic

### Business Recommendations:

1. **Implement Smart Targeting**:
   - Match coupon type to time of day (coffee→morning, bars→evening)
   - Consider passenger context (no bar coupons with kids present)
   - Focus on existing customers of each venue type

2. **Expected ROI Improvements**:
   - Bar coupons: Increase from 41% to 71% with proper targeting
   - Coffee coupons: Increase from 50% to 67% with morning/regular customer focus
   - Overall acceptance: Potential increase from 57% to 65-70%

3. **Strategic Approach**:
   - Broadly distribute high-performing coupons (carry out, cheap restaurants)
   - Reserve targeted distribution for context-sensitive offers (bars, expensive restaurants)
   - Prioritize convenience and value messaging

### Technical Approach:
- Analyzed 12,684 survey responses with 25 features
- Utilized pandas for data manipulation and statistical analysis
- Created visualizations with matplotlib and seaborn
- Performed segmentation analysis across all five coupon types
- Examined driving scenarios including destination, time, weather, and passengers

## Files in Repository

- **`prompt.ipynb`**: Main Jupyter notebook with complete analysis
- **`data/coupons.csv`**: Original dataset from UCI ML Repository
- **`README.md`**: This summary document
- **`images/`**: Directory containing instructional images

## Link to Analysis

📓 **[View the Complete Analysis in Jupyter Notebook](solution.ipynb)**

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn

## How to Run

1. Clone this repository
2. Install required packages: `pip install pandas numpy matplotlib seaborn`
3. Open `prompt.ipynb` in Jupyter Notebook or JupyterLab
4. Run all cells to reproduce the analysis

## Author
Analysis completed for Berkeley Assignment 5.1

## Data Source
UCI Machine Learning Repository - In-vehicle coupon recommendation dataset collected via Amazon Mechanical Turk survey.