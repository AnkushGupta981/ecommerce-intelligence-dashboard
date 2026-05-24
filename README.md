## Data Integration & Master Table Creation

Built a unified order-level analytical dataset by integrating multiple relational e-commerce tables from the Olist dataset.

### Key Work Completed

* Loaded and inspected all raw datasets
* Understood table relationships and data grain
* Identified duplication risks during joins
* Aggregated transactional tables before merging
* Created a clean master analytics table with:

  * customer information
  * payment summary
  * review scores
  * order-level product metrics
  * seller information
  * product category insights

### Important Concepts Applied

* Relational data modeling
* GroupBy aggregation
* Safe joins and merge strategies
* One-to-many relationship handling
* Prevention of row multiplication
* Order-level analytical dataset creation

### Output

Created:
`master_ecommerce_dataset.csv`

Final dataset preserves:
`1 row = 1 order`
for safe EDA and future machine learning workflows.
