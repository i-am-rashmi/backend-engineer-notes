---
title: "Array Based Patterns"
---


Array is a contiguous block of memory.


Array based problems can be majorly divided into the followng patterns: 


### Two pointers

    1. Opposite direction, dependent

        ```java
        left = 0 ; right = arr.length-1
        while(left < right){
        	// calculate using left and right 
        	if(meets target){
        		return 
        	}
        	if(target >){
        		right--
        	}else{
        		left++
        	}
        }
        ```

        1. Two Sum(with sorted array)
        2. 3 Sum
        3. Container with most water
    2. Independently moving
        1. Finding common elements in two arrays
        2. Intersecting intervals
        3. Comparing strings or logs

### Sliding Window 

    1. Fixed Window
        1. Max points from K - cards
        2. Max sum of subarray of size K
    2. Variable Size window
        1. Longest Substring with at-most K distinct characters
        2. Minimum window substring
        3. Longest subarray with sum ≤ K
    3. Monotonic Sliding Window
        1. Sliding window Max/Min

### Prefix Sum

    1. Basic Prefix Sum
    2. Prefix Sum with HashMap
    3. 2D prefix Sum
