Posugac, Joshua G.

9409-AY226

I hope to learn how to make fast and smart algorithms so I can solve hard problems and become a better programmer.

4.2 Explain the bug. Which test failed, and why? 
The line max_val = 0 sets the starting maximum to 0 before the loop begins. When the list contains only negative 
numbers, none of them is greater than 0, so max_val never updates and the function returns 0 instead of the correct 
answer, -2. 

5.4 Questions 
1. When n becomes 10 times bigger, what happens to the linear search count? What about binary 
search?  
2. In the lecture, we said binary search needs about 20 checks for 1,000,000 names. Does your table 
agree? 
3. Binary search is much faster. Why can't we always use it? 
1. When n becomes 10 times bigger linear search takes about 10 times more checks while binary search only 
takes about 3 more checks. 
2. Yes, the table agrees with the lecture. 
3. Because binary search only works on a sorted list. If the list is unsorted, sorting it first takes extra time so 
linear search can be faster for a single search.

6.1 Questions 
1. Run it 3 times. Are the times exactly the same each run? Why or why not? 
2. Compare your times with a classmate's. Are they the same? What does this tell you about using a 
stopwatch to compare algorithms? 
1. No, the times are slightly different each run because the computer is busy with other background tasks.  
2. No, they are different. Time depends on the computer, so a stopwatch is not fair for comparing algorithms. 
Counting steps is better because it is the same on every computer.

Part 7. AI code review 
What I found 
1. Read it: can I explain every line? 
Yes. The function first checks if the list is empty and raises a 
ValueError if it is. Then it sets largest to the first item, loops 
through the remaining items, and replaces largest whenever it 
finds a bigger number. At the end it returns largest. 
2. Check the properties: is every step clear? Does 
it always stop? 
Yes, every step is clear. It always stops because the for loop goes 
through a list that has a finite length, so the loop ends after the 
last item. 
3. Try the edge cases from Part 4: which pass, 
which fail? 
All pass all the same and sorted backwards give the correct 
largest number. The empty list gives a clear ValueError instead 
of crashing with a confusing error. 
4. Count the steps: about how many comparisons 
for n items? 
About n − 1 comparisons for n items, because the first item is the 
starting value and every other item is compared once. The work 
grows in step with n. 
Did the AI's code have any problems? If it used Python's built-in m a x ( ) , explain what it does with an 
empty list. 
No it had no problems and it doesn’t used Python’s built-in max()

Reflection 
1. Which part of today's lab was the hardest? What did you do when you got stuck? 
2. In your own words, why do we count steps instead of only timing our programs? 
1. For me the hardest part was fixing the bug in Part 4 and understanding why max_val = 0 failed for negative 
numbers. When I got stuck, I ran the code on each test input, compared what the function returned with the 
correct answer, and then rewrote it to start from the first item in the list. 
2. Because time changes from computer to computer, so it's not a fair way to compare programs. Counting 
steps gives the same answer everywhere and shows how the work grows when n gets bigger.
