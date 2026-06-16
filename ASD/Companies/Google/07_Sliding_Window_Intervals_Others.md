# Google — Sliding Window, Intervals, Backtracking & Others (28 Problems)

---

## SLIDING WINDOW (8 Problems)

---

## Problem 88: Minimum Window Substring (LC #76) ⭐⭐⭐⭐⭐

**Frequency:** Top 5 at Google

**Example:**
```
Input:  s="ADOBECODEBANC", t="ABC"
Output: "BANC"  (length 4)

Input:  s="aa", t="aa"
Output: "aa"
```

### Approach 1: Brute Force O(N² × M)
> "Check all substrings, verify each contains all chars of t."
```cpp
string minWindow(string s, string t) {
    unordered_map<char,int> need;
    for (char c : t) need[c]++;
    string result = "";
    for (int i = 0; i < s.size(); i++) {
        unordered_map<char,int> window;
        for (int j = i; j < s.size(); j++) {
            window[s[j]]++;
            bool valid = true;
            for (auto& [c,cnt] : need) if (window[c] < cnt) { valid=false; break; }
            if (valid && (result.empty() || j-i+1 < result.size())) result = s.substr(i, j-i+1);
        }
    }
    return result;
}
```

### Approach 2: Sliding Window O(N + M) ⭐
### Intuition
> "Expand right to include all chars of t. Once valid, SHRINK left to find minimum. Track 'formed' count vs 'required' count."

```
╔══════════════════════════════════════════════════════════════════╗
║  s = "ADOBECODEBANC", t = "ABC"                                ║
║                                                                  ║
║  Expand until window has A, B, C:                               ║
║  [ADOBEC]ODEBANC  → valid! shrink left                         ║
║  A[DOBEC]ODEBANC  → lost A, invalid → expand again             ║
║  A[DOBECODEBA]NC  → valid! shrink...                            ║
║  ADOBECODE[BANC]  → valid! len=4 is best                       ║
║                                                                  ║
║  KEY: "formed" = # of chars whose window_count >= t_count       ║
║  Once formed == required (# unique chars in t), window valid    ║
╚══════════════════════════════════════════════════════════════════╝
```

```cpp
string minWindow(string s, string t) {
    unordered_map<char, int> need, window;
    for (char c : t) need[c]++;
    
    int left = 0, formed = 0, required = need.size();
    int minLen = INT_MAX, minStart = 0;
    
    for (int right = 0; right < s.size(); right++) {
        window[s[right]]++;
        if (need.count(s[right]) && window[s[right]] == need[s[right]]) formed++;
        
        while (formed == required) {
            if (right - left + 1 < minLen) { minLen = right - left + 1; minStart = left; }
            window[s[left]]--;
            if (need.count(s[left]) && window[s[left]] < need[s[left]]) formed--;
            left++;
        }
    }
    return minLen == INT_MAX ? "" : s.substr(minStart, minLen);
}
```

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(N²×M) | O(M) |
| Sliding Window | O(N+M) | O(M) ⭐ |

**Similar:** Permutation in String (LC #567), Find All Anagrams (LC #438)

---

## Problem 89: Longest Repeating Character Replacement (LC #424) ⭐⭐⭐⭐

### Intuition
> "Window is valid if (window_size - maxFreq) ≤ k. maxFreq = count of most frequent char in window. We need at most k replacements for the rest."

```cpp
int characterReplacement(string s, int k) {
    vector<int> count(26, 0);
    int left = 0, maxFreq = 0, result = 0;
    
    for (int right = 0; right < s.size(); right++) {
        maxFreq = max(maxFreq, ++count[s[right] - 'A']);
        while (right - left + 1 - maxFreq > k) count[s[left++] - 'A']--;
        result = max(result, right - left + 1);
    }
    return result;
}
```

---

## Problem 90: Maximum Points You Can Obtain from Cards (LC #1423) ⭐⭐⭐⭐

**Google frequently asked 2023-2025**

### Intuition
> "Taking k cards from ends = leaving a window of (n-k) cards in the middle. Minimize the middle sum → maximize taken sum."

```cpp
int maxScore(vector<int>& cardPoints, int k) {
    int n = cardPoints.size(), windowSize = n - k;
    int totalSum = accumulate(cardPoints.begin(), cardPoints.end(), 0);
    int windowSum = accumulate(cardPoints.begin(), cardPoints.begin() + windowSize, 0);
    int minWindow = windowSum;
    
    for (int i = windowSize; i < n; i++) {
        windowSum += cardPoints[i] - cardPoints[i - windowSize];
        minWindow = min(minWindow, windowSum);
    }
    return totalSum - minWindow;
}
```

---

## Problem 91: Fruit Into Baskets (LC #904) ⭐⭐⭐

### Intuition
> "Longest subarray with at most 2 distinct elements. Sliding window with frequency map."

```cpp
int totalFruit(vector<int>& fruits) {
    unordered_map<int, int> basket;
    int left = 0, maxLen = 0;
    for (int right = 0; right < fruits.size(); right++) {
        basket[fruits[right]]++;
        while (basket.size() > 2) {
            if (--basket[fruits[left]] == 0) basket.erase(fruits[left]);
            left++;
        }
        maxLen = max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

---

## Problem 92: Minimum Penalty for a Shop (LC #2483) ⭐⭐⭐⭐

**Google 2024 — recently asked**

### Intuition
> "Prefix sum approach: for each closing time, penalty = customers that come AFTER (suffix Y count) + empty hours BEFORE (prefix N count)."

```cpp
int bestClosingTime(string customers) {
    int n = customers.size();
    int suffixY = count(customers.begin(), customers.end(), 'Y');
    int prefixN = 0, minPenalty = suffixY, bestHour = 0;
    
    for (int i = 0; i < n; i++) {
        if (customers[i] == 'N') prefixN++;
        else suffixY--;
        int penalty = prefixN + suffixY;
        if (penalty < minPenalty) { minPenalty = penalty; bestHour = i + 1; }
    }
    return bestHour;
}
```

---

## Problem 93: Minimum Number of Flips to Make Binary String Alternating (LC #1888) ⭐⭐⭐⭐

```cpp
int minFlips(string s) {
    int n = s.size();
    s += s;  // Handle circular with doubling
    string alt1, alt2;
    for (int i = 0; i < 2*n; i++) { alt1 += (i%2 == 0) ? '0' : '1'; alt2 += (i%2 == 0) ? '1' : '0'; }
    
    int diff1 = 0, diff2 = 0, result = n;
    for (int i = 0; i < 2*n; i++) {
        if (s[i] != alt1[i]) diff1++;
        if (s[i] != alt2[i]) diff2++;
        if (i >= n) {
            if (s[i-n] != alt1[i-n]) diff1--;
            if (s[i-n] != alt2[i-n]) diff2--;
        }
        if (i >= n-1) result = min(result, min(diff1, diff2));
    }
    return result;
}
```

---

## Problem 94: Subarrays with K Different Integers (LC #992) ⭐⭐⭐⭐

### Intuition
> "Exactly K = atMost(K) - atMost(K-1). atMost(K) is standard sliding window."

```cpp
int subarraysWithKDistinct(vector<int>& nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}

int atMost(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    int left = 0, count = 0;
    for (int right = 0; right < nums.size(); right++) {
        if (freq[nums[right]]++ == 0) k--;
        while (k < 0) { if (--freq[nums[left]] == 0) k++; left++; }
        count += right - left + 1;
    }
    return count;
}
```

---

## Problem 95: Minimum Domino Rotations (LC #1007) ⭐⭐⭐

```cpp
int minDominoRotations(vector<int>& tops, vector<int>& bottoms) {
    int n = tops.size();
    for (int target : {tops[0], bottoms[0]}) {
        int rotTop = 0, rotBot = 0;
        bool possible = true;
        for (int i = 0; i < n; i++) {
            if (tops[i] != target && bottoms[i] != target) { possible = false; break; }
            if (tops[i] != target) rotTop++;
            if (bottoms[i] != target) rotBot++;
        }
        if (possible) return min(rotTop, rotBot);
    }
    return -1;
}
```

---

## INTERVALS (6 Problems)

---

## Problem 96: Merge Intervals (LC #56) ⭐⭐⭐⭐

### Intuition
> "Sort by start. If current overlaps with last merged (start ≤ prev.end), extend. Otherwise new interval."

```cpp
vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> merged;
    for (auto& i : intervals) {
        if (merged.empty() || merged.back()[1] < i[0]) merged.push_back(i);
        else merged.back()[1] = max(merged.back()[1], i[1]);
    }
    return merged;
}
```

---

## Problem 97: Insert Interval (LC #57) ⭐⭐⭐⭐

### Intuition
> "Three phases: (1) add all before new, (2) merge overlapping with new, (3) add all after."

```cpp
vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
    vector<vector<int>> result;
    int i = 0, n = intervals.size();
    while (i < n && intervals[i][1] < newInterval[0]) result.push_back(intervals[i++]);
    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = min(newInterval[0], intervals[i][0]);
        newInterval[1] = max(newInterval[1], intervals[i][1]);
        i++;
    }
    result.push_back(newInterval);
    while (i < n) result.push_back(intervals[i++]);
    return result;
}
```

---

## Problem 98: Non-overlapping Intervals (LC #435) ⭐⭐⭐

### Intuition
> "Sort by END time. Greedy: keep intervals that end earliest (leave room for more). Count removals."

```cpp
int eraseOverlapIntervals(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end(), [](auto& a, auto& b){ return a[1] < b[1]; });
    int end = intervals[0][1], removals = 0;
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] < end) removals++;
        else end = intervals[i][1];
    }
    return removals;
}
```

---

## Problem 99: Meeting Rooms (LC #252) ⭐⭐⭐

```cpp
bool canAttendMeetings(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    for (int i = 1; i < intervals.size(); i++)
        if (intervals[i][0] < intervals[i-1][1]) return false;
    return true;
}
```

---

## Problem 100: Interval List Intersections (LC #986) ⭐⭐⭐

```cpp
vector<vector<int>> intervalIntersection(vector<vector<int>>& A, vector<vector<int>>& B) {
    vector<vector<int>> result;
    int i = 0, j = 0;
    while (i < A.size() && j < B.size()) {
        int lo = max(A[i][0], B[j][0]), hi = min(A[i][1], B[j][1]);
        if (lo <= hi) result.push_back({lo, hi});
        if (A[i][1] < B[j][1]) i++;
        else j++;
    }
    return result;
}
```

---

## Problem 101: My Calendar I (LC #729) ⭐⭐⭐

**Google-specific** — asked frequently

```cpp
class MyCalendar {
    map<int, int> events;  // start → end (sorted by start)
public:
    bool book(int start, int end) {
        auto it = events.lower_bound(start);
        if (it != events.end() && it->first < end) return false;
        if (it != events.begin() && prev(it)->second > start) return false;
        events[start] = end;
        return true;
    }
};
```

---

## BACKTRACKING (5 Problems)

---

## Problem 102: N-Queens (LC #51) ⭐⭐⭐⭐

### Intuition
> "Place queens row by row. Track columns, diagonals (row-col), anti-diagonals (row+col) used."

```cpp
vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> result;
    vector<string> board(n, string(n, '.'));
    unordered_set<int> cols, diags, antidiags;
    backtrack(0, n, board, cols, diags, antidiags, result);
    return result;
}

void backtrack(int row, int n, vector<string>& board, unordered_set<int>& cols,
               unordered_set<int>& diags, unordered_set<int>& antidiags, vector<vector<string>>& result) {
    if (row == n) { result.push_back(board); return; }
    for (int col = 0; col < n; col++) {
        if (cols.count(col) || diags.count(row-col) || antidiags.count(row+col)) continue;
        board[row][col] = 'Q';
        cols.insert(col); diags.insert(row-col); antidiags.insert(row+col);
        backtrack(row+1, n, board, cols, diags, antidiags, result);
        board[row][col] = '.';
        cols.erase(col); diags.erase(row-col); antidiags.erase(row+col);
    }
}
```

---

## Problem 103: Generate Parentheses (LC #22) ⭐⭐⭐⭐

### Intuition
> "At each step: add '(' if open < n, add ')' if close < open. Base case: length == 2n."

```cpp
vector<string> generateParenthesis(int n) {
    vector<string> result;
    string curr;
    backtrack(0, 0, n, curr, result);
    return result;
}

void backtrack(int open, int close, int n, string& curr, vector<string>& result) {
    if (curr.size() == 2 * n) { result.push_back(curr); return; }
    if (open < n) { curr += '('; backtrack(open+1, close, n, curr, result); curr.pop_back(); }
    if (close < open) { curr += ')'; backtrack(open, close+1, n, curr, result); curr.pop_back(); }
}
```

---

## Problem 104: Letter Combinations of a Phone Number (LC #17) ⭐⭐⭐

```cpp
vector<string> letterCombinations(string digits) {
    if (digits.empty()) return {};
    vector<string> mapping = {"","","abc","def","ghi","jkl","mno","pqrs","tuv","wxyz"};
    vector<string> result;
    string curr;
    backtrack(0, digits, mapping, curr, result);
    return result;
}

void backtrack(int idx, string& digits, vector<string>& mapping, string& curr, vector<string>& result) {
    if (idx == digits.size()) { result.push_back(curr); return; }
    for (char c : mapping[digits[idx]-'0']) {
        curr += c;
        backtrack(idx+1, digits, mapping, curr, result);
        curr.pop_back();
    }
}
```

---

## Problem 105: Combination Sum (LC #39) ⭐⭐⭐

```cpp
vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    vector<vector<int>> result;
    vector<int> curr;
    backtrack(0, candidates, target, curr, result);
    return result;
}

void backtrack(int start, vector<int>& cands, int remain, vector<int>& curr, vector<vector<int>>& result) {
    if (remain == 0) { result.push_back(curr); return; }
    for (int i = start; i < cands.size() && cands[i] <= remain; i++) {
        curr.push_back(cands[i]);
        backtrack(i, cands, remain - cands[i], curr, result);
        curr.pop_back();
    }
}
```

---

## Problem 106: Permutations (LC #46) ⭐⭐⭐

```cpp
vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> result;
    backtrack(nums, 0, result);
    return result;
}

void backtrack(vector<int>& nums, int start, vector<vector<int>>& result) {
    if (start == nums.size()) { result.push_back(nums); return; }
    for (int i = start; i < nums.size(); i++) {
        swap(nums[start], nums[i]);
        backtrack(nums, start + 1, result);
        swap(nums[start], nums[i]);
    }
}
```

---

## GREEDY & MATH (9 Problems)

---

## Problem 107: Minimum Number of Arrows to Burst Balloons (LC #452) ⭐⭐⭐

### Intuition
> "Sort by END. Shoot at each balloon's end — this hits as many overlapping balloons as possible."

```cpp
int findMinArrowShots(vector<vector<int>>& points) {
    sort(points.begin(), points.end(), [](auto& a, auto& b){ return a[1] < b[1]; });
    int arrows = 1, end = points[0][1];
    for (int i = 1; i < points.size(); i++) {
        if (points[i][0] > end) { arrows++; end = points[i][1]; }
    }
    return arrows;
}
```

---

## Problem 108: Gas Station (LC #134) ⭐⭐⭐

### Intuition
> "If total gas ≥ total cost, solution exists. Start from the station where running deficit is worst — that's the only valid start."

```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.size(); i++) {
        total += gas[i] - cost[i];
        tank += gas[i] - cost[i];
        if (tank < 0) { start = i + 1; tank = 0; }
    }
    return total >= 0 ? start : -1;
}
```

---

## Problem 109: Jump Game II (LC #45) ⭐⭐⭐⭐

### Intuition
> "BFS on array: each 'level' = range reachable with current jumps. When i exceeds current level end, jump++"

```cpp
int jump(vector<int>& nums) {
    int jumps = 0, currEnd = 0, farthest = 0;
    for (int i = 0; i < nums.size() - 1; i++) {
        farthest = max(farthest, i + nums[i]);
        if (i == currEnd) { jumps++; currEnd = farthest; }
    }
    return jumps;
}
```

---

## Problem 110: Maximum Number of Events (LC #1353) ⭐⭐⭐⭐

### Intuition
> "Greedy: for each day, attend the event that ENDS soonest (most urgent). Sort by start, use min-heap by end."

```cpp
int maxEvents(vector<vector<int>>& events) {
    sort(events.begin(), events.end());
    priority_queue<int, vector<int>, greater<>> pq;
    int i = 0, count = 0, day = 0;
    
    while (i < events.size() || !pq.empty()) {
        if (pq.empty()) day = events[i][0];
        while (i < events.size() && events[i][0] <= day) pq.push(events[i++][1]);
        while (!pq.empty() && pq.top() < day) pq.pop();
        if (!pq.empty()) { pq.pop(); count++; }
        day++;
    }
    return count;
}
```

---

## Problem 111: Optimal Account Balancing (LC #465) ⭐⭐⭐⭐⭐

**Google favorite** — NP-hard, backtracking

### Intuition
> "Compute net balance for each person. Need to settle all non-zero balances. Try settling first non-zero person with each other non-zero (opposite sign), recurse."

```cpp
int minTransfers(vector<vector<int>>& transactions) {
    unordered_map<int, int> balance;
    for (auto& t : transactions) { balance[t[0]] -= t[2]; balance[t[1]] += t[2]; }
    
    vector<int> debts;
    for (auto& [_, v] : balance) if (v != 0) debts.push_back(v);
    return solve(debts, 0);
}

int solve(vector<int>& debts, int start) {
    while (start < debts.size() && debts[start] == 0) start++;
    if (start == debts.size()) return 0;
    
    int result = INT_MAX;
    for (int i = start + 1; i < debts.size(); i++) {
        if (debts[i] * debts[start] < 0) {  // Opposite signs
            debts[i] += debts[start];
            result = min(result, 1 + solve(debts, start + 1));
            debts[i] -= debts[start];
        }
    }
    return result;
}
```

---

## Problem 112: Robot Bounded In Circle (LC #1041) ⭐⭐⭐

**Google specific**

### Intuition
> "After one cycle: if robot is back at origin OR not facing north, it's bounded."

```cpp
bool isRobotBounded(string instructions) {
    int x = 0, y = 0, dir = 0;  // 0=N,1=E,2=S,3=W
    int dx[] = {0, 1, 0, -1}, dy[] = {1, 0, -1, 0};
    
    for (char c : instructions) {
        if (c == 'G') { x += dx[dir]; y += dy[dir]; }
        else if (c == 'L') dir = (dir + 3) % 4;
        else dir = (dir + 1) % 4;
    }
    return (x == 0 && y == 0) || dir != 0;
}
```

---

## Problem 113: Maximum Points on a Line (LC #149) ⭐⭐⭐⭐

```cpp
int maxPoints(vector<vector<int>>& points) {
    int n = points.size(), result = 1;
    for (int i = 0; i < n; i++) {
        map<pair<int,int>, int> slopes;
        for (int j = i+1; j < n; j++) {
            int dx = points[j][0] - points[i][0], dy = points[j][1] - points[i][1];
            int g = __gcd(abs(dx), abs(dy));
            if (g) { dx /= g; dy /= g; }
            if (dx < 0) { dx = -dx; dy = -dy; }
            if (dx == 0) dy = abs(dy);
            result = max(result, ++slopes[{dx,dy}] + 1);
        }
    }
    return result;
}
```

---

## Problem 114: Valid Sudoku (LC #36) ⭐⭐⭐

```cpp
bool isValidSudoku(vector<vector<char>>& board) {
    vector<set<int>> rows(9), cols(9), boxes(9);
    for (int i = 0; i < 9; i++)
        for (int j = 0; j < 9; j++) {
            if (board[i][j] == '.') continue;
            int num = board[i][j] - '0';
            int box = (i/3)*3 + j/3;
            if (rows[i].count(num) || cols[j].count(num) || boxes[box].count(num)) return false;
            rows[i].insert(num); cols[j].insert(num); boxes[box].insert(num);
        }
    return true;
}
```

---

## Problem 115: Open the Lock (LC #752) ⭐⭐⭐⭐

**BFS on state space** — Classic Google

### Intuition
> "Each state = 4-digit combination. BFS from "0000" to target, avoiding deadends. 8 neighbors per state (each digit ±1)."

```cpp
int openLock(vector<string>& deadends, string target) {
    unordered_set<string> dead(deadends.begin(), deadends.end());
    if (dead.count("0000")) return -1;
    
    queue<string> q; q.push("0000");
    unordered_set<string> visited; visited.insert("0000");
    int steps = 0;
    
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            string curr = q.front(); q.pop();
            if (curr == target) return steps;
            for (int j = 0; j < 4; j++) {
                for (int d : {-1, 1}) {
                    string next = curr;
                    next[j] = (next[j] - '0' + d + 10) % 10 + '0';
                    if (!visited.count(next) && !dead.count(next)) {
                        visited.insert(next); q.push(next);
                    }
                }
            }
        }
        steps++;
    }
    return -1;
}
```
