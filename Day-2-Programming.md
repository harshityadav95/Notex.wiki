## Given two non empty Linked List with non negative numbers, and numbers are stored in reverse order having single digit. Add the two list and return the result as a linked list.

Question Source + Answer :[Link](https://www.prodevelopertutorial.com/given-two-non-empty-linked-list-with-non-negative-numbers-and-numbers-are-stored-in-reverse-order-having-single-digit-add-the-two-list-and-return-the-result-as-a-linked-list/)

Input: [ 3 -> 4 -> 5 ] + [ 1 -> 2-> 3]
Output: [ 8 -> 6 -> 4 ]
Explanation: 543 + 321 = 8 -> 6 -> 4

Detailed Explanation:
Let’s take a simple example on how we add on a paper:

Pictorial representation:
![](https://www.prodevelopertutorial.com/wp-content/uploads/2018/07/two_sums-300x145.png)

 

Here we have to take the least significant digit and add it. If the resultant digit is 10 [overflow], then we carry 1. That carry is added to the next digit and solved until it reaches the most significant digit.

In our solution, we use the same logic. Below are the steps that we shall be performing:

Step 1: Take a head pointer to both of the lists. Take “result_list” linked list to store the sum.

Step 2: Initialize “sum” and “carry” variables.
Sum variable will keep track of the total sum.
Carry variable will check if there is an overflow.

Step 3: Add the first number of list 1 to the first number of list 2.
Calculate if the sum is greater than 10, then update the carry for next calculation.
If the sum is greater than 10, then get the current sum by using “sum = sum % 10” formula.

Step 4: Update the sum in “result _list” linked list.

Step 5: Go to the next node.

In case, if one node has more nodes than the other, then other list remaining value will be filled by 0.

