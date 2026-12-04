## [3884. First Matching Character From Both Ends](https://leetcode.com/problems/first-matching-character-from-both-ends/submissions/2209408739)

### Submitted: Dec 4, 2026, 08:25 PM

- **Language:** Java
- **Time Complexity:** O(n) (estimated)
- **Space Complexity:** O(1) (estimated)

```java
class Solution {
    public int firstMatchingIndex(String s) {
        int n = s.length();

        for (int i = 0; i < n; i++) {
            if (s.charAt(i) == s.charAt(n - i - 1)) {
                return i;
            }
        }

        return -1;
    }
}
```
