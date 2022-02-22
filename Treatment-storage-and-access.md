Below is a table detailing the ways the treatment can be identified when creating the `Design`, how the treatment is stored inside the `Design`, and how the treatment behaves when extracted with `.treatment_binary`.

In general, `.treament_binary` will return a vector of only 0's and 1's. 

| Input | Storage | `.treatment_binary`
|-|-|-|
| `numeric` (Only accepts values 0/1) | `factor` with levels `0`/`1` | `0` and `1` as input|
| `logical` | `factor` with levels `TRUE`/`FALSE` | `FALSE`->`0`, `TRUE`->`1` |
| `factor` with 2 levels | `factor`, as input | first level -> `0`, second level -> `1` |
| `factor` with 3+ levels | `factor`, as input |  |
| `ordered` with 2 levels | `ordered`, as input | first level -> `0`, second level -> `1` |
| `ordered` with 3+ levels | `ordered`, as input |


How are we going to handle 3+ levels?
- If dichotomization is handled inside the `Design` ([#30](https://github.com/benbhansen-stats/flexida/issues/30)), then we can use that info to return `0`/`1`/`NA` as appropriate.
- If dichotomization happens at the point of weight creation, we'll add an argument to `.treatment_binary`.