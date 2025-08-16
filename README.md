# Bank Customer Churn Analysis

## 📊 Project Overview

This project provides a comprehensive analysis of bank customer churn patterns using real-world banking data. The analysis helps identify factors that contribute to customer attrition and provides insights for developing retention strategies.

## 🎯 Objectives

- Analyze customer churn patterns in banking sector
- Identify key factors influencing customer retention
- Develop predictive insights for customer behavior
- Provide actionable recommendations for reducing churn

## 📁 Project Structure

```
Bank Customer Churn Analysis/
├── 📊 Data Files
│   ├── Bank_Churn.csv              # Main dataset with 10,002 customer records
│   ├── CustomerInfo.csv            # Customer identification data
│   ├── ActiveCustomer.xlsx         # Reference data for active customers
│   ├── ExitCustomer.xlsx           # Reference data for exited customers
│   ├── CreditCard.xlsx             # Credit card related reference data
│   ├── Gender.xlsx                 # Gender reference data
│   └── Geography.xlsx              # Geographic reference data
├── 📈 Analysis Files
│   ├── Customer Churn Analysis in Bank.pbix    # Power BI dashboard
│   └── Customer Churn Analysis in Bank.pdf     # Analysis report
└── 📖 README.md                    # This file
```

## 📋 Dataset Description

### Main Dataset: `Bank_Churn.csv`
Contains 10,002 customer records with the following features:

| Column | Description | Data Type |
|--------|-------------|-----------|
| RowNumber | Sequential row identifier | Integer |
| CustomerId | Unique customer identifier | Integer |
| CreditScore | Customer's credit score (300-850) | Integer |
| GeographyID | Geographic location identifier | Integer |
| GenderID | Gender identifier | Integer |
| Age | Customer age | Integer |
| Tenure | Number of years with the bank | Integer |
| Balance | Account balance | Float |
| NumOfProducts | Number of bank products used | Integer |
| HasCrCard | Credit card ownership (0/1) | Binary |
| IsActiveMember | Active membership status (0/1) | Binary |
| EstimatedSalary | Estimated annual salary | Float |
| Exited | Churn status (0=Retained, 1=Churned) | Binary |
| Bank DOJ | Date of joining the bank | Date |

### Reference Datasets
- **CustomerInfo.csv**: Customer surnames and IDs
- **ActiveCustomer.xlsx**: Active customer reference data
- **ExitCustomer.xlsx**: Exited customer reference data
- **CreditCard.xlsx**: Credit card related reference data
- **Gender.xlsx**: Gender mapping reference data
- **Geography.xlsx**: Geographic location mapping data

## 🔍 Key Insights

### Customer Demographics
- **Dataset Size**: 10,002 customers
- **Age Range**: 18-92 years
- **Geographic Distribution**: Multiple regions covered
- **Gender Distribution**: Balanced representation

### Churn Analysis Factors
1. **Credit Score Impact**: Correlation between credit scores and churn rates
2. **Age Patterns**: Age-related churn behavior analysis
3. **Tenure Effect**: Relationship between customer tenure and retention
4. **Product Usage**: Impact of number of products on customer loyalty
5. **Geographic Variations**: Regional differences in churn patterns
6. **Salary Correlation**: Relationship between salary and churn probability

## 📊 Analysis Tools

### Power BI Dashboard
- **File**: `Customer Churn Analysis in Bank.pbix`
- **Features**:
  - Interactive visualizations
  - Churn rate analysis by demographics
  - Geographic distribution maps
  - Trend analysis over time
  - Customer segmentation insights

### Analysis Report
- **File**: `Customer Churn Analysis in Bank.pdf`
- **Content**:
  - Detailed statistical analysis
  - Visualization interpretations
  - Key findings and insights
  - Recommendations for business strategy

## 🚀 Getting Started

### Prerequisites
- Microsoft Excel or compatible spreadsheet software
- Power BI Desktop (for dashboard analysis)
- PDF reader (for analysis report)

### Data Exploration
1. Open `Bank_Churn.csv` in your preferred data analysis tool
2. Review the data structure and variable descriptions
3. Explore the reference files for additional context
4. Use the Power BI dashboard for interactive analysis

### Analysis Workflow
1. **Data Understanding**: Review dataset structure and variables
2. **Exploratory Analysis**: Use Power BI dashboard for initial insights
3. **Deep Dive**: Read the PDF report for detailed findings
4. **Action Planning**: Apply insights to develop retention strategies

## 📈 Business Applications

### Customer Retention Strategies
- Identify high-risk customers for proactive outreach
- Develop targeted retention campaigns based on demographics
- Optimize product offerings based on usage patterns
- Implement geographic-specific retention programs

### Risk Management
- Monitor credit score trends for early warning signs
- Track tenure patterns to identify optimal customer lifecycle stages
- Analyze salary correlations for financial stability assessment

### Product Development
- Understand product usage patterns for feature optimization
- Identify cross-selling opportunities based on customer profiles
- Develop personalized banking solutions

## 🔧 Technical Details

### Data Quality
- **Completeness**: High data quality with minimal missing values
- **Consistency**: Standardized data formats across all files
- **Reliability**: Real-world banking data with practical relevance

### Analysis Methodology
- Descriptive statistics and exploratory data analysis
- Correlation analysis for feature relationships
- Geographic and demographic segmentation
- Temporal analysis for trend identification

## 📞 Support

For questions or additional analysis requests:
- Review the Power BI dashboard for interactive exploration
- Consult the PDF report for detailed methodology and findings
- Use the reference datasets for additional context

## 📄 License

This project contains anonymized banking data for educational and analytical purposes. Please ensure compliance with data privacy regulations when using this dataset.

---

**Note**: This analysis provides insights for educational and business intelligence purposes. Always validate findings with domain experts before implementing business strategies.
