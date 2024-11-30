[1. Two Sum](https://leetcode.com/problems/two-sum/)
Easy
Topics
Companies
Hint
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.
------------------------------------------
import java.util.HashMap;
import java.util.Map;

public class Solution {
    public int[] twoSum(int[] nums, int target) {
        int[] array2 = new int[2]; // Correct array initialization
        Map<Integer, Integer> map = new HashMap<>(); // Correct spelling and type of Map

        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i]; // Correct spelling of "compliment" to "complement"

            if (map.containsKey(complement)) { // Correct "containskey" to "containsKey"
                array2[0] = map.get(complement); // Retrieve the index of the complement
                array2[1] = i;
                return array2; // Return the result immediately
            }

            map.put(nums[i], i); // Correctly add the current value and index to the map
        }

        return null; // Return null if no solution is found
    }
}
------------------------------------------

