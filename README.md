📅 Leap Year Checker (Java)
🧠 Problem Statement

Determine whether a given year N is a leap year or not.

📌 Leap Year Rules

A year is considered a leap year if:

It is divisible by 4 AND not divisible by 100,
OR
It is divisible by 400
✅ Approach

We apply the conditions directly using modular arithmetic:

Check if (N % 4 == 0 && N % 100 != 0)
OR check if (N % 400 == 0)

If either condition is true → it's a leap year.


💻 Java Implementation
class Solution {
    static boolean isLeap(int N) {
        // A year is a leap year if:
        // divisible by 4 AND not divisible by 100
        // OR divisible by 400
        if ((N % 4 == 0 && N % 100 != 0) || (N % 400 == 0)) {
            return true;
        }
        return false;
    }
}
🔍 Examples
Year	Output	Explanation
2000	✅ True	Divisible by 400
1900	❌ False	Divisible by 100 but not 400
2024	✅ True	Divisible by 4 but not 100
2023	❌ False	Not divisible by 4
⚡ Time & Space Complexity
Time Complexity: O(1)
Space Complexity: O(1)


✍️ Author
Sanjeev Sharma
