## Usage

1. Download the dataset from Kaggle (link above) and place both CSVs in the project root.
2. Open `amazon-products-data-cleaning-feature-engineering.ipynb` in Jupyter.
3. Run all cells top to bottom.

## Known issues / still verifying

- Some cleaning steps originally used `inplace=True` on chained column assignments (e.g. `df1['col'].fillna(..., inplace=True)`), which pandas flags as deprecated (removed in pandas 3.0) and may silently fail to update the DataFrame in some versions. These are being converted to direct assignment (`df1['col'] = df1['col'].fillna(...)`).
- Missing-value counts reported during cleaning have not all been independently re-verified after the `inplace` fixes — treat reported counts as provisional until confirmed with `.isna().sum()` post-fix.
- The `delivery_details` date parser hardcodes the year 2025, which will misdate any delivery estimates that roll into 2026.
- Category assignment uses first-keyword-match logic on product titles, which can misclassify products with ambiguous or multi-category titles.

## Credit

Original dataset and initial cleaning approach by [Ikram Sherazi](https://github.com/Ikram-Ul-Hassan) ([Kaggle](https://www.kaggle.com/ikramshah512)), licensed CC BY-NC 4.0. This repository documents my own work adapting, running, verifying, and correcting that notebook.

## Author

**Abinaya Rajasekara**
- Email: abiraj232001@gmail.com
- GitHub: [@abinaya-232001](https://github.com/abinaya-232001)
- LinkedIn: [Abinaya Rajasekara](https://www.linkedin.com/in/abinaya-rajasekara-4905372a8/)
