# The `.catal` Format

O'Cation outputs allocations in YAML-format, in files using the extension `.catal` ("CAT al(location)").
This means that `.catal` files can be read by any function or program that can read YAML files.

The top-level keys in the `.catal` file are worker IDs.
Each ID starts a block containing two keys:

- The `job` key, whose value is the index $j$ of the job the worker was assigned.
- The `penalty` key, which contains the penalty associated with having this worker perform the job they were given.

## Example File

An example `.catal` file is shown below:

```yaml
    GF1978:
        job: 0
        penalty: 0.0
    DN1994:
        job: 1
        penalty: 0.0
    LT1945:
        job: 2
        penalty: 2.0
    WH1940:
        job: 1
        penalty: 1.0
```

This file tells us that four workers were assigned jobs in this allocation.
`LT1945` and `GF1978` were assigned to jobs $2$ and $0$ respectively.
Both `DN1994` and `WH1940` were assigned to job $1$, indicating a situation [where multiple people are needed to do the same job on a given day](./assignment-problem.md#repeated-jobs-on-the-same-day).
In fact, this `.catal` file contains the solution to [the example problem with repeated jobs](./assignment-problem.md#repeated-jobs-on-the-same-day);

- $k=0$ corresponds to job $j=0$ ("Eating"),
- both $k=1$ and $k=2$ refer to job $j=1$ ("Prowling"),
- and $k=3$ corresponds to job $j=2$ ("sleeping").

Note that a `.catal` file gives the **original job index $j$** that each worker was assigned to, and not the $k$-index they get from the larger problem with duplicate columns in the assignment matrix.
