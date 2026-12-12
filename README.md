Posugac, Joshua G.
9409-AY226
I hope to learn how to make fast and smart algorithms so I can solve hard problems and become a better programmer.

4.2 Explain the bug. Which test failed, and why? 
The line max_val = 0 sets the starting maximum to 0 before the loop begins. When the list contains only negative 
numbers, none of them is greater than 0, so max_val never updates and the function returns 0 instead of the correct 
answer, -2. 

