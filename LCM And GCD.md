## 01. LCM And GCD

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lcm-and-gcd4516/1?utm_source=chatgpt.com)

### Problem Description

**Task:** Given two integers a and b, You have to compute their LCM and GCD and return an array containing their LCM and GCD.Examples:Input: a = 5 , b = 10

#### Examples

##### Example 1

- **Output:**
```text
[1, 1]
```
- **Explanation:** LCM of 1 and 1 is 1, while their GCD is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log(min(a, b))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 23:35:06
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static int gcd( int a , int b ){
        
        while( b != 0 ){
            int temp = b ; 
            b = a%b ;
            a = temp; 
        }
        return a ;
    }
    public static int[] lcmAndGcd(int a, int b) {
        // code here
        int[] res = new int[2];
        res[1] = gcd(a,b) ;
        res[0] = a*b/res[1];
        
        return res ;
    }
}
```

*Generated on: 12/3/2026, 11:35:46 PM*