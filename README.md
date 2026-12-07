# Harij-Softech-assignment
Assignment
# Dashboard Insights Generation

This project analyses manufacturing dashboard data and generates meaningful business insights by comparing current and previous performance across different combinations of Season, Cell, Country and Supplier.

## Implementation

- Data cleaning and handling missing, invalid and duplicate values.
- User-based selection of four dashboard filters.
- Historical comparison of production, revenue, defect rate, production efficiency and supplier performance.
- Rule-based insight generation to identify improvements, significant changes and potential business concerns.
- Batch processing of all available filter combinations.
- Exporting generated insights to a CSV file.

## Technologies Used

Python, Pandas, NumPy and Jupyter Notebook.

## How to Run

1. Install the required libraries:
   `pip install pandas numpy`
2. Keep the dataset and Jupyter Notebook in the same directory.
3. Run the notebook cells sequentially.
4. Enter the four dashboard filter values when prompted.
5. The batch processing function generates insights for all available combinations and saves them in `generated_insights.csv`.

## Key Assumptions

- Each filter combination should contain one Current and one Previous record.
- Missing values are not imputed to avoid misleading comparisons.
- Significant change thresholds are manually defined and can be adjusted according to business requirements.
- Insights are generated using rule-based logic rather than an LLM to ensure they remain supported by actual data.
