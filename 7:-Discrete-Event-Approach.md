### Topics:  
1. Single-Server Queue System  
2. Two Servers in Series Queue System  
3. Two Parallel Servers Queue System  
4. Inventory Model  
5. Insurance Risk Model  
6. Repair Problem  

``
# Insurance Risk Mode
`    def itm(pmf):`
	    `cumul = 0.0`
	    `x = random.random()`
	    `for i in range(len(pmf)):`
		    `cumul += pmf[i]`
		    `if x < cumul:`
			    `return i`