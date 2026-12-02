## 01. Factorial

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/factorial5739/1?utm_source=chatgpt.com)

### Problem Description

**Task:** Given a positive integer, n. Find the factorial of n.Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
24
```
- **Explanation:** 1 x 2 x 3 x 4 = 24

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 23:54:28
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    int factorial(int n) {
        // code here
        int fact = 1 ;
        for( int i = 2 ; i <= n ; i++ ){
            fact*=i;
        }
        return fact ;
    }
}
```

*Generated on: 12/3/2026, 12:29:28 AM*