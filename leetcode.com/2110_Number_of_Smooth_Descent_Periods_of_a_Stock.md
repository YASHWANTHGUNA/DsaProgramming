## [2110. Number of Smooth Descent Periods of a Stock](https://leetcode.com/problems/number-of-smooth-descent-periods-of-a-stock/submissions/2226902641)

### Submitted: Dec 29, 2026, 12:10 AM

- **Language:** Java
- **Time Complexity:** O(n) (estimated)
- **Space Complexity:** O(1) (estimated)

```java
class Solution {
    public long getDescentPeriods(int[] prices) {
        long ans = 1; 
        long len = 1; 
        for(int i  =1; i < prices.length; i++) {
            if(prices[i-1]-prices[i]==1) {
                len++;
            }else {
                len = 1;
            }
            ans += len; 
        }
        return ans; 
        
    }
}
```
