## [763. Partition Labels](https://leetcode.com/problems/partition-labels/submissions/2225411291)

### Submitted: Dec 27, 2026, 12:34 AM

- **Language:** Java
- **Time Complexity:** O(n) (estimated)
- **Space Complexity:** O(n) (estimated - uses extra data structure)

```java
class Solution {
    public List<Integer> partitionLabels(String s) {
       
       
        int start = 0, end = 0; 
        List<Integer> result = new ArrayList<>();
        Map<Character, Integer> lastIndex = new HashMap<>();
        for(int i  = 0; i < s.length(); i++) {
            lastIndex.put(s.charAt(i),i);
        }
        for(int i = 0; i < s.length(); i++) {
            
             end = Math.max(end, lastIndex.get(s.charAt(i)));
            if(i==end) {
                int len = end-start+1; 
                start = i + 1; 
                result.add(len);
            }
        }
        return result; 

        
    }
}
```
