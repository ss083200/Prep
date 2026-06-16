# Google — Design, Stack, Heap & Priority Queue (15 Problems)

---

## Problem 73: LRU Cache (LC #146) ⭐⭐⭐⭐⭐

**Frequency:** #1 most asked design problem at Google

### Problem
Implement LRU cache: get(key) and put(key, value) both O(1).

### Intuition
> "HashMap for O(1) lookup + Doubly Linked List for O(1) recency ordering. Most recently used → head. Evict from tail."

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY doubly linked list?                                         ║
║                                                                  ║
║  Need: O(1) remove from middle + O(1) add to front              ║
║  • Singly linked: removing needs previous pointer → O(N) scan   ║
║  • Doubly linked: node knows prev and next → O(1) detach        ║
║                                                                  ║
║  map: key → Node*     DLL: Head ↔ A ↔ B ↔ C ↔ Tail            ║
║                              ↑ MRU        LRU ↑                  ║
╚══════════════════════════════════════════════════════════════════╝
```

```cpp
class LRUCache {
    struct Node { int key, val; Node *prev, *next; };
    int capacity;
    unordered_map<int, Node*> map;
    Node *head, *tail;
    
    void addToFront(Node* node) {
        node->next = head->next; node->prev = head;
        head->next->prev = node; head->next = node;
    }
    void removeNode(Node* node) {
        node->prev->next = node->next; node->next->prev = node->prev;
    }
public:
    LRUCache(int cap) : capacity(cap) {
        head = new Node(); tail = new Node();
        head->next = tail; tail->prev = head;
    }
    
    int get(int key) {
        if (!map.count(key)) return -1;
        Node* node = map[key];
        removeNode(node); addToFront(node);
        return node->val;
    }
    
    void put(int key, int value) {
        if (map.count(key)) {
            Node* node = map[key];
            node->val = value;
            removeNode(node); addToFront(node);
        } else {
            if (map.size() == capacity) {
                Node* lru = tail->prev;
                removeNode(lru); map.erase(lru->key);
                delete lru;
            }
            Node* node = new Node{key, value, nullptr, nullptr};
            addToFront(node); map[key] = node;
        }
    }
};
```

---

## Problem 74: LFU Cache (LC #460) ⭐⭐⭐⭐⭐

### Intuition
> "Three maps: key→value, key→freq, freq→ordered_set_of_keys. Track minFreq. Evict from minFreq's oldest key."

```cpp
class LFUCache {
    int capacity, minFreq;
    unordered_map<int, pair<int,int>> keyValFreq;  // key → (val, freq)
    unordered_map<int, list<int>> freqList;         // freq → list of keys (LRU order)
    unordered_map<int, list<int>::iterator> keyIter; // key → position in freqList
    
public:
    LFUCache(int cap) : capacity(cap), minFreq(0) {}
    
    int get(int key) {
        if (!keyValFreq.count(key)) return -1;
        touch(key);
        return keyValFreq[key].first;
    }
    
    void put(int key, int value) {
        if (capacity <= 0) return;
        if (keyValFreq.count(key)) { keyValFreq[key].first = value; touch(key); return; }
        if (keyValFreq.size() == capacity) {
            int evict = freqList[minFreq].back();
            freqList[minFreq].pop_back();
            if (freqList[minFreq].empty()) freqList.erase(minFreq);
            keyValFreq.erase(evict); keyIter.erase(evict);
        }
        keyValFreq[key] = {value, 1}; minFreq = 1;
        freqList[1].push_front(key); keyIter[key] = freqList[1].begin();
    }
    
    void touch(int key) {
        int freq = keyValFreq[key].second;
        freqList[freq].erase(keyIter[key]);
        if (freqList[freq].empty()) { freqList.erase(freq); if (minFreq == freq) minFreq++; }
        keyValFreq[key].second++;
        freqList[freq+1].push_front(key);
        keyIter[key] = freqList[freq+1].begin();
    }
};
```

---

## Problem 75: Find Median from Data Stream (LC #295) ⭐⭐⭐⭐⭐

### Intuition
> "Two heaps: maxHeap (left half) and minHeap (right half). Balance so maxHeap.size() == minHeap.size() or maxHeap has one more. Median = maxHeap.top() or average of tops."

```
╔══════════════════════════════════════════════════════════════╗
║  maxHeap (left half)  |  minHeap (right half)              ║
║  [1, 2, 3]           |  [4, 5, 6]                         ║
║  top = 3             |  top = 4                             ║
║                                                              ║
║  Median = (3 + 4) / 2 = 3.5                                ║
║                                                              ║
║  Invariant: all elements in maxHeap ≤ all in minHeap       ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
class MedianFinder {
    priority_queue<int> maxHeap;                             // Left half
    priority_queue<int, vector<int>, greater<>> minHeap;    // Right half
public:
    void addNum(int num) {
        maxHeap.push(num);
        minHeap.push(maxHeap.top()); maxHeap.pop();
        if (minHeap.size() > maxHeap.size()) { maxHeap.push(minHeap.top()); minHeap.pop(); }
    }
    
    double findMedian() {
        return maxHeap.size() > minHeap.size() ? maxHeap.top() : (maxHeap.top() + minHeap.top()) / 2.0;
    }
};
```

---

## Problem 76: Task Scheduler (LC #621) ⭐⭐⭐⭐

### Intuition
> "Most frequent task determines the structure. Slots = (maxFreq - 1) × (n + 1) + countOfMaxFreqTasks. Answer = max(slots, total tasks)."

```cpp
int leastInterval(vector<char>& tasks, int n) {
    vector<int> freq(26, 0);
    for (char t : tasks) freq[t - 'A']++;
    int maxFreq = *max_element(freq.begin(), freq.end());
    int maxCount = count(freq.begin(), freq.end(), maxFreq);
    
    int slots = (maxFreq - 1) * (n + 1) + maxCount;
    return max(slots, (int)tasks.size());
}
```

---

## Problem 77: Sliding Window Maximum (LC #239) ⭐⭐⭐⭐⭐

**Monotonic Deque** — very frequently asked

### Intuition
> "Maintain a DECREASING deque of indices. Front = max in current window. Remove front if it's out of window. Remove back if it's smaller than current (can never be max)."

```
╔══════════════════════════════════════════════════════════════╗
║  nums = [1,3,-1,-3,5,3,6,7], k=3                          ║
║                                                              ║
║  Deque stores INDICES, values shown for clarity:            ║
║  i=0: deque=[1]                                             ║
║  i=1: deque=[3] (remove 1, smaller)                        ║
║  i=2: deque=[3,-1]  → window [1,3,-1] max=3               ║
║  i=3: deque=[3,-1,-3] → window [3,-1,-3] max=3            ║
║  i=4: deque=[5] (all smaller removed) → window max=5       ║
║                                                              ║
║  KEY: deque is always DECREASING → front is always max     ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> dq;  // Stores indices
    vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        while (!dq.empty() && dq.front() <= i - k) dq.pop_front();  // Out of window
        while (!dq.empty() && nums[dq.back()] <= nums[i]) dq.pop_back();  // Maintain decreasing
        dq.push_back(i);
        if (i >= k - 1) result.push_back(nums[dq.front()]);
    }
    return result;
}
```

---

## Problem 78: Decode String (LC #394) ⭐⭐⭐⭐

### Intuition
> "Stack-based: push count and current string when hitting '['. Pop and repeat when hitting ']'."

```cpp
string decodeString(string s) {
    stack<string> strStack;
    stack<int> numStack;
    string curr;
    int num = 0;
    
    for (char c : s) {
        if (isdigit(c)) num = num * 10 + (c - '0');
        else if (c == '[') { strStack.push(curr); numStack.push(num); curr = ""; num = 0; }
        else if (c == ']') {
            string tmp = curr;
            curr = strStack.top(); strStack.pop();
            int rep = numStack.top(); numStack.pop();
            while (rep--) curr += tmp;
        }
        else curr += c;
    }
    return curr;
}
```

---

## Problem 79: Daily Temperatures (LC #739) ⭐⭐⭐

**Monotonic Stack**

### Intuition
> "Stack of indices with DECREASING temperatures. When current temp > stack top, pop and compute wait days."

```cpp
vector<int> dailyTemperatures(vector<int>& temperatures) {
    int n = temperatures.size();
    vector<int> answer(n, 0);
    stack<int> st;
    
    for (int i = 0; i < n; i++) {
        while (!st.empty() && temperatures[i] > temperatures[st.top()]) {
            answer[st.top()] = i - st.top();
            st.pop();
        }
        st.push(i);
    }
    return answer;
}
```

---

## Problem 80: Merge K Sorted Lists (LC #23) ⭐⭐⭐⭐⭐

### Intuition
> "Min-heap of size K: always extract smallest head, advance that list."

```cpp
ListNode* mergeKLists(vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
    
    for (auto* list : lists) if (list) pq.push(list);
    ListNode dummy(0); ListNode* tail = &dummy;
    
    while (!pq.empty()) {
        ListNode* node = pq.top(); pq.pop();
        tail->next = node; tail = tail->next;
        if (node->next) pq.push(node->next);
    }
    return dummy.next;
}
```

| Time: O(N log K) | Space: O(K) |

---

## Problem 81: Min Stack (LC #155) ⭐⭐⭐

### Intuition
> "Each entry stores (value, current_min). Current min = min(val, previous min)."

```cpp
class MinStack {
    stack<pair<int,int>> st;  // (val, min_so_far)
public:
    void push(int val) { st.push({val, st.empty() ? val : min(val, st.top().second)}); }
    void pop() { st.pop(); }
    int top() { return st.top().first; }
    int getMin() { return st.top().second; }
};
```

---

## Problem 82: Top K Frequent Elements (LC #347) ⭐⭐⭐⭐

### Approach 1: Min-Heap O(N log K)
```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int n : nums) freq[n]++;
    
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    for (auto& [num, cnt] : freq) {
        pq.push({cnt, num});
        if (pq.size() > k) pq.pop();
    }
    
    vector<int> result;
    while (!pq.empty()) { result.push_back(pq.top().second); pq.pop(); }
    return result;
}
```

### Approach 2: Bucket Sort O(N) ⭐
```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int n : nums) freq[n]++;
    
    vector<vector<int>> buckets(nums.size() + 1);
    for (auto& [num, cnt] : freq) buckets[cnt].push_back(num);
    
    vector<int> result;
    for (int i = buckets.size()-1; i >= 0 && result.size() < k; i--)
        for (int num : buckets[i]) { result.push_back(num); if (result.size() == k) break; }
    return result;
}
```

---

## Problem 83: Reorganize String (LC #767) ⭐⭐⭐⭐

### Intuition
> "Max-heap by frequency. Alternate placing chars: take top, place it, hold it aside, place next top, put first back. If any char freq > (n+1)/2, impossible."

```cpp
string reorganizeString(string s) {
    vector<int> freq(26, 0);
    for (char c : s) freq[c-'a']++;
    
    priority_queue<pair<int,char>> pq;
    for (int i = 0; i < 26; i++) if (freq[i]) pq.push({freq[i], 'a'+i});
    
    string result;
    while (pq.size() > 1) {
        auto [cnt1, c1] = pq.top(); pq.pop();
        auto [cnt2, c2] = pq.top(); pq.pop();
        result += c1; result += c2;
        if (cnt1 > 1) pq.push({cnt1-1, c1});
        if (cnt2 > 1) pq.push({cnt2-1, c2});
    }
    if (!pq.empty()) {
        if (pq.top().first > 1) return "";
        result += pq.top().second;
    }
    return result;
}
```

---

## Problem 84: Meeting Rooms II (LC #253) ⭐⭐⭐⭐

### Intuition
> "Min-heap of end times = rooms in use. For each meeting: if start >= heap.top(), reuse that room (pop). Push new end time. Heap size = rooms needed."

```cpp
int minMeetingRooms(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    priority_queue<int, vector<int>, greater<>> pq;
    
    for (auto& i : intervals) {
        if (!pq.empty() && pq.top() <= i[0]) pq.pop();
        pq.push(i[1]);
    }
    return pq.size();
}
```

---

## Problem 85: Design Twitter (LC #355) ⭐⭐⭐⭐

### Intuition
> "Each user: list of tweets (with timestamp) + set of followees. getNewsFeed: merge k sorted lists (recent tweets from all followees) using min-heap."

```cpp
class Twitter {
    int time = 0;
    unordered_map<int, vector<pair<int,int>>> tweets;  // userId → [(time, tweetId)]
    unordered_map<int, unordered_set<int>> following;
    
public:
    void postTweet(int userId, int tweetId) { tweets[userId].push_back({time++, tweetId}); }
    
    vector<int> getNewsFeed(int userId) {
        auto cmp = [](auto& a, auto& b) { return a.first < b.first; };
        priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
        
        unordered_set<int> sources = following[userId];
        sources.insert(userId);
        for (int uid : sources)
            for (auto& [t, id] : tweets[uid]) pq.push({t, id});
        
        vector<int> feed;
        while (!pq.empty() && feed.size() < 10) { feed.push_back(pq.top().second); pq.pop(); }
        return feed;
    }
    
    void follow(int followerId, int followeeId) { following[followerId].insert(followeeId); }
    void unfollow(int followerId, int followeeId) { following[followerId].erase(followeeId); }
};
```

---

## Problem 86: Largest Rectangle in Histogram (LC #84) ⭐⭐⭐⭐⭐

### Intuition
> "Monotonic INCREASING stack of indices. When we encounter a shorter bar, pop and compute area — the popped bar can extend left to stack.top()+1 and right to current i-1."

```cpp
int largestRectangleArea(vector<int>& heights) {
    stack<int> st;
    int maxArea = 0;
    heights.push_back(0);  // Sentinel to flush stack
    
    for (int i = 0; i < heights.size(); i++) {
        while (!st.empty() && heights[st.top()] > heights[i]) {
            int h = heights[st.top()]; st.pop();
            int w = st.empty() ? i : i - st.top() - 1;
            maxArea = max(maxArea, h * w);
        }
        st.push(i);
    }
    return maxArea;
}
```

---

## Problem 87: Online Stock Span (LC #901) ⭐⭐⭐

**Monotonic Stack** — asked at Google

```cpp
class StockSpanner {
    stack<pair<int,int>> st;  // (price, span)
public:
    int next(int price) {
        int span = 1;
        while (!st.empty() && st.top().first <= price) {
            span += st.top().second;
            st.pop();
        }
        st.push({price, span});
        return span;
    }
};
```
