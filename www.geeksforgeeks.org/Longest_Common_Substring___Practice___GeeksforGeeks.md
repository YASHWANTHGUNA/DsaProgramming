## [Longest Common Substring | Practice | GeeksforGeeks](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)

### Submitted: Dec 20, 2026, 11:42 PM

- **Language:** Unknown
- **Time Complexity:** O(n^2) (estimated)
- **Space Complexity:** O(n) (estimated - uses extra data structure)

```
class Solution {
    public int longCommSubstr(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();
        if (n == 0 || m == 0) return 0;

        int[] prev = new int[m + 1];
        int maxLen = 0;

        for (int i = 1; i <= n; i++) {
            int[] curr = new int[m + 1];
            char c1 = s1.charAt(i - 1);
            for (int j = 1; j <= m; j++) {
                if (c1 == s2.charAt(j - 1)) {
                    curr[j] = prev[j - 1] + 1;
                    if (curr[j] > maxLen) {
                        maxLen = curr[j];
                    }
                }
            }
            prev = curr;
        }

        return maxLen;
    }
}
```
