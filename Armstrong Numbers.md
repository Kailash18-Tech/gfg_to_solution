## 01. Armstrong Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1?utm_source=chatgpt.com)

### Problem Description

**Task:** Given a positive integer n, determine whether it is an Armstrong number or not.An Armstrong number is a number where, sum of each digit raised to the power digit count, is equal to the original number.Examples:Input: n = 153

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** 1³ + 5³ + 3³ = 153, which is equal to the original number.

##### Example 2

- **Input:**
```text
n = 1634Output: true
```
- **Output:**
```text
false
```
- **Explanation:** 1³ + 0³ + 0³ = 1, which is not equal to 100.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(d), where d is the number of digits in nAuxiliary Space: O(d)
- **Expected Auxiliary Space Complexity:** O(d)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 23:44:11
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean armstrongNumber(int n) {
        // code here
        int temp  = n ;
        int arm = 0 ;
        int count  = 0 ;
        while( temp > 0  ){
            count++ ;
            temp/=10 ;
        }
        temp = n ;
        while( temp > 0 ){
            int d = temp%10 ;
            arm+=Math.pow(d,count) ;
            temp/=10 ;
        }
        return n == arm ;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-09-08 12:05:31
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static boolean armstrongNumber(int n) {
        // code here
        int temp = n ;
        int arm = 0 ;
        
        while( temp > 0 ){
            int lastDigit = temp%10;
            arm += lastDigit*lastDigit*lastDigit;
            temp/=10;
        }
        return n == arm ? true : false;
    }
}
```

*Generated on: 12/3/2026, 11:45:56 PM*