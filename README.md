# Can a later cluster contain thirty primes or more with gaps at most eight

## Original statement

List all primes in increasing order. For a positive integer $d$, split the list precisely where two consecutive primes differ by more than $d$. Call each maximal block a cluster, and count its length in primes. Number the clusters starting at $1$.

Take $d=8$. The first cluster has $30$ primes, from $2$ through $113$. Does there exist a cluster after the first that contains at least $30$ primes?

## Source or original work

Jwalin Bhatt posed the question and separately noted a prediction from the prime tuples conjecture. The conditional result was formalized by marcusbuffett.

## Definitions and assumptions

A cluster with exactly $30$ primes qualifies. No prime tuples conjecture is assumed.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Jwalin Bhatt on maximal clusters of consecutive primes with gaps at most eight

https://raw.githubusercontent.com/oeis/oeisdata/faa633fea89877e0ae9f325dad0f9609bc33431e/seq/A399/A399819.seq

Paper 6b2f4c95d1b735231f1fbbce / 6 / root

SHA-256: ffda4b52a7864165428f71bb11cc6998a618f9030497c574089b964601dbf5ba

Jwalin Bhatt, OEIS A399819, revision thirty four, lines five and six, the first sentence of the comment asking whether a later cluster can match the first.

%N A399819 Number of primes in the n-th maximal cluster of primes with consecutive gaps at most 8.
%C A399819 Whether a later cluster contains >=30 primes remains unresolved here. The Hardy-Littlewood prime-tuples conjecture predicts later clusters containing at least 31 primes, based on an admissible pattern with gaps at most 8.
