# The Chaffin method

The Chaffin method (named after Benjamin Chaffin) is a branch-and-bound algorithm for searching the tree of all digit strings for those that have the largest number of permutations as substrings, while only wasting a certain number of digits.

By a _wasted_ digit, we mean a digit that, when added to the string, leaves the last _n_ digits as either not a permutation at all, or a permutation that has previously appeared in the string. For example, if we add the digit 3 to the string 123456 to get 1234563, the last 6 digits, 234563, is not a permutation, so the 3 we have added is a wasted digit.

