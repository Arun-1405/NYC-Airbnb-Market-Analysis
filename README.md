# NYC Airbnb Market Analysis (2019)

![NYC Skyline](nyc.jpg)

Exploratory data analysis combining three file formats (**CSV**, **XLSX**, and **TSV**) to summarize 2019 New York City Airbnb listings using `pandas` and `numpy`.

## Key Findings
- **Listings analyzed:** `25,209` rows across all three source files
- **Review date range:** `2019-01-01` to `2019-07-09`
- **Room type breakdown (after case normalization):** `13,266` entire home/apt, `11,356` private room, `587` shared room
- **Average nightly price:** `$141.78`

## Data Sources
- `data/airbnb_price.csv` (`listing_id`, `price`, `nbhood_full`)
- `data/airbnb_room_type.xlsx` (`listing_id`, `description`, `room_type`)
- `data/airbnb_last_review.tsv` (`listing_id`, `host_name`, `last_review`)

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/Arun-1405/nyc-airbnb-market-analysis.git](https://github.com/Arun-1405/nyc-airbnb-market-analysis.git)
   cd nyc-airbnb-market-analysis
