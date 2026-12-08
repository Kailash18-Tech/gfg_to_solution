## 01. Sieve of Eratosthenes

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1?utm_source=chatgpt.com)

### Problem Description

**Task:** Given a positive integer n, calculate and return all primes less than or equal to n using the Sieve of Eratosthenes algorithm.

#### Examples

##### Example 1

- **Input:**
```text
n = 10
```
- **Output:**
```text
[2, 3, 5, 7]
```
- **Explanation:** Prime numbers less than equal to 10 are 2, 3, 5 and 7.

##### Example 2

- **Input:**
```text
n = 35
```
- **Output:**
```text
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31]
```
- **Explanation:** Prime numbers less than equal to 35 are 2, 3, 5, 7, 11, 13, 17, 19, 23, 29 and 31.

#### Constraints

- **1.** `1 ≤ n ≤ 10⁴`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n*log(log(n)))
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 22:36:38
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    
    public ArrayList<Integer> sieve(int n) {
        // code here
        ArrayList<Integer> res = new ArrayList<>() ;
        
        boolean[] prime = new boolean[n+1] ;
        Arrays.fill(prime,true);
        
        prime[0] = false ;
        if( n >= 1 )
            prime[1] = false ; 
        for( int i = 2 ; i <= n/i ; i++ ){
            
            if(prime[i]){
                for( int j = i*i ; j <= n ; j+=i ){
                    prime[j] = false ;
                }
            }
           
        }
        for(int i = 0 ; i <= n ; i++ ){
            if(prime[i])
                res.add(i);
        }
        return res ;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-08 22:03:09
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    static boolean isPrime( int n ){
        
        for( int i = 2 ; i<=n/i ; i++ ){
            if( n%i == 0 )
                return false ;
        }
        return true ;
    }
    public ArrayList<Integer> sieve(int n) {
        // code here
        ArrayList<Integer> res = new ArrayList<>() ;
        
        for( int num = 2 ; num <= n ; num++ ){
            
           if(isPrime(num))
              res.add(num);  
        }
        return res ;
    }
}
```

*Generated on: 12/8/2026, 10:37:11 PM*