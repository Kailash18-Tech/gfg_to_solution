## 01. Nth Fibonacci Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-fibonacci-number1335/1?utm_source=chatgpt.com)

### Problem Description

**Task:** Find the n-th Fibonacci number for a given non-negative integer n.The Fibonacci sequence is defined as:
F(0) = 0
F(1) = 1
F(n) = F(n - 1) + F(n - 2) for n ≥ 2

#### Examples

##### Example 1

- **Input:**
```text
n = 5
```
- **Output:**
```text
5
```
- **Explanation:** The 5th Fibonacci number is 5.

##### Example 2

- **Input:**
```text
n = 0
```
- **Output:**
```text
0
```
- **Explanation:** The 0th Fibonacci number is 0.

##### Example 3

- **Input:**
```text
n = 1
```
- **Output:**
```text
1
```
- **Explanation:** The 1st Fibonacci number is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(log n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 00:26:25
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static int nthFibonacci(int n) {
        // code here
        if( n == 0 || n ==1 )
            return n ;
        int a = 0 ;
        int b = 1 ;
        int c = 0 ;
        for( int i = 0 ; i <= n - 2 ; i++ ){
            c = a + b ;
            a = b ;
            b = c ;
        }
        return c ;
    }
}
```

*Generated on: 12/3/2026, 12:29:59 AM*