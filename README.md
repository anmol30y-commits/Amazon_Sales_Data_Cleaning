# Amazon E-Commerce Data Cleaning & Preparation

## 📋 Project Overview

This Jupyter notebook demonstrates essential **Data Analyst** skills in transforming raw, messy Amazon sales data into a clean, analysis-ready dataset. The project showcases data cleaning, preparation, and optimization techniques that are fundamental to real-world data analysis workflows. By ensuring both **data quality** and **computational efficiency**, this dataset is ready for business intelligence, visualization, and statistical analysis.

## 🎯 Project Goals

- **Data Quality**: Clean and validate data for accurate business insights
- **Analysis Readiness**: Prepare data for visualization and statistical analysis
- **Efficiency**: Optimize dataset for faster analysis and reduced resource usage
- **Business Understanding**: Apply domain knowledge in data preparation decisions

## 📊 Dataset Information

**Source**: Amazon Sale Report (CSV format)
- **Total Records**: 128,975 entries
- **Total Columns**: 24 columns (initially)
- **Data Period**: April 2022 - May 2022
- **Domain**: E-commerce sales transactions

### Original Dataset Columns
- Order ID, Date, Status, Fulfilment
- Sales Channel, ship-service-level
- Style, SKU, Category, Size, ASIN
- Courier Status, Qty, currency, Amount
- Ship-city, ship-state, ship-postal-code, ship-country
- promotion-ids, B2B, fulfilled-by

## 🛠️ Data Cleaning & Preparation Workflow

### 1. Data Loading
```python
df1 = pd.read_csv("Amazon Sale Report.csv", low_memory=False)
Amazon_Sales = df1.copy()  # Work with a copy to preserve original data
```

### 2. Data Type Optimization

**Strategy**: Convert object columns to categorical dtype where appropriate to reduce memory usage and improve performance.

#### Optimization Criteria
- **Low Cardinality (≤20 unique values)**: Convert to category
- **Moderate Cardinality (50-100 unique values)**: Consider trade-offs
- **High Cardinality (>100 unique values)**: Keep as object

#### Columns Optimized to Category
- Status (order status)
- Fulfilment
- Sales Channel
- ship-service-level
- Category (product category)
- Size
- Courier Status
- currency
- ship-country
- ship-state (69 unique values - border case)
- fulfilled-by

#### Memory Impact
- **Before Optimization**: ~22.8 MB
- **After Optimization**: ~11.3 MB
- **Memory Reduction**: ~50% savings

### 3. Custom Automation Function

Created a reusable function to automate repetitive cleaning tasks:

```python
def optimize_categories(df, threshold=20):
    """
    Automatically converts appropriate columns to category dtype for better performance.
    
    Parameters:
    - df: DataFrame to optimize
    - threshold: Maximum unique values for conversion (default: 20)
    
    Returns:
    - List of converted column names
    """
```

**Why this matters**: Shows ability to write efficient, reusable code rather than manual repetition - a key skill for scalable data analysis workflows.

### 4. Date Type Conversion

```python
Amazon_Sales['Date'] = pd.to_datetime(Amazon_Sales['Date'], 
                                      format='%m-%d-%y', 
                                      errors='coerce')
```
- Enables time-series analysis
- Supports date-based filtering and grouping
- Facilitates trend analysis

### 5. Missing Value Handling

#### Strategic Approach to Null Values

**Currency Column**
- **Issue**: Missing values in currency field
- **Solution**: Filled with 'INR' (India-based dataset)
- **Rationale**: All existing values are 'INR', safe assumption

**Amount Column**
- **Cancelled Orders**: Set Amount = 0 (no transaction occurred)
- **Other Missing Values**: Filled with median value
- **Rationale**: Preserves data distribution while handling nulls logically

**ship-country Column**
- **Solution**: Filled with 'IN' (India)
- **Rationale**: Single country dataset

**Courier Status**
- **Approach**: Retained NaN values
- **Rationale**: Missing status is meaningful information; imputation would create false data

**ship-city, ship-state, ship-postal-code**
- **Approach**: Minor missing values retained
- **Rationale**: Genuine data gaps; to be handled during analysis phase

### 6. Data Cleaning

**Dropped Columns**
- `index`: Redundant (duplicate of DataFrame index)
- `Unnamed: 22`: Contains no useful information

**Final Dataset**: 22 meaningful columns

## 📈 Results & Achievements

### Memory Optimization
- ✅ **50% memory reduction** (22.8 MB → 11.3 MB)
- ✅ Improved query performance for categorical operations
- ✅ Faster groupby and filtering operations

### Data Quality
- ✅ All dates properly formatted as datetime objects
- ✅ Logical null value handling (no fake data created)
- ✅ Consistent data types across columns
- ✅ Removed redundant/useless columns

### Business Value
- ✅ Dataset ready for Power BI visualization
- ✅ Optimized for MySQL database queries
- ✅ Suitable for statistical analysis and ML workflows
- ✅ Reduced storage and processing costs

## 🔍 Key Insights from Data Profiling

### Order Status Distribution (with Missing Amounts)
- Cancelled: 7,566 orders
- Shipped: 208 orders
- Shipped - Delivered to Buyer: 8 orders
- Other statuses: <10 orders each

### Data Quality Metrics
- **Order ID**: 0 null values (100% complete)
- **Date**: 0 null values (100% complete)
- **Courier Status**: 6,872 null values (handled appropriately)
- **Currency**: 7,795 null values → Imputed
- **Amount**: 7,795 null values → Imputed with business logic

### Cardinality Analysis
- **SKU**: High cardinality (unique per product variant)
- **Style**: 1,377 unique values
- **ASIN**: Product-level unique identifiers
- **ship-state**: 69 unique states/territories
- **ship-city**: High cardinality (kept as object)

## 🚀 Usage & Applications

This cleaned dataset is ready for:

1. **Exploratory Data Analysis (EDA)**
   - Sales trends over time
   - Product category performance
   - Geographic distribution analysis
   - Fulfillment efficiency metrics

2. **Business Intelligence Dashboards**
   - Power BI visualizations
   - Tableau reports
   - Excel pivot tables and charts

3. **Statistical Analysis**
   - Hypothesis testing
   - Correlation analysis
   - Performance metrics calculation
   - A/B testing preparation

4. **Database Integration**
   - MySQL queries and reporting
   - Data warehouse loading
   - Business reporting systems

## 💡 Best Practices Demonstrated

1. **Data Preservation**: Working with copies to prevent accidental modifications
2. **Memory Efficiency**: Strategic dtype optimization based on cardinality
3. **Null Value Handling**: Context-aware imputation strategies
4. **Code Reusability**: Custom functions for common operations
5. **Documentation**: Clear comments explaining each step
6. **Data Validation**: Checking null counts and data types throughout

## 📚 Libraries Used

- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization (imported but not heavily used in this cleaning phase)

## 🎓 Data Analyst Skills Showcased

- **Data Cleaning**: Handling messy real-world data
- **Data Preparation**: Making data analysis-ready
- **Missing Data Handling**: Strategic imputation and business logic
- **Data Type Management**: Optimizing for analysis performance
- **Python/Pandas Proficiency**: Efficient data manipulation
- **Attention to Detail**: Thorough data quality checks
- **Business Acumen**: Domain-aware decision making
- **Documentation**: Clear, reproducible workflows

## 📝 Notes

- This notebook focuses specifically on data cleaning and preparation rather than analysis or visualization
- The cleaned dataset serves as input for separate Power BI dashboards and SQL analysis projects
- All transformations are reproducible and well-documented
- The approach demonstrates real-world data analyst workflows and best practices

## 🔄 Next Steps

After this data preparation phase, the dataset will be used for:
- **Power BI dashboards** with interactive visualizations and KPIs
- **SQL analysis** demonstrating JOINs, GROUP BY, and window functions
- **Statistical analysis** for business insights and recommendations
- **Ad-hoc reporting** for business stakeholders

---

**Author's Note**: This notebook demonstrates the critical data preparation phase that every Data Analyst must master - transforming raw, messy data into a clean, analysis-ready format. The focus on both data quality and efficiency ensures accurate business insights and smooth workflows for visualization and reporting. This project is part of a larger portfolio showcasing end-to-end data analyst capabilities including SQL querying and Power BI visualization.
