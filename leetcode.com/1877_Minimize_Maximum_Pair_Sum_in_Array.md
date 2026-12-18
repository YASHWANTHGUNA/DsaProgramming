## [1877. Minimize Maximum Pair Sum in Array](https://leetcode.com/problems/minimize-maximum-pair-sum-in-array/submissions/2220075622)

### Submitted: Dec 19, 2026, 01:38 AM

- **Language:** Java
- **Time Complexity:** O(n) (estimated)
- **Space Complexity:** O(1) (estimated)

```java
class Solution {
    public int minPairSum(int[] nums) {
        int n = nums.length;
        
        Arrays.sort(nums); 
        int left = 0; 
        int right = n-1; 
        int maxSum = 0; 
        while(left < right) {
            int sum = nums[left] + nums[right]; 
            maxSum = Math.max(maxSum, sum); 
            
            left++; 
            right--; 
            

        } 
        return maxSum; 
    }
}
```
