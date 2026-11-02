# [0217] Contains Duplicate

* **Difficulty:** 🟢 Easy 
* **LeetCode Link:** [LeetCode #217](https://leetcode.com/problems/contains-duplicate/)
* **Category:** Arrays & Hashing
* **Source File:** [`arrays_and_hashing/0217_contains_duplicate.cpp`](../../Repos/data-structures-algorithms/Arrays_and_Hashing/0217_contains_duplicate.cpp)
* **Status:** 🟢 Solved

---

## 💡 Intuition & Core Concept

> The key goal here is to find another value similar to what we currently have previously seen. This can be more definitly used with a unorderd_set because a set uses the value as the index. If the index is in there, then we have used it already and therefore we have a duplicate.

* **Key Observation:** Need to see if an index is in the original vector.
* **Pattern Recognition:** Hash Table

---

## 🚀 Algorithmic Approach

1. Initialize a blank unordered_set
2. Iterate through the array with values to find duplicates
3. Handle case when duplicate is found i.e. is an index in unordered_set
4. Return out of method with true statement
5. Otherwise input the value as an index in the unordered_map
6. Handle case where no duplicates are found
7. Return out of method with false statement

---

## 💻 C++ Implementation

```cpp
#include <vector>
#include <unordered_set>

class Solution {
public:
    bool hasDuplicate(const std::vector<int>& nums) const {
        std::unordered_set<int> seen;
        for (int num : nums) {
            if(seen.count(num))
                return true;
            seen.insert(num);
        }
        return false;
    }
};
```

---

## 📊 Complexity Analysis

Time Complexity: `O(N)` — Single pass through the array. Hash table lookups operate in `O(1)` average time.

Space Complexity: `O(N)` — In the worst-case scenario, we store `N` elements in the unordered set or hash table.

---

## 🧪 Test Case Results & Benchmarks

| Metric | Result | Benchmark Details |
| :--- | :--- | :--- |
| **Status** | Accepted | 34/34 Test Cases Passed |
| **Runtime** | `13 ms` | Beats `100.00%` of C++ submissions |
| **Memory** | `111.2 MB` | Beats `65.96%` of C++ submissions |

---

## 🔄 Revision History & Notes

| Version | Date | Approach | Notes / Bottlenecks |
| :---: | :---: | :--- | :--- |
| **v1.0** | 2026-11-01 | Single-Pass Unordered Set `O(N)` | Optimal space/time balance achieved. |