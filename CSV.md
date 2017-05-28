The available options for CSV output are:

**`CSV-BUILDINGS`**

Returns the Xth percentile of the z-values of the ground and roof points within a building polygon. Values are in **cm**. The percentiles are provided as:

```
lifting_options: 
  Building:
    height_roof: percentile-90
    height_floor: percentile-10
```
Output:

| id                                    | roof | floor |
|---------------------------------------|------|-------|
| b31e1feb1-00ba-11e6-b420-2bdcc4ab5d7f | 1248 | 20    |

**`CSV-BUILDINGS-MULTIPLE`**

Returns multiple percentiles of the z-values of the ground and roof points within a building polygon. Values are in **m**.

Output:

| id                                    | ground-0.00 | ground-0.10 | ground-0.20 | ground-0.30 | ground-0.40 | ground-0.50 | roof-0.00 | roof-0.10 | roof-0.25 | roof-0.50 | roof-0.75 | roof-0.90 | roof-0.95 | roof-0.99 |
|---------------------------------------|-------------|-------------|-------------|-------------|-------------|-------------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
| b31bdd44c-00ba-11e6-b420-2bdcc4ab5d7f | -0.03       | 0.01        | 0.02        | 0.02        | 0.03        | 0.04        | -0.03     | 0.01      | 0.02      | 0.04      | 0.11      | 2.36      | 2.38      | 2.44      |

**`CSV-BUILDINGS-ALL-Z`**

Returns all z-values of the points within a building polygon. Values are in **cm**.

Output:

| id                                    | allzvalues |
|---------------------------------------|------------|
| b31bdfb7a-00ba-11e6-b420-2bdcc4ab5d7f | -3\|-3\|-2\|-2\|-2\|... |


