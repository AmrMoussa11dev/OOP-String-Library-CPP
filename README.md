# C++ OOP String Library (clsString)

A lightweight, header-only, and comprehensive C++ String Manipulation Library built using Object-Oriented Programming (OOP) principles. It supports both Object-Oriented (Instance) usage via Value property and Direct Static method calls without instantiating an object.

---

## ✨ Key Features & Methods

### 1. Constructors & Properties
* clsString() & clsString(string Value) — Initialize empty or custom string objects.
* SetValue(string) / GetValue() — Accessors for the internal string value.
* Value Property (__declspec(property)) — Direct assignment and retrieval (MyString.Value = "Text";).

### 2. Length & Word/Character Counting
* Length() — Get the total length of the string.
* CountWords() — Count the number of words in the string.
* CountLetters(..., enWhatToCount) — Count characters filtered by SmallLetters, CapitalLetters, or All.
* CountCapitalLetters() / CountSmallLetters() — Count uppercase or lowercase characters specifically.
* CountSpecificLetter(char Letter, bool MatchCase = true) — Count occurrences of a specific character with optional case sensitivity.
* IsVowel(char) / CountVowels() — Check if a character is a vowel and count total vowels.

### 3. Case Manipulation
* UpperFirstLetterOfEachWord() — Capitalize the first letter of every word.
* LowerFirstLetterOfEachWord() — Lowercase the first letter of every word.
* UpperAllString() / LowerAllString() — Convert the entire string to uppercase or lowercase.
* InvertLetterCase(char) / InvertAllLettersCase() — Invert the case of a single character or the entire string.

### 4. Trimming & Cleaning
* TrimLeft() / TrimRight() / Trim() — Remove leading, trailing, or both whitespace characters.
* RemovePunctuations() — Strip all punctuation marks from the string.

### 5. Splitting, Joining & Modifying
* Split(string Delim) — Split a string into a vector<string> based on a delimiter.
* JoinString(vector<string>, string Delim) & JoinString(string arr[], short Length, string Delim) — Join a vector or array of strings into a single string with a delimiter.
* ReverseWordsInString() — Reverse the order of words in a sentence.
* ReplaceWord(string StringToReplace, string sReplaceTo, bool MatchCase = true) — Replace specific words with optional case sensitivity.

---

## 🚀 Usage Example

`cpp
#include <iostream>
#include <vector>
#include "ClsString.h"

using namespace std;

int main() {
    // 1. Using Object-Oriented (Instance) Methods & Property
    clsString MyString("  hello world from c++ oop!  ");

    MyString.Trim();
    MyString.UpperFirstLetterOfEachWord();
    cout << "Formatted: " << MyString.Value << endl; // Output: Hello World From C++ Oop!
    cout << "Words Count: " << MyString.CountWords() << endl; // Output: 5
    cout << "Vowels Count: " << MyString.CountVowels() << endl; // Output: 6

    // 2. Using Static Methods Directly (No Object Required)
    string text = "C++ is fast and powerful";
    vector<string> vWords = clsString::Split(text, " ");
    
    cout << "Joined with '-': " << clsString::JoinString(vWords, "-") << endl;
    cout << "Reversed Words: " << clsString::ReverseWordsInString(text) << endl;

    return 0;
}
