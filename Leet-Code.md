[2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/)
Solved
Medium
Topics
Companies
You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

 

Example 1:


Input: l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
Explanation: 342 + 465 = 807.
-------------------------
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;              // The value stored in the node
 *     ListNode next;        // Pointer to the next node in the list
 *     ListNode() {}         // Default constructor
 *     ListNode(int val) { this.val = val; }  // Constructor to initialize the value
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }  // Constructor to initialize both value and next
 * }
 */
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        // Create a dummy node to simplify handling of the result linked list
        // The dummy node serves as a starting point for the result list
        ListNode dummy = new ListNode(0);

        // 'current' is a pointer to build the new linked list
        ListNode current = dummy;

        // 'carry' will store the carry value when the sum of two digits exceeds 9
        int carry = 0;

        // Loop continues as long as there are nodes in either list or a carry remains
        while (l1 != null || l2 != null || carry != 0) {
            int sum = carry; // Start the sum with the carry from the previous iteration

            // Add the value from the first list if the current node exists
            if (l1 != null) {
                sum += l1.val;      // Add the value of the current node in l1
                l1 = l1.next;       // Move to the next node in l1
            }

            // Add the value from the second list if the current node exists
            if (l2 != null) {
                sum += l2.val;      // Add the value of the current node in l2
                l2 = l2.next;       // Move to the next node in l2
            }

            // Calculate the new carry for the next iteration
            carry = sum / 10;       // Carry is the tens digit of the sum

            // Create a new node with the ones digit of the sum and attach it to the result list
            current.next = new ListNode(sum % 10);

            // Move the pointer to the newly created node
            current = current.next;
        }

        // Return the head of the result list, skipping the dummy node
        return dummy.next;
    }
}
