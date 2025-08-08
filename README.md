## 🔠 lengthOfLongestSubstring Function
Description
The lengthOfLongestSubstring function finds the length of the longest substring in a given string s that contains no repeating characters.

## 🔧 Function Definition
python
Copy
Edit
def lengthOfLongestSubstring(s):
    char_set = set()
    left = 0
    max_length = 0

    for right in range(len(s)):
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1
        char_set.add(s[right])
        max_length = max(max_length, right - left + 1)

    return max_length
## 🧪 Example Usage
python
Copy
Edit
print(lengthOfLongestSubstring("abcabcbb"))  # Output: 3  -> "abc"
print(lengthOfLongestSubstring("bbbbb"))     # Output: 1  -> "b"
print(lengthOfLongestSubstring("pwwkew"))    # Output: 3  -> "wke"
print(lengthOfLongestSubstring(""))          # Output: 0
## 🚀 How It Works
Uses a sliding window approach with two pointers: left and right.

A set is used to keep track of the unique characters in the current window.

If a duplicate character is encountered:

Shrink the window from the left until the character is removed.

Continuously update max_length with the size of the current valid window.

## ✅ Time and Space Complexity
Time Complexity: O(n) — each character is processed at most twice.

Space Complexity: O(min(n, m)) — n is the input size, m is the character set size (typically 128 or 256 for ASCII/Unicode).

## ✅ Requirements
Python 3.x

No external libraries
