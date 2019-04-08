# Concatenated Words
The [concatenated words question](https://leetcode.com/problems/concatenated-words/) asks us to find the strings in a set of strings that are a concatenation of other strings in the set. For example, given the following input: ["cat","cats","catsdogcats","dog","dogcatsdog","hippopotamuses","rat","ratcatdogcat"], the string "catsdogcats" in a concatenation of "cats" and "dog". You can find my solution to the concatenated words questions [here](https://github.com/darrenmhassan/coding-interview-questions/blob/master/FindAllConcatWords.java).

There were a couple of gotchas to this question:
1. Using a greedy approach, an algorithm may decide "catsdogcats" is a concatenation of "cat", but is itself not a concatenated word because "sdogcats" is not a word.
2. Some words are a concatenation of more than one set of words. For example, "catslate" is a concatenation of "cat" and "slate" or "cats" and "late.

I solved gotcha 1 using recursion to branch the search when I encountered a word in a string. For example, given the string "catsdogcats" I started my search for a word at "c" then "ca" and so on. On checking "cat" the algorithm detects and word and uses recursion to create a branch to continue on the current path by checking "cats", meanwhile the first branch start looking for a new word by checking "s then "sd" and so on.

I solved gotcha 2 by adding concatenated words to a set. On each iteration of the loop that moves through the string incrementally checking an additional character, the algorithm checks if the string belongs to the set of concatenated words and breaks the loop if it does.

# Interleaving Strings
The [interleaving strings question](https://leetcode.com/problems/interleaving-string/) asks us to determine if a string is an interleaving of two other strings. For example, the string "aadbbc" is an interleaving "aac" and "dbb". You can find my solution to the interleaving string question [here](https://github.com/darrenmhassan/coding-interview-questions/blob/master/InterleavingStrings.java).

This question can be solved by iterating through the long string checking each character against characters in the shorter strings. Continuing the example above, first check 'a' against the first character in "aac" (string 1) and "dbb" (string 2). 'a' equals the first character in string 1 so increment the pointer into string 1 by one. Now compare 'a' to the 2nd character (character at index 1) in string 1 and first character string 2 and so.

There is one gotcha to this question, the character in both of the short strings (string 1 and 2 in the example above) could be equal to the character in the long string, in which case it is necessary to explore both branches as only one of them may interleave the strings. I again used recursion to branch by recursively calling the function that compares the strings with an incremented pointer into one smaller string, while in the calling code I incremented the pointer into the other smaller string.