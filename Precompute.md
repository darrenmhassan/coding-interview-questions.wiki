# Best Time to Sell Stock III

The [best time to buy and sell stock III question](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) asks us to find the maximum profit that can be made from a maximum of two transactions given an array of n integers denoting the stock's price on n days. A transaction consists of a buy followed by a sell, obviously the buy must happen before the sell. You can find my answer to the best time to sell stock III question [here](https://github.com/darrenmhassan/coding-interview-questions/tree/master/precompute).

This is one of the most challenging questions I've attempted on [LeetCode](https://leetcode.com/). As you'll see below, I was able to quickly developed an algorithm that worked for small input arrays, but exceeded LeetCode's time limit for large input arrays. Each time I came up against the time limit, I was forced to re-think my algorithm looking for ways to improve its efficiency by eliminating redundant or duplicate computation.

Let's consider some potential scenarios a solution will need to handle. If the array consists of monotonically decreasing integers, such as `[4, 3, 2, 1]`, we can maximize profit by not buying given that we can't sell for more than we buy. Conversely, If the array consists of monotonically increasing integers, such as `[1, 2, 3, 4]`, we can maximize profit by buying on the first day and selling on the last day. Those examples were straightforward, let's take a look at a more complex example whose solution consists of two transactions. For `[3, 3, 5, 0, 0, 3, 1, 4]` we can maximise profit by buying on day four or five for 0 and selling on day six for 3 and buying on day seven for 1 and selling on day eight for 4, for a total profit of 6.

It should be clear from the last example that it will be necessary for our solution to branch at buy and sell decisions in order to explore more of the solution space. For example, if we'd bought on day one for 3 and sold on day three for 5 we'd have made a profit of 2 and missed out on later transactions that would have made a profit of 3.

I initially reached for my goto tool when faced with a problem that requires branching at decision points, Recursion. My recursive solution consists of a method that takes as input the day, transaction count, buy price, profit and a boolean used to switch between buying and selling. The method uses a While loop to iterate through the input array calling itself at every buy and sell decision. The loop terminates at the end of the input array or after two transactions, at which point it compares the profit for a sequence of buy and sell transactions against the maximum profit thus far, which is stored in a class field. The recursive solution worked well on small input arrays, but exceeded the time limit for an array containing 999 elements where it took approximately 2 minutes and 34 seconds.

On a hunch that recursion is less efficient than an iterative solution, I converted my recursive solution into one that consisted of loops. The iterative solution consists of two For loops, one nested in the other to calculate the maximum profit from one transaction, and four nested For loops to calculate the maximum profit from two transactions. For one transaction, by comparing the `ith` element with the `jth` element where `i < j` we can find the maximum profit from one transaction that bought on day `i`. For two transactions, by comparing the `ith` element with the `jth` element and by comparing the `kth` element with the `lth` element where `i < j < k < l` we can find the maximum profit from two transactions where the first buy happens on day `i`. The iterative solution took approximately 1 minute and 16 seconds to find the maximum profit for an array containing 999 elements, so an improvement over the recursive solution, but still too slow.

I then realized that when calculating the profit from two transactions, my iterative solution re-calculated profits that it had already calculated for one transaction. Let me illustrate with an example, given the input array `[1, 3, 0, 4]` my iterative solution finds the maximum profit for one transaction from:
1. buying on day one and selling on day two, three or four.
2. buying on day two and selling on day three or four.
3. buying on day three and selling on day four.

When calculating the maximum profit for two transactions, my iterative solution finds the maximum profit for two transactions from:
1. buying on day one and selling on day two, and
2. buying on day three and selling on day four (duplicated computation).

By saving the profits calculated for one transaction I could eliminate duplicate computation and reduce the time taken to calculate the maximum profit for an array containing 999 elements from approximate 1 minute and 16 seconds to 0.297 seconds. I'm calling this my "loop with pre-compute" solution. The loop with pre-compute solution would have probably been quick enough if the largest input array contained 999 elements, but LeetCode had an input array with 10,000 elements, for which my loop with pre-compute solution took 1 minute and 45 seconds.

It was at this point that I realized that I could calculate the profit from every possible transaction with two For loops, one nested in the other. The profits could be stored in a matrix and the maximum profit found by searching the matrix. For example, the profits for the input array `[1, 3, 0, 4]` could be stored in a matrix as:

     |  1|  3|  0|  4
    _________________
    1|  0|  2| -1|  3
    3|  2|  0| -3|  1
    0| -1| -3|  0|  4
    4|  3|  1|  4|  0

By only storing positive profits, I could reduce the amount of data stored and the search space to find the maximum profit: 

    1 -> {profit: 3, sellDay: 3}, {profit: 2, sellDay: 1}
    3 -> {profit: 1, sellDay: 3}
    0 -> {profit: 4, sellDay: 3}
    4 ->

I implement this approach with two For loops, one nested in the other. In the inner loop, I stored the profits for a buy on the `ith` day in a `TreeMap` data structure where the key is the profit from selling on the `jth` day and value is the sell day or `j`. The `TreeMap` data structure stores its key-value pairs in a balanced (Red-Black) tree, which allows for iterating through the key-value pairs in the natural or reverse natural order of the keys. After iterating through all the possible sells for a buy on day `i`, my implementation copied the x (where x is configurable) most profitable sells into a 2-d array. I found it more efficient (in terms of space and time) to copy from a `TreeMap` into a 2-d array then maintain an array of `TreeMap`s. 

After building a 2-d array of n by x elements, my implementation went through the array comparing the sum of the x most profitable transactions that bought on day `i` and sold on day `j` plus the most profitable transaction on day `k` where `i < j < k`. It was only necessary to look at the most profitable transaction that bought on day k as the maximum profit cannot result from two transactions that are both not the most profitable transaction on their respective buy day. This final approach was able to find the maximum profit for an array containing 10,000 elements in about 10 seconds. 

Care must be taken choosing x, if x is not large enough than the maximum profit may not be found. For example, the maximum profit for `[3, 5, 3, 4, 1, 4, 5, 0, 7, 8, 5, 6, 9, 4, 1]` is 13, which results from buying on day five for 1 and selling on day seven for 5, and buying on day eight for 0 and selling on day thirteen for 9. So the maximum profit results from the 5th most profitable transaction when buying on day five (the most profitable transaction after buying on day five would have been to sell on day thirteen for 9, the second most profitable transaction would have involved selling on day ten for 8 and so on), so in this case x needs to be 5 or greater to find the maximum profit. x should be assigned n to guarantee that the maximum profit will be found, however doing so will use-up all of the Java heap for very large input arrays or exceed the time limit.