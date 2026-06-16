# Happy Number / Sqrt(x) / GCD / Sieve — Math Essentials

**Pattern:** Math  
**Difficulty:** Easy-Medium  
**Companies:** Google, Amazon, Microsoft  

---

## Happy Number (LC #202)

A number is happy if repeated sum of squares of digits eventually reaches 1.

### Intuition: Floyd's Cycle Detection (same as linked list cycle!)

```cpp
bool isHappy(int n) {
    int slow = n, fast = n;
    do {
        slow = sumOfSquares(slow);
        fast = sumOfSquares(sumOfSquares(fast));
    } while (slow != fast);
    return slow == 1;
}

int sumOfSquares(int n) {
    int sum = 0;
    while (n > 0) { sum += (n%10)*(n%10); n /= 10; }
    return sum;
}
```

---

## Sqrt(x) (LC #69) — Binary Search

```cpp
int mySqrt(int x) {
    if (x < 2) return x;
    long lo = 1, hi = x / 2;
    while (lo <= hi) {
        long mid = lo + (hi - lo) / 2;
        if (mid * mid == x) return mid;
        else if (mid * mid < x) lo = mid + 1;
        else hi = mid - 1;
    }
    return hi;  // Floor of sqrt
}
```

---

## GCD — Euclidean Algorithm

```cpp
int gcd(int a, int b) {
    while (b) { a %= b; swap(a, b); }
    return a;
}
int lcm(int a, int b) { return a / gcd(a, b) * b; }  // Avoid overflow
```

---

## Sieve of Eratosthenes — Count Primes (LC #204)

```cpp
int countPrimes(int n) {
    if (n < 2) return 0;
    vector<bool> isPrime(n, true);
    isPrime[0] = isPrime[1] = false;
    
    for (int i = 2; i * i < n; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j < n; j += i)
                isPrime[j] = false;
        }
    }
    
    return count(isPrime.begin(), isPrime.end(), true);
}
```

| Time: O(N log log N) | Space: O(N) |

---

## Multiply Strings (LC #43)

Simulate grade-school multiplication digit by digit.

```cpp
string multiply(string num1, string num2) {
    int m = num1.size(), n = num2.size();
    vector<int> result(m + n, 0);
    
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            int mul = (num1[i] - '0') * (num2[j] - '0');
            int p1 = i + j, p2 = i + j + 1;
            int sum = mul + result[p2];
            
            result[p2] = sum % 10;
            result[p1] += sum / 10;
        }
    }
    
    string str;
    for (int d : result)
        if (!(str.empty() && d == 0)) str += to_string(d);
    return str.empty() ? "0" : str;
}
```

---

## Integer to Roman / Roman to Integer (LC #12 / #13)

```cpp
string intToRoman(int num) {
    vector<pair<int,string>> vals = {
        {1000,"M"},{900,"CM"},{500,"D"},{400,"CD"},
        {100,"C"},{90,"XC"},{50,"L"},{40,"XL"},
        {10,"X"},{9,"IX"},{5,"V"},{4,"IV"},{1,"I"}
    };
    string result;
    for (auto& [val, sym] : vals)
        while (num >= val) { result += sym; num -= val; }
    return result;
}

int romanToInt(string s) {
    unordered_map<char,int> m = {{'I',1},{'V',5},{'X',10},{'L',50},
                                  {'C',100},{'D',500},{'M',1000}};
    int result = 0;
    for (int i = 0; i < s.size(); i++) {
        if (i+1 < s.size() && m[s[i]] < m[s[i+1]])
            result -= m[s[i]];
        else
            result += m[s[i]];
    }
    return result;
}
```

---

## Factorial Trailing Zeroes (LC #172)

```cpp
// Count factors of 5 (there are always more factors of 2)
int trailingZeroes(int n) {
    int count = 0;
    while (n >= 5) { n /= 5; count += n; }
    return count;
}
```
