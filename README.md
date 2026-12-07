# Filtering a car table with pandas

The original car table has 428 rows. Filtering for European **or** Asian origin returns 281 of them. Asking whether a single origin equals both strings returns zero. The [notebook](DS-2_Cars_dataset.ipynb) keeps both filters so their outputs can be compared.

Run the cells from the repository directory with pandas installed. The default input is [six fictional cars](example_cars.csv) covering all three regions, a missing cylinder count and the weight cutoff. Four of the six satisfy the origin filter. To repeat the larger run, set `CARS_CSV` to your own copy of the source table. The required columns are `Make`, `Origin`, `Weight`, `Cylinders` and `MPG_City`.

The final cell adds a scenario column with three more city MPG and keeps the recorded value alongside it. The [2021 notebook with its saved outputs](https://github.com/VEDANT1602/data-science-Project-2/blob/866019b76/DS-2_Cars_dataset.ipynb) preserves the earlier exercise.
