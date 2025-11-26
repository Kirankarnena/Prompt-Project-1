# Java Debugging Prompt System

## Problem Statement
New Java learners and junior developers struggle to identify and fix bugs in code.
This project designs a prompt-based system that can analyze buggy Java code, explain the cause of the error in simple language, and generate the corrected version of the code reliably.

## Input Format
The user provides:
- A Java code snippet that contains one or more bugs
- (Optional) A small description of what the code is supposed to do

## Output Format
The system returns:
1. A brief explanation of the bug or root cause
2. The line number or location of the issue if identifiable
3. The corrected Java code
4. A short tip on how to avoid similar bugs in the future




## Base Prompt (Version 1)
Act as a senior Java developer.
Analyze the following Java code that contains bugs.
Explain what is wrong and then provide the corrected version of the code.

Code:
<insert code here>




## Test Case 1 — Output from Base Prompt (Version 1)

### Input Code
```java
public class Demo {
    public static void main(String[] args) {
        int[] arr = {1,2,3,4};
        for(int i = 0; i <= arr.length; i++) {
            System.out.println(arr[i]);
        }
    }
}











