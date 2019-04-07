# Concatenated Words
The [concatenated words question](https://leetcode.com/problems/concatenated-words/) asks us to find the strings in a set of strings that are a concatenation of other strings in the set. For example, given the following input: ["cat","cats","catsdogcats","dog","dogcatsdog","hippopotamuses","rat","ratcatdogcat"], the string "catsdogcats" in a concatenation of "cats" and "dog". You can find my solution to the concatenated words questions [here](https://github.com/darrenmhassan/coding-interview-questions/blob/master/FindAllConcatWords.java).

There were a couple of gotchas to this question:
1. Using a greedy approach, an algorithm may decide "catsdogcats" is a concatenation of "cat", but is itself not a concatenated word because "sdogcats" is not a word.
2. Some words are a concatenation of more than one set of words. For example, "catslate" is a concatenation of "cat" and "slate" or "cats" and "late.

I solved gotcha 1 using recursion to branch the search when I encountered a word in a string. For example, given the string "catsdogcats" I started my search for a word at "c" then "ca" and so on. On checking "cat" the algorithm detects and word and uses recursion to create a branch to continue on the current path by checking "cats", meanwhile the first branch start looking for a new word by checking "s then "sd" and so on.

I solved gotcha 2 by adding concatenated words to a set. On each iteration of the loop that moves through the string incrementally checking an additional character, the algorithm checks if the string belongs to the set of concatenated words and breaks the loop if it does.

