## 01. Police and Thieves

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/police-and-thieves--141631/1)

### Problem Description

**Task:** Given an array arr[], where each element contains either a 'P' for policeman or a 'T' for thief. Find the maximum number of thieves that can be caught by the police with the following conditions :Each policeman can catch only one thief.A policeman cannot catch a thief who is more than k units away from him.Examples:Input: arr[] = ['P', 'T', 'T', 'P', 'T'], k = 1

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** Maximum 3 thieves can be caught.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 10:41:51
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int catchThieves(char[] arr, int k) {
        // code here
         List<Integer> p = new ArrayList<>();
         List<Integer> t = new ArrayList<>();
         
         for( int i = 0 ; i < arr.length ; i++ ){
         
            if(arr[i] == 'P')
                p.add(i);
            else
                t.add(i);
         }
         int i = 0 ;
         int j = 0 ;
         int count = 0 ;
         while( i < p.size() && j < t.size() ){
            int pPos = p.get(i);
            int tPos = t.get(j);
             
            if(Math.abs(pPos-tPos) <= k){
                 count++;
                 i++;
                 j++;
             }
            else if( pPos < tPos )
                i++;
            else
                j++;
         }
         return count ;
    }
}
```

*Generated on: 12/3/2026, 10:42:29 AM*