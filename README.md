# Reverse String (Brute Force)

## Problem
Given a character array, reverse the string.

### Example
Input:
['h','e','l','l','o']

Output:
['o','l','l','e','h']

---

## Approach (Brute Force)

- Create a new array
- Traverse original array from end to start
- Store elements in new array
- Copy back to original array

---

## Code (Java)

```java
class Solution {
    public void reverseString(char[] s) {
        int n = s.length;
        char[] result = new char[n];

        int index = 0;

        for (int i = n - 1; i >= 0; i--) {
            result[index] = s[i];
            index++;
        }

        for (int i = 0; i < n; i++) {
            s[i] = result[i];
        }
    }
}