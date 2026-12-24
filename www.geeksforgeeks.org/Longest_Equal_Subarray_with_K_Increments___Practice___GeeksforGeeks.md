## [Longest Equal Subarray with K Increments | Practice | GeeksforGeeks](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)

### Submitted: Dec 24, 2026, 11:53 PM

- **Language:** Unknown
- **Time Complexity:** O(n^2) (estimated)
- **Space Complexity:** O(1) (estimated)

```
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int longestEqualK(int[] arr, int k) {
        int n = arr.length;
        int low = 1, high = n, ans = 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (canMakeEqual(arr, k, mid)) {
                ans = mid;
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
        return ans;
    }

    private boolean canMakeEqual(int[] arr, int k, int len) {
        Deque<Integer> dq = new ArrayDeque<>();
        long sum = 0;

        for (int i = 0; i < arr.length; i++) {
            sum += arr[i];
            if (i >= len) {
                sum -= arr[i - len];
            }

            while (!dq.isEmpty() && dq.peekFirst() <= i - len) {
                dq.pollFirst();
            }
            while (!dq.isEmpty() && arr[dq.peekLast()] <= arr[i]) {
                dq.pollLast();
            }
```
