## [Lexicographically Largest Bitonic Sequence | Practice | GeeksforGeeks](https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1)

### Submitted: Dec 27, 2026, 11:25 PM

- **Language:** Unknown
- **Time Complexity:** O(n) (estimated)
- **Space Complexity:** O(n) (estimated - uses extra data structure)

```
class Solution {
    public int[] bitonicArray(int n, int l, int r) {
        long range = (long) r - l + 1;
        long maxLen = 2 * range - 1;
        if (n > maxLen) {
            return new int[]{-1};
        }

        int[] ans = new int[n];

       
        int p = (int) Math.max(1L, (long) n - 1 - (r - l));
        p = Math.min(p, n - 2);

       
        int rightCount = n - 1 - p;
        int peak = r;
        if (rightCount > r - l) {
            peak = l + rightCount;
        }
        if (peak > r || p > peak - l) {
            return new int[]{-1};
        }

        ans[p] = peak;

     
        for (int i = 0; i < p; i++) {
            ans[i] = peak - (p - i);
        }

       
        for (int i = p + 1; i < n; i++) {
            ans[i] = peak - (i - p);
        }

        // Ensure all elements stay within [l, r]
```
