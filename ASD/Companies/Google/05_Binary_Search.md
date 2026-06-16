# Google — Binary Search (10 Problems)

---

## Problem 63: Median of Two Sorted Arrays (LC #4) ⭐⭐⭐⭐⭐

**Frequency:** Top 3 hardest Google questions — tests binary search mastery

### Problem
Find median of two sorted arrays in O(log(m+n)).

### Intuition
> "Binary search on the PARTITION point of the smaller array. If we put i elements from nums1 and j elements from nums2 in the left half (i+j = half), then left half ≤ right half means we found the correct partition."

```
╔══════════════════════════════════════════════════════════════════╗
║  nums1: [1, 3, | 8, 9]    partition at i=2                     ║
║  nums2: [2, | 5, 6, 7]    partition at j=1 (j = half - i)     ║
║                                                                  ║
║  Left half: [1, 3, 2]     Right half: [8, 9, 5, 6, 7]         ║
║                                                                  ║
║  Valid partition if:                                             ║
║  • nums1[i-1] <= nums2[j]    (3 <= 5 ✓)                       ║
║  • nums2[j-1] <= nums1[i]    (2 <= 8 ✓)                       ║
║                                                                  ║
║  If nums1[i-1] > nums2[j]: move i LEFT (too many from nums1)   ║
║  If nums2[j-1] > nums1[i]: move i RIGHT (too few from nums1)   ║
║                                                                  ║
║  Binary search on i in [0, m] where m = min(size1, size2)       ║
╚══════════════════════════════════════════════════════════════════╝
```

```cpp
double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
    if (nums1.size() > nums2.size()) swap(nums1, nums2);
    int m = nums1.size(), n = nums2.size();
    int lo = 0, hi = m, half = (m + n + 1) / 2;
    
    while (lo <= hi) {
        int i = (lo + hi) / 2;
        int j = half - i;
        
        int left1  = (i > 0) ? nums1[i-1] : INT_MIN;
        int right1 = (i < m) ? nums1[i]   : INT_MAX;
        int left2  = (j > 0) ? nums2[j-1] : INT_MIN;
        int right2 = (j < n) ? nums2[j]   : INT_MAX;
        
        if (left1 <= right2 && left2 <= right1) {
            if ((m + n) % 2 == 1) return max(left1, left2);
            return (max(left1, left2) + min(right1, right2)) / 2.0;
        } else if (left1 > right2) hi = i - 1;
        else lo = i + 1;
    }
    return 0.0;
}
```

| Time: O(log(min(m,n))) | Space: O(1) |

---

## Problem 64: Capacity To Ship Packages (LC #1011) ⭐⭐⭐⭐

### Intuition
> "Binary search on the ANSWER (ship capacity). For a given capacity, greedily check if we can ship within D days. min = max(weights), max = sum(weights)."

```
╔══════════════════════════════════════════════════════════════╗
║  Pattern: "Binary Search on Answer"                         ║
║                                                              ║
║  When to use:                                                ║
║  1. Answer has a range [lo, hi]                             ║
║  2. For a given answer, we can CHECK feasibility in O(N)    ║
║  3. Feasibility is monotonic (if X works, X+1 also works)  ║
║                                                              ║
║  Template: binary search on answer + greedy feasibility     ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
int shipWithinDays(vector<int>& weights, int days) {
    int lo = *max_element(weights.begin(), weights.end());
    int hi = accumulate(weights.begin(), weights.end(), 0);
    
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canShip(weights, days, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

bool canShip(vector<int>& weights, int days, int cap) {
    int daysNeeded = 1, currLoad = 0;
    for (int w : weights) {
        if (currLoad + w > cap) { daysNeeded++; currLoad = 0; }
        currLoad += w;
    }
    return daysNeeded <= days;
}
```

---

## Problem 65: Split Array Largest Sum (LC #410) ⭐⭐⭐⭐⭐

### Intuition
> "Exact same pattern as Capacity to Ship! Binary search on the maximum sum. For a given max sum, greedily count splits needed."

```cpp
int splitArray(vector<int>& nums, int k) {
    int lo = *max_element(nums.begin(), nums.end());
    int hi = accumulate(nums.begin(), nums.end(), 0);
    
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        int splits = 1, currSum = 0;
        for (int num : nums) {
            if (currSum + num > mid) { splits++; currSum = 0; }
            currSum += num;
        }
        if (splits <= k) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

---

## Problem 66: Search in Rotated Sorted Array (LC #33) ⭐⭐⭐⭐

### Intuition
> "One half is always sorted. Determine WHICH half is sorted, then check if target is in that half."

```cpp
int search(vector<int>& nums, int target) {
    int lo = 0, hi = nums.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        
        if (nums[lo] <= nums[mid]) {  // Left half sorted
            if (target >= nums[lo] && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {  // Right half sorted
            if (target > nums[mid] && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

---

## Problem 67: Koko Eating Bananas (LC #875) ⭐⭐⭐⭐

### Intuition
> "Binary search on eating speed k. For speed k, hours = Σ ceil(pile/k). Find min k where hours ≤ H."

```cpp
int minEatingSpeed(vector<int>& piles, int h) {
    int lo = 1, hi = *max_element(piles.begin(), piles.end());
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        long hours = 0;
        for (int p : piles) hours += (p + mid - 1) / mid;
        if (hours <= h) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

---

## Problem 68: Find Peak Element (LC #162) ⭐⭐⭐

### Intuition
> "If nums[mid] < nums[mid+1], peak is to the RIGHT (ascending slope). Otherwise peak is to the LEFT (or at mid). Always converges because edges are -∞."

```cpp
int findPeakElement(vector<int>& nums) {
    int lo = 0, hi = nums.size() - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] < nums[mid + 1]) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

---

## Problem 69: Aggressive Cows / Magnetic Balls ⭐⭐⭐⭐

### Intuition
> "Binary search on minimum distance between any two cows. For a given distance d, greedily place cows."

```cpp
int aggressiveCows(vector<int>& stalls, int k) {
    sort(stalls.begin(), stalls.end());
    int lo = 1, hi = stalls.back() - stalls.front();
    
    while (lo < hi) {
        int mid = lo + (hi - lo + 1) / 2;  // Upper binary search
        if (canPlace(stalls, k, mid)) lo = mid;
        else hi = mid - 1;
    }
    return lo;
}

bool canPlace(vector<int>& stalls, int k, int minDist) {
    int count = 1, lastPos = stalls[0];
    for (int i = 1; i < stalls.size(); i++) {
        if (stalls[i] - lastPos >= minDist) { count++; lastPos = stalls[i]; }
    }
    return count >= k;
}
```

---

## Problem 70: Minimize Max Distance to Gas Station (LC #774) ⭐⭐⭐⭐

### Intuition
> "Binary search on distance (floating point). For distance d, count how many stations needed: for each gap, ceil(gap/d) - 1 additional stations."

```cpp
double minmaxGasDist(vector<int>& stations, int k) {
    double lo = 0, hi = 1e8;
    while (hi - lo > 1e-6) {
        double mid = (lo + hi) / 2;
        int count = 0;
        for (int i = 0; i < stations.size()-1; i++)
            count += (int)((stations[i+1] - stations[i]) / mid);
        if (count <= k) hi = mid;
        else lo = mid;
    }
    return lo;
}
```

---

## Problem 71: Time Based Key-Value Store (LC #981) ⭐⭐⭐⭐

**Frequently asked at Google**

### Intuition
> "Store (timestamp, value) pairs per key. For get(), binary search for largest timestamp ≤ given timestamp."

```cpp
class TimeMap {
    unordered_map<string, vector<pair<int, string>>> store;
public:
    void set(string key, string value, int timestamp) {
        store[key].push_back({timestamp, value});
    }
    
    string get(string key, int timestamp) {
        if (!store.count(key)) return "";
        auto& vec = store[key];
        int lo = 0, hi = vec.size() - 1, ans = -1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (vec[mid].first <= timestamp) { ans = mid; lo = mid + 1; }
            else hi = mid - 1;
        }
        return ans == -1 ? "" : vec[ans].second;
    }
};
```

---

## Problem 72: Snapshot Array (LC #1146) ⭐⭐⭐⭐

**Google-specific design + binary search**

### Intuition
> "Don't copy entire array per snapshot. For each index, store (snap_id, value) pairs. On get(), binary search for the latest snap_id ≤ requested."

```cpp
class SnapshotArray {
    vector<vector<pair<int,int>>> data;  // data[idx] = [(snap_id, val)]
    int snapId = 0;
public:
    SnapshotArray(int length) : data(length) {
        for (auto& v : data) v.push_back({0, 0});
    }
    
    void set(int index, int val) {
        if (data[index].back().first == snapId) data[index].back().second = val;
        else data[index].push_back({snapId, val});
    }
    
    int snap() { return snapId++; }
    
    int get(int index, int snap_id) {
        auto& vec = data[index];
        int lo = 0, hi = vec.size() - 1, ans = 0;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (vec[mid].first <= snap_id) { ans = mid; lo = mid + 1; }
            else hi = mid - 1;
        }
        return vec[ans].second;
    }
};
```
