## 01. Prime Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/prime-number2314/1?utm_source=chatgpt.com)

### Problem Description

**Task:** Given a number n, find if it is a prime number or not.Examples :Input: n = 7

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** 1 has only one divisor (1 itself), which is not sufficient for it to be considered prime.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 23:22:42
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    static boolean isPrime(int n) {
        // code here
        if( n == 1 )    
            return false ;
        for( int i = 2 ; i <= n/i ; i++ ){
            
            if(n%i == 0)
                return false ;
        }
        return true ;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-03 12:29:39
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static boolean isPrime(int n) {
        // code here
        if( n == 1 )    
            return false ;
        for( int i = 2 ; i < n ; i++ ){
            
            if(n%i == 0)
                return false ;
        }
        return true ;
    }
}
```

*Generated on: 12/3/2026, 11:23:13 PM*