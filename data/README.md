# Data Directory

## 📊 Dataset Information

This folder contains the Amazon sales data used for data cleaning and preparation analysis.

### Original Dataset

- **Source**: Amazon Sale Report (April 2022 - May 2022)
- **Total Records**: 128,975 rows
- **Columns**: 24 columns
- **File Size**: ~66 MB
- **Format**: CSV (Comma-separated values)

### Dataset in This Repository

Due to **GitHub's file size limitations** (files over 50 MB are not recommended for standard uploads), the dataset has been truncated for demonstration purposes.

**Included File**: `sample_amazon_sales_5000.csv`
- **Records**: 5,000 rows (sampled from the original 128,975 rows)
- **Columns**: 24 columns (all original columns preserved)
- **File Size**: ~2.8 MB
- **Format**: CSV

### Important Notes

✅ **The sample dataset maintains the same structure and data quality issues as the original dataset.**

✅ **All data cleaning techniques, transformations, and code demonstrated in the Jupyter notebook work identically on both the full dataset and this sample.**

✅ **The sample is representative of the original data and effectively showcases the data analyst skills and methodologies applied.**

### Data Schema

The dataset contains the following columns:

1. `Order ID` - Unique identifier for each order
2. `Date` - Order date (format: MM-DD-YY)
3. `Status` - Order status (Cancelled, Shipped, Delivered, etc.)
4. `Fulfilment` - Fulfilment type (Merchant, Amazon)
5. `Sales Channel` - Sales platform
6. `ship-service-level` - Shipping service level
7. `Style` - Product style code
8. `SKU` - Stock Keeping Unit
9. `Category` - Product category
10. `Size` - Product size
11. `ASIN` - Amazon Standard Identification Number
12. `Courier Status` - Delivery status
13. `Qty` - Quantity ordered
14. `currency` - Transaction currency
15. `Amount` - Transaction amount
16. `ship-city` - Shipping city
17. `ship-state` - Shipping state
18. `ship-postal-code` - Shipping postal code
19. `ship-country` - Shipping country
20. `promotion-ids` - Applied promotion identifiers
21. `B2B` - Business-to-Business flag
22. `fulfilled-by` - Fulfilment provider
23. Additional metadata columns

### Using the Full Dataset

If you want to run the analysis on the complete original dataset (128,975 rows):

1. Download or obtain the full `Amazon Sale Report.csv` file
2. Place it in this `data/` directory
3. Update the file path in the Jupyter notebook if needed
4. Run the notebook - all cleaning operations will work identically

### Data Quality

The dataset contains real-world data quality issues that are addressed in the cleaning notebook:
- Missing values in multiple columns
- Inconsistent data types
- Redundant columns
- Date format requiring conversion
- High cardinality columns requiring optimization

These issues are preserved in the sample dataset to demonstrate authentic data cleaning workflows.

---

**Note**: The full dataset was worked on during the original analysis. This sample provides a GitHub-friendly version for portfolio demonstration while maintaining the integrity of the data cleaning methodology.
