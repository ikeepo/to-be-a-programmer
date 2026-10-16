# Bubble Sort 
## Central Idea
Bubble sort’s central idea is: repeatedly correct neighbouring elements that are out of order until the whole sequence is ordered.

## Deeper Transferable Significance
a global goal can be achieved through local changes, provided each change makes measurable progress.

## What problem does it solve?
records arranged by arrival time, but you need them arranged by price.

## why do we need it?
You need to sort a list, and sorting makes tasks easier.

## Who invented it?
- Friend, E. H. (1956). Sorting on electronic computer systems. Journal of the ACM (JACM), 3(3), 134-168.

## What mathematical reasoning makes it work?
transitivity connects local order to global order;

an invariant preserves what is already known;

inversion count measures progress;
## Which algorithms superseded it?
There is no single successor. Sorting methods offer different strategies, rather than forming one straight evolutionary chain.

| Algorithm      | Main strategy                                      | How it addresses the work                                             |
| -------------- | -------------------------------------------------- | --------------------------------------------------------------------- |
| Insertion sort | Insert each new item into a sorted prefix          | Concentrates work around the item being inserted                      |
| Merge sort     | Sort smaller groups, then merge them               | Builds global order from ordered subsequences                         |
| Quicksort      | Partition around a pivot, then sort the partitions | Organizes elements into regions before resolving their internal order |

## What are the steps of bubble sort?
Start at the beginning.
Compare two adjacent elements.
If the left element is larger, swap them.
Move one position to the right and repeat until you reach the end of the unsorted portion. This completes one pass.
Exclude the last element from the next pass—it is now in its final position.
Repeat until a pass makes no swaps, or the unsorted portion has only one element left.

## What is bubble sort commonly used for today?
Bubble sort is mainly used for teaching and learning algorithms; it is rarely chosen for production sorting.


