# The Assignment Problem

O'Cation's task of assigning each member of CAT to a job is known as the assignment problem.

## Statement of the Assignment Problem

Let $W$ be the number of workers (in O'Cation's case, CAT members), and let $J$ be the number of jobs that need to be done.
Index (or "label") the workers from $0$ up to $W-1$, and the jobs from $0$ up to $J-1$.
Let $A$ be an $(W,J)$-shaped array, called the **assignment matrix**, where

$$A[w, j] = \text{the penalty for assigning Worker } w \text{ to perform job } j,$$

for each $0\leq w < W$, $0\leq j < J$.

Find the allocation of workers to jobs that minimises the total penalty (the **best allocation**).
That is, find the map $f: J\rightarrow W$, where $f(j) = w$ means "job $j$ is being done by worker $w$", such that

$$\sum_{j=0}^{J-1} A[f(j), j]$$

is minimised.

Notice that:

- If $W = J$, then every worker will be assigned a job by $f$.
- If $W > J$, then there will be some workers who are not assigned any jobs.
- If $W < J$, there are not enough workers to complete all the jobs, so the assignment problem cannot be solved.

In Python, the map $f$ is usually represented by a dictionary.
The keys of this dictionary are the job indexes $j$, and the corresponding values are (lists of) the workers assigned to that job.

## Solving the Assignment Problem

There are several algorithms ("solvers") for solving the assignment problem, which O'Cation wants to implement in their package.
These are:

- The Exhaustive solver.
  This solver tries all possible combinations of assigning workers to jobs, calculating the total penalty for each one.
  It then picks the allocation with the lowest total penalty, which is guaranteed to be the best possible allocation.
- The Hungarian solver.
  This solver uses the Hungarian algorithm to compute the best possible allocation.
  It is an efficient but mathematically complex algorithm, and does not need to examine all possible allocations to determine the best allocation.
- The Greedy solver.
  This solver simply moves through the jobs in sequence; typically starting from $j=0$ and working up to $j=J-1$ (though it could also be done in reverse).
  For each job $j$, it assigns the worker who has the smallest penalty for job $j$, and **who is not already assigned** to a job.
  If there are multiple workers who share the smallest penalty, it picks the worker with the smallest worker index $w$.
  It then continues to the next job $j+1$, until all jobs are assigned to a worker, at which point we have the allocation.
  The Greedy solver is not guaranteed to find the best allocation.

## Example Problem

As an example, let's suppose that each CAT member can perform $J=3$ jobs;

- "Eating",
- "Prowling",
- and "Sleeping".

On a given day, O'Cation has $W=4$ CAT members available;

- "Garfield",
- "Simba",
- "Sylvester",
- and "Tom".

O'Cation represents the cost of having each CAT member perform each job in an assignment matrix

![The assignment matrix for the O'Cation's workers.](./diagrams/assignment-problem-1.svg)

Don't forget that **lower** penalties are more desirable!
O'Cation would then deduce that the best allocation is

- `f[0] = 0`, (Garfield is assigned to Eating),
- `f[1] = 1`, (Simba is assigned to Prowling),
- `f[2] = 3`, (Tom is assigned to Prowling),

with Sylvester not being assigned today.

This gives a total penalty of $1$, lower than any other possible allocation, and would be represented in Python by the dictionary

```python
f = {
    0: [0], # Job j=0 (Eating) is assigned to worker w=0, Garfield
    1: [1], # Job j=1 (Prowling) is assigned to worker w=1, Simba
    2: [3], # Job j=2 (Sleeping) is assigned to worker w=3, Tom
}
```

## Repeated Jobs on the Same Day

O'Cation sometimes requires multiple people to work on the same job.
To accommodate this case, we "duplicate" the corresponding job column in the assignment matrix to reflect the number of people the job needs.

Using the [example above](#example-problem), let's suppose that O'Cation needs the "Prowling" job done **twice** today.
We would create a new assignment matrix from our previous one:

![An example assignment matrix where a column has been duplicated, representing the fact that a job needs to be done by two people today.](./diagrams/assignment-problem-2.svg)

where we swap from $J = 3$ jobs to $K = 4$ jobs to make it clear that we have introduced the duplicate columns.

By giving the new assignment matrix to one of the solvers we saw before, we can determine the solution `f_in_k` in terms of the $k$-indexed jobs;

- `f_in_k[0] = 0`, (Garfield is assigned to Eating),
- `f_in_k[1] = 1`, (Simba is assigned to Prowling 1),
- `f_in_k[2] = 3`, (Tom is assigned to Prowling 2),
- `f_in_k[3] = 2`, (Sylvester is assigned to Sleeping),

for total cost of $3$.

We then translate back to the original $j$-indexed jobs, representing the allocation `f` in Python as the dictionary

```python
f = {
    0: [0],    # Job j=0 (Eating) assigned to worker w=0, Garfield
    1: [1, 3], # Job j=1 (Prowling) assigned to workers w=1 & w=3, Simba & Tom
    2: [2],    # Job j=2 (Sleeping) assigned to worker w=2, Sylvester
}
```

We don't care which way round Simba and Tom appear in the final list.

## Too Many Jobs

If O'Cation needed two people for **both** the Eating and Prowling jobs, and one for the Sleeping job, he'd end up with the assignment matrix below:

![An assignment matrix for an over-allocated problem, where there are more jobs than workers available.](./diagrams/assignment-problem-3.svg)

There are more jobs ($J=5$ columns) than workers ($W=4$ rows) in this assignment matrix, so an allocation cannot be found.
