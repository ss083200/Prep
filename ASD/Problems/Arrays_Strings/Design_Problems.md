# Design Problems — LRU Cache / Min Stack / Trie / Twitter

**Pattern:** Design / Data Structure  
**Difficulty:** Medium-Hard  
**Companies:** Google, Amazon, Meta, Microsoft  

---

## LRU Cache (LC #146)

### Deep Intuition

> "HashMap for O(1) lookup + Doubly Linked List for O(1) insertion/removal ordering. Most recently used = head. Evict from tail."

```cpp
class LRUCache {
    struct Node {
        int key, val;
        Node *prev, *next;
        Node(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
    };
    
    int cap;
    unordered_map<int, Node*> cache;
    Node *head, *tail;  // Dummy sentinels
    
    void remove(Node* n) { n->prev->next = n->next; n->next->prev = n->prev; }
    void addFront(Node* n) {
        n->next = head->next; n->prev = head;
        head->next->prev = n; head->next = n;
    }
    
public:
    LRUCache(int capacity) : cap(capacity) {
        head = new Node(0,0); tail = new Node(0,0);
        head->next = tail; tail->prev = head;
    }
    
    int get(int key) {
        if (!cache.count(key)) return -1;
        Node* n = cache[key];
        remove(n); addFront(n);  // Move to front
        return n->val;
    }
    
    void put(int key, int value) {
        if (cache.count(key)) {
            Node* n = cache[key];
            n->val = value;
            remove(n); addFront(n);
        } else {
            if (cache.size() == cap) {
                Node* lru = tail->prev;
                remove(lru); cache.erase(lru->key);
                delete lru;
            }
            Node* n = new Node(key, value);
            addFront(n); cache[key] = n;
        }
    }
};
```

---

## Min Stack (LC #155)

### Intuition
> "Each stack entry stores {value, current_minimum}. When pushing, new min = min(val, previous top's min)."

```cpp
class MinStack {
    stack<pair<int,int>> st;  // {value, min_so_far}
public:
    void push(int val) {
        int newMin = st.empty() ? val : min(val, st.top().second);
        st.push({val, newMin});
    }
    void pop() { st.pop(); }
    int top() { return st.top().first; }
    int getMin() { return st.top().second; }
};
```

---

## Implement Trie (LC #208)

```cpp
class Trie {
    struct TrieNode {
        TrieNode* children[26] = {};
        bool isEnd = false;
    };
    TrieNode* root;
    
public:
    Trie() { root = new TrieNode(); }
    
    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode();
            node = node->children[c-'a'];
        }
        node->isEnd = true;
    }
    
    bool search(string word) {
        TrieNode* node = find(word);
        return node && node->isEnd;
    }
    
    bool startsWith(string prefix) {
        return find(prefix) != nullptr;
    }
    
private:
    TrieNode* find(string& s) {
        TrieNode* node = root;
        for (char c : s) {
            if (!node->children[c-'a']) return nullptr;
            node = node->children[c-'a'];
        }
        return node;
    }
};
```

---

## Design Add and Search Words (LC #211) — Trie + DFS for '.'

```cpp
class WordDictionary {
    struct TrieNode {
        TrieNode* children[26] = {};
        bool isEnd = false;
    };
    TrieNode* root;
    
public:
    WordDictionary() { root = new TrieNode(); }
    
    void addWord(string word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode();
            node = node->children[c-'a'];
        }
        node->isEnd = true;
    }
    
    bool search(string word) { return dfs(word, 0, root); }
    
    bool dfs(string& word, int i, TrieNode* node) {
        if (!node) return false;
        if (i == word.size()) return node->isEnd;
        
        if (word[i] == '.') {
            for (int j = 0; j < 26; j++)
                if (dfs(word, i + 1, node->children[j])) return true;
            return false;
        }
        return dfs(word, i + 1, node->children[word[i] - 'a']);
    }
};
```

---

## Design Twitter (LC #355)

```cpp
class Twitter {
    int timestamp = 0;
    unordered_map<int, unordered_set<int>> follows;
    unordered_map<int, vector<pair<int,int>>> tweets;  // userId → [{time, tweetId}]
    
public:
    void postTweet(int userId, int tweetId) {
        tweets[userId].push_back({timestamp++, tweetId});
    }
    
    vector<int> getNewsFeed(int userId) {
        // Max-heap of recent tweets from user + followees
        auto cmp = [](pair<int,int>& a, pair<int,int>& b) { return a.first < b.first; };
        priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
        
        // Add user's own tweets
        for (auto& t : tweets[userId]) pq.push(t);
        for (int followee : follows[userId])
            for (auto& t : tweets[followee]) pq.push(t);
        
        vector<int> feed;
        while (!pq.empty() && feed.size() < 10) {
            feed.push_back(pq.top().second);
            pq.pop();
        }
        return feed;
    }
    
    void follow(int followerId, int followeeId) {
        if (followerId != followeeId) follows[followerId].insert(followeeId);
    }
    void unfollow(int followerId, int followeeId) {
        follows[followerId].erase(followeeId);
    }
};
```

---

## Time-Based Key-Value Store (LC #981)

### Intuition
> "For each key, store list of (timestamp, value). get() = binary search for largest timestamp ≤ target."

```cpp
class TimeMap {
    unordered_map<string, vector<pair<int,string>>> store;
public:
    void set(string key, string value, int timestamp) {
        store[key].push_back({timestamp, value});
    }
    
    string get(string key, int timestamp) {
        if (!store.count(key)) return "";
        auto& vec = store[key];
        
        int lo = 0, hi = vec.size() - 1, ans = -1;
        while (lo <= hi) {
            int mid = (lo + hi) / 2;
            if (vec[mid].first <= timestamp) { ans = mid; lo = mid + 1; }
            else hi = mid - 1;
        }
        return ans >= 0 ? vec[ans].second : "";
    }
};
```
