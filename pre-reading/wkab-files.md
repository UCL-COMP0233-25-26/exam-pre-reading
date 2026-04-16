# The `.wkab` Format

Data about the members of CAT is stored in JSON-format, in files using the extension `.wkab` ("w(or)k(er) ab(ility)").
This means that `.wkab` files can be read by any function or program that can read JSON files.

The top-level item in the `.wkab` file is a list, where each item in the list is information about a single CAT member (or more generally, "worker").
Each worker then has the following keys and corresponding values:

- The `id` key, whose value is the worker's unique identifier.
  No two workers have the same ID.
- The `forename` and `surname` keys, whose values are the forename and surname of the worker (respectively).
- The `cost` key.
  This key's value is a list of numerical values, representing financial costs.
  The value at index $j$ of this list is the penalty incurred for having the worker perform job $j$, when the penalty is based on cost.
- The `skill` key.
  This key's value is a list of numerical values, representing the relative competency of the worker when performing the different jobs.
  The value at index $j$ of this list is the **negation of the** penalty incurred for having the worker perform job $j$, when the penalty is based on skill.
- The `time` key.
  This key's value is a list of numerical values, representing the time it takes for the worker to perform the different jobs.
  The value at index $j$ of this list is the penalty incurred for having the worker perform job $j$, when the penalty is based on time.

## Example File

An example `.wkab` file for a collection of workers is given below:

```json
[
    {
        "id": "GF1978",
        "forename": "garfield",
        "surname": "arbuckle",
        "cost": [0, 7, 1],
        "skill": [9, 0, 8],
        "time": [3, 9, 6]
    },
    {
        "id": "DN1994",
        "forename": "simba",
        "surname": "pride",
        "cost": [9, 0, 5],
        "skill": [3, 9, 5],
        "time": [1, 4, 3]
    },
    {
        "id": "LT1945",
        "forename": "sylvester james",
        "surname": "pussycat",
        "cost": [3, 3, 2],
        "skill": [7, 6, 1],
        "time": [3, 7, 2]
    },
    {
        "id": "WH1940",
        "forename": "thomas jasper",
        "surname": "cat",
        "cost": [6, 1, 1],
        "skill": [4, 6, 7],
        "time": [1, 4, 5]
    }
]
```

Four workers are recorded in this example file (since there are four items in the top-level list).
There are three types of jobs that these workers are trained to do, since each of the `cost`, `skill`, and `time` keys (for every worker) have three entries.

The values in `cost`, `skill`, and `time` are used to fill out the assignment matrix, once we know what the penalty is based on.
The [example assignment problem](./assignment-problem.md#example-problem) is using a cost penalty, with the workers in this file, for example.
If instead we wanted to use these workers but with a time penalty, we would swap the row values for each worker from the `cost` values to the `time` values.
We would do a similar thing if using `skill` penalties, except use **the negation** of the `skill` values.

The `cost`, `skill`, and `time` keys all exist because they represent the different priorities O'Cation may consider when creating allocations.
Different priorities will give different assignment matrices, and thus O'Cation may end up with different allocations in each case.
