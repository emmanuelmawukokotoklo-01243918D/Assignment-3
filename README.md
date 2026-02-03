#include <iostream>
#include <vector>
#include <string>
#include <algorithm>

using namespace std;

// 1. Sum of two integers
int sumTwo(int x, int y) {
    return x + y;
}

// 2. Count vowels in a string
int countVowels(string s) {
    int count = 0;
    for (char c : s) {
        c = tolower(c);
        if (c=='a'||c=='e'||c=='i'||c=='o'||c=='u')
            count++;
    }
    return count;
}

// 3. Average of integers
double average(vector<int> nums) {
    int sum = 0;
    for (int n : nums)
        sum += n;
    return (double)sum / nums.size();
}

// 4. Remove vowels from sentence
string removeVowels(string s) {
    string result = "";
    for (char c : s) {
        char x = tolower(c);
        if (!(x=='a'||x=='e'||x=='i'||x=='o'||x=='u'))
            result += c;
    }
    return result;
}

// 5. Longest string in list
string longestString(vector<string> words) {
    string longest = words[0];
    for (string w : words)
        if (w.length() > longest.length())
            longest = w;
    return longest;
}

// 6. Median of integers
double median(vector<int> nums) {
    sort(nums.begin(), nums.end());
    int n = nums.size();
    if (n % 2 == 0)
        return (nums[n/2 - 1] + nums[n/2]) / 2.0;
    else
        return nums[n/2];
}

// 7. Remove even numbers
vector<int> removeEven(vector<int> nums) {
    vector<int> result;
    for (int n : nums)
        if (n % 2 != 0)
            result.push_back(n);
    return result;
}

// 8. Sort strings alphabetically
vector<string> sortStrings(vector<string> words) {
    sort(words.begin(), words.end());
    return words;
}

// 9. Sum of list
int sumList(vector<int> nums) {
    int sum = 0;
    for (int n : nums)
        sum += n;
    return sum;
}

// 10. Reverse each string
vector<string> reverseStrings(vector<string> words) {
    for (string &w : words)
        reverse(w.begin(), w.end());
    return words;
}

