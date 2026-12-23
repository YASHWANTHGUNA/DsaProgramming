## [Largest Permutation with Corner Insertions | Practice | GeeksforGeeks](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)

### Submitted: Dec 23, 2026, 11:59 PM

- **Language:** Unknown
- **Time Complexity:** O(n) (estimated)
- **Space Complexity:** O(n) (estimated - uses extra data structure)

```
class Solution {
    public ArrayList<Integer> largestPermutation(int[] arr) {
        // code here
        ArrayDeque<Integer> dq = new ArrayDeque<>();

                for (int x : arr) {
                    if (dq.isEmpty() || x >= dq.peekFirst()) {
                        dq.addFirst(x);
                    } else {
                        dq.addLast(x);
                    }
                }

                return new ArrayList<>(dq);
    }
}
```
