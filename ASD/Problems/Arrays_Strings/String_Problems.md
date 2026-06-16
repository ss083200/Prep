# Group Anagrams / Valid Anagram / String Problems

**Pattern:** Hashing / String  
**Difficulty:** Easy-Medium  
**Companies:** Amazon, Google, Meta, Microsoft  

---

## Group Anagrams (LC #49)

### Intuition
> "Anagrams have same sorted characters OR same character frequency. Use sorted string as hash key."

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;
    for (auto& s : strs) {
        string key = s;
        sort(key.begin(), key.end());
        groups[key].push_back(s);
    }
    vector<vector<string>> result;
    for (auto& [k, v] : groups) result.push_back(v);
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × K log K) | O(N × K) |

### Optimization: Count-based key (avoids sorting)
```cpp
// Use character count as key: "1#0#0#...#0" for "a"
string getKey(string& s) {
    int count[26] = {};
    for (char c : s) count[c - 'a']++;
    string key;
    for (int i = 0; i < 26; i++) key += to_string(count[i]) + '#';
    return key;
}
```
This gives O(N × K) time.

---

## Longest Palindromic Substring (LC #5)

### Intuition
> "Expand around centers. Each character (and each gap between characters) is a potential center. Expand outward while palindrome holds."

```cpp
string longestPalindrome(string s) {
    int start = 0, maxLen = 1;
    
    for (int i = 0; i < s.size(); i++) {
        // Odd length palindromes
        int l = i, r = i;
        while (l >= 0 && r < s.size() && s[l] == s[r]) { l--; r++; }
        if (r - l - 1 > maxLen) { maxLen = r - l - 1; start = l + 1; }
        
        // Even length palindromes
        l = i; r = i + 1;
        while (l >= 0 && r < s.size() && s[l] == s[r]) { l--; r++; }
        if (r - l - 1 > maxLen) { maxLen = r - l - 1; start = l + 1; }
    }
    
    return s.substr(start, maxLen);
}
```

| Approach | Time | Space |
|----------|------|-------|
| Expand Around Center | O(N²) | O(1) ⭐ |
| DP | O(N²) | O(N²) |
| Manacher's | O(N) | O(N) |

---

## Valid Palindrome (LC #125)

```cpp
bool isPalindrome(string s) {
    int l = 0, r = s.size() - 1;
    while (l < r) {
        while (l < r && !isalnum(s[l])) l++;
        while (l < r && !isalnum(s[r])) r--;
        if (tolower(s[l]) != tolower(s[r])) return false;
        l++; r--;
    }
    return true;
}
```

---

## String to Integer (atoi) (LC #8)

```cpp
int myAtoi(string s) {
    int i = 0, n = s.size(), sign = 1;
    long result = 0;
    
    while (i < n && s[i] == ' ') i++;         // Skip whitespace
    if (i < n && (s[i] == '+' || s[i] == '-'))  // Handle sign
        sign = (s[i++] == '-') ? -1 : 1;
    while (i < n && isdigit(s[i])) {           // Convert digits
        result = result * 10 + (s[i++] - '0');
        if (result * sign > INT_MAX) return INT_MAX;
        if (result * sign < INT_MIN) return INT_MIN;
    }
    return result * sign;
}
```

---

## Encode and Decode Strings (LC #271)

### Intuition: Prefix each string with its length + delimiter

```cpp
string encode(vector<string>& strs) {
    string encoded;
    for (auto& s : strs) encoded += to_string(s.size()) + '#' + s;
    return encoded;
}

vector<string> decode(string s) {
    vector<string> result;
    int i = 0;
    while (i < s.size()) {
        int j = s.find('#', i);
        int len = stoi(s.substr(i, j - i));
        result.push_back(s.substr(j + 1, len));
        i = j + 1 + len;
    }
    return result;
}
```
