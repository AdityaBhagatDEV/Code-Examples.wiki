Given a string s, find the length of the longest 
substring
 without repeating characters.

 

Example 1:

Input: s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with the length of 3.

-------------------------------------
class Solution {
    public int lengthOfLongestSubstring(String s) {
        // Use a HashMap to store characters and their latest index in the string
        HashMap<Character, Integer> map = new HashMap<>();
        
        int start = 0;        // Pointer to track the start of the current substring
        int maxLength = 0;    // Variable to store the length of the longest substring

        // Loop through the string with 'i' as the end pointer
        for (int i = 0; i < s.length(); i++) {
            char current = s.charAt(i); // Current character at index 'i'

            // If the current character is already in the map (repeated character)
            if (map.containsKey(current)) {
                // Update 'start' to the position after the last occurrence of the current character
                // Use Math.max to ensure 'start' doesn't move backward
                start = Math.max(start, map.get(current) + 1);
            }

            // Update the character's latest index in the map
            map.put(current, i);

            // Calculate the length of the current substring and update maxLength
            maxLength = Math.max(maxLength, (i - start) + 1);
        }

        return maxLength; // Return the length of the longest substring without repeating characters
    }
}
