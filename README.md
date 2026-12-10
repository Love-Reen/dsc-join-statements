# SQL JOINs: Worked Examples

Runnable examples of combining tables with SQL `JOIN`s, using a model-car retailer database (`data.sqlite`) queried from Python with `sqlite3` and pandas.

![schema](images/Database-Schema.png)

| Example | Technique | Result |
|---|---|---|
| Order lines with product details | `JOIN … ON a.key = b.key` | 14 columns from 2 tables |
| Same, more concisely | `JOIN … USING(productCode)` | identical result |
| Same, with short table names | Table aliases (`orderdetails AS od`) | identical result |
| Products that have never been ordered | `LEFT JOIN` + `IS NULL` | 2,997 rows; **1 product never ordered** (1985 Toyota Supra) |
| Customers with their sales rep | Join on a **foreign key** (`salesRepEmployeeNumber = employeeNumber`) | 100 customer–rep rows |

**Key ideas:**
- An inner `JOIN` keeps only matching rows, while a `LEFT JOIN` keeps every row from the left table.
- `USING` works only when the key has the same name in both tables.
- Joining on a non-unique foreign key repeats the parent row for each match.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Flatiron School / Moringa School SQL lesson, with all code-along exercises completed.*
