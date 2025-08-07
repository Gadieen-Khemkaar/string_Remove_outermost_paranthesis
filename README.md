## 📌 Problem: Remove Outermost Parentheses

Given a valid parentheses string `s`, the goal is to remove the outermost parentheses of every **primitive** substring.

A **primitive** string is a non-empty valid parentheses string that cannot be split further into smaller valid parentheses strings.

---

## ✅ Example

**Input:**

```
s = "(()())(())"
```

**Output:**

```
"()()()"
```

**Explanation:**

* Primitive 1: `"(()())"` → remove outer → `"()()"`
* Primitive 2: `"(())"` → remove outer → `"()"`

Final result: `"()()()"`

---

## 🧠 Approach

The idea is to use a counter to track the depth (nesting level) of the parentheses.

* When the count is 0 and you see `'('`, it means you're at the start of a new primitive — **skip this outer `'('`**.
* When you see `')'` and the count is 1, you're at the **end of a primitive** — **skip this outer `')'`**.
* Otherwise, keep adding the parentheses to the result string.

---

## 🧾 Code

```cpp
class Solution {
public:
    string removeOuterParentheses(string s) {
        int count = 0;
        string result = "";
        for(char it : s){
            if(it == '(' && count == 0){
                count++;
            }
            else if(it == '(' && count > 0){
                result += it;
                count++;
            }
            if(it == ')' && count == 1){
                count--;
            }
            else if(it == ')' && count > 0){
                result += it;
                count--;
            }
        }
        return result;
    }
};
```

---

## ⏱️ Time and Space Complexity

* **Time Complexity:** `O(n)` — where `n` is the length of the input string.
* **Space Complexity:** `O(n)` — for storing the result string.

---

## 🛠️ Alternative Approach (Cleaner Version)

You can simplify the logic using only two conditionals:

```cpp
class Solution {
public:
    string removeOuterParentheses(string s) {
        int count = 0;
        string result = "";
        for(char c : s) {
            if(c == '(') {
                if(count > 0) result += c;
                count++;
            } else {
                count--;
                if(count > 0) result += c;
            }
        }
        return result;
    }
};

