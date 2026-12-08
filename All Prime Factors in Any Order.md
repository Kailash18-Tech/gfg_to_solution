## 01. All Prime Factors in Any Order

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/prime-factor-of-a-number/1?utm_source=chatgpt.com)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-12-08 21:51:55Correct4java1120 / 1120View2026-12-08 21:51:25Wrong0java2 / 1120View2026-12-08 13:42:51Wrong0java13 / 1120View2026-12-08 13:39:57Wrong0java7 / 1120ViewDiscussions ( Threads )Most Recent💡Discussion Guidelines×Please avoid posting complete solutions or full code in the comments.Ask questions, share hints, discuss approaches, or report any issues. Let's help everyone learn together.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 21:51:55
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    
   
    
    ArrayList<Integer> primeFactors(int n) {
        // code here
       
        ArrayList<Integer> res = new ArrayList<>() ;
       
        for( int i = 2 ; i <= n/i ; i++ ){
            
            while( n%i == 0 ){
                res.add(i) ;
                n/=i ;
            }
        }
        if( n > 1 )
            res.add(n);
        return res ;
    }
}
```

*Generated on: 12/8/2026, 9:52:29 PM*