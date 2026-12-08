# Strings

A **String** is a sequence of characters used to store and manipulate text. In TypeScript, strings are primitive data types, but we can use them to implement different data structures and algorithms.

## **1. Basic String Operations**

```ts
let str: string = "Hello TypeScript";

// Get string length
console.log(str.length); // 16

// Access characters
console.log(str[0]); // H
console.log(str[1]); // e

// Convert to uppercase
console.log(str.toUpperCase());

// Convert to lowercase
console.log(str.toLowerCase());

// Find a character
console.log(str.indexOf("T")); // 6

// Check if string contains text
console.log(str.includes("Script")); // true

// Extract part of a string
console.log(str.substring(0, 5)); // Hello

// Reverse a string
const reversed = str.split("").reverse().join("");
console.log(reversed);
```

## **2. String as an Array of Characters**

A string can be converted into an array of characters.

```ts
const text: string = "HELLO";

const characters: string[] = text.split("");

console.log(characters);

// Output:
// ["H", "E", "L", "L", "O"]

// Loop through characters
for (const char of characters) {
    console.log(char);
}
```

## **3. Reverse a String**

**Problem:** Reverse a given string without using `reverse()`.

```ts
function reverseString(str: string): string {
    let result = "";

    for (let i = str.length - 1; i >= 0; i--) {
        result += str[i];
    }

    return result;
}

console.log(reverseString("Hello"));

// Output: olleH
```

**Time Complexity:** O(n)

## **4. Check if a String is a Palindrome**

A palindrome reads the same forward and backward.

Examples:

- madam
- level
- radar

```ts
function isPalindrome(str: string): boolean {
    const reversed = str.split("").reverse().join("");

    return str === reversed;
}

console.log(isPalindrome("madam")); // true
console.log(isPalindrome("hello")); // false
```

## **5. Count Character Frequency**

**Problem:** Count how many times each character appears in a string.

```ts
function countCharacters(str: string): Map<string, number> {
    const frequency = new Map<string, number>();

    for (const char of str) {
        frequency.set(
            char,
            (frequency.get(char) || 0) + 1
        );
    }

    return frequency;
}

console.log(countCharacters("hello"));

// h => 1
// e => 1
// l => 2
// o => 1
```

**Data Structure Used:** Hash Map (`Map`)

**Time Complexity:** O(n)

## **6. Find the First Non-Repeating Character**

```ts
function firstUniqueCharacter(str: string): string | null {
    const frequency = new Map<string, number>();

    for (const char of str) {
        frequency.set(
            char,
            (frequency.get(char) || 0) + 1
        );
    }

    for (const char of str) {
        if (frequency.get(char) === 1) {
            return char;
        }
    }

    return null;
}

console.log(firstUniqueCharacter("aabbcdd"));
// Output: c
```

## **7. Check if Two Strings are Anagrams**

Two strings are anagrams if they contain the same characters with the same frequencies.

Example: `listen` and `silent`.

```ts
function areAnagrams(
    str1: string,
    str2: string
): boolean {
    const normalize = (str: string) =>
        str.toLowerCase().split("").sort().join("");

    return normalize(str1) === normalize(str2);
}

console.log(areAnagrams("listen", "silent"));
// true

console.log(areAnagrams("hello", "world"));
// false
```

## **8. Remove Duplicate Characters**

```ts
function removeDuplicates(str: string): string {
    return [...new Set(str)].join("");
}

console.log(removeDuplicates("programming"));

// Output: progamin
```

## **9. Find the Longest Word in a String**

```ts
function longestWord(sentence: string): string {
    const words = sentence.split(" ");

    let longest = "";

    for (const word of words) {
        if (word.length > longest.length) {
            longest = word;
        }
    }

    return longest;
}

console.log(
    longestWord("I love learning TypeScript programming")
);

// Output: TypeScript
```

## **10. String Data Structures and Complexity**

| Operation           | Time Complexity |
| ------------------- | --------------- |
| Access character    | O(1)            |
| Get string length   | O(1)            |
| Search character    | O(n)            |
| Reverse string      | O(n)            |
| Compare strings     | O(n)            |
| Convert to array    | O(n)            |
| Sort characters     | O(n log n)      |
| Character frequency | O(n)            |

* Note: These are typical algorithmic complexities; actual costs can depend on string representation and character encoding.*

