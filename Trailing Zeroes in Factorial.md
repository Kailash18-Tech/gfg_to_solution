## 01. Trailing Zeroes in Factorial

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/trailing-zeroes-in-factorial5134/1)

### Problem Description

**Task:** For an integer n, find the number of trailing zeroes in n!.Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** 4! = 24 so the number of trailing zero is 0.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 23:17:42
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public static int trailingZeroes(int n) {
        // code here
        int count = 0 ;
        while(n >= 5){
            n/=5 ;
            count+=n ;
        }
        return count ;
    }
}
```

*Generated on: 12/8/2026, 11:20:09 PM*