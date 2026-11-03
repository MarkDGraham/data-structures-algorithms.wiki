# [0242] Valid Anagram

* **Difficulty:** 🟢 Easy
* **LeetCode Link:** [LeetCode #242](https://leetcode.com/problems/valid-anagram/)
* **Category:** Arrays & Hashing
* **Source File:** [`arrays_and_hashing/0242_valid_anagram.cpp`](../../Repos/data-structures-algorithms/Arrays_and_Hashing/0242_valid_anagram.cpp)
* **Status:** 🟢 Solved

---

## 💡 Intuition & Core Concept

> The goal of this is to find the exact same number of chars in both strings. This can be used with altering the string so that when it is organized (a, ..., z), a linear comparison will be the most easy to spot the difference. Additionally, if the sizes of the strings are off, then they cannot have the same number of characters

* **Key Observation:** Same number of characters means that organized strings will be identical.
* **Pattern Recognition:** Sort string, with linear search.

---

## 🚀 Algorithmic Approach

1. Handle edge case when strings are different sizes
2. Return out false as the strings cannot have the same number of characters if sizes are different.
3. Initialize copy strings as to preserve original input.
4. Use sort to alphabetize copy of string s so that all characters are from lowest to highest or a to z.
5. Use sort to alphabetize copy of string t so that all characters are from lowest to highest or a to z.
6. Loop through both copies of strings s and t.
7. Handle edge case when character i in copy of string s doesn't match copy of string t.
8. Return out false as the strings do not contain the same number of characters.
9. Return out true as all characters in both string are identical. 

---

## 💻 C++ Implementation

```cpp
#include <algorithm>
#include <string>

class Solution {
public:
    bool isAnagram(string s, string t) {
        if(s.size() != t.size())
            return false;

        std::string alphaS = s, alphaT = t;
        std::sort(alphaS.begin(), alphaS.end());
        std::sort(alphaT.begin(), alphaT.end());

        for(int i = 0; i < alphaS.size(); i++)
            if(alphaS[i] != alphaT[i])
                return false;

        return true;
    }
};
```

---

## 📊 Complexity Analysis

Time Complexity: `O(nlogn)` — Sorting the strings using the built in sort in alorithm takes `nlogn` causing the highest time to complete of `nlogn` + `n` which will condense to `nlogn`.

Space Complexity: `O(n)` — In the worst-case scenario, we duplicated string s and t of `N` elements in seperate strings causing a 2 multiplier on the equation which becomes `2(n)` which will condense to `n`

---

## 🧪 Test Case Results & Benchmarks

| Metric | Result | Benchmark Details |
| :--- | :--- | :--- |
| **Status** | Accepted | 37/37 Test Cases Passed |
| **Runtime** | `23 ms` | Beats `100.00%` of C++ submissions |
| **Memory** | `108.6 MB` | Beats `93.03%` of C++ submissions |

---

## 🔄 Revision History & Notes

| Version | Date | Approach | Notes / Bottlenecks |
| :---: | :---: | :--- | :--- |
| **v1.0** | 2026-11-02 | Linear Sort Compare `O(nlogn)` | Too slow on large inputs / large space usage on large sets. |