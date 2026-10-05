# Clean-Code-Explanation

The chapters I read from Clean Code focus on making code easier to understand, maintain, and change.

## Chapter 2: Meaningful Names
This chapter explains that names are an important part of writing readable code. Variables, functions, and classes should have clear and precise names that explain their purpose. 
The chapter recommends avoiding misleading names, unnecessary abbreviations, inconsistent terminology, and names that do not provide useful information.

## Chapter 3: Functions
This chapter focuses on writing small, focused functions. A function should do one thing, operate at one level of abstraction, and have a clear name. 
The chapter also discusses keeping the number of arguments low, avoiding side effects, separating commands from queries, handling errors with exceptions, and avoiding duplicated code. Good functions should make the code read almost like a clear story.

## Chapter 4: Comments
This chapter explains that comments are not automatically a sign of good code. Often, a comment is needed because the code itself is unclear. Instead of commenting confusing code, we should first try to improve the code with better names, functions, and structure.
Useful comments can explain things that cannot be expressed clearly in code, such as intent, warnings, or important technical details. Outdated, redundant, misleading, and commented-out code should be avoided.

## Chapter 6: Objects and Data Structures
This chapter explains the difference between objects and data structures. Objects hide their internal data and expose meaningful behavior, while data structures expose their data and generally have little behavior. Neither approach is always better: objects make it easier to add new types, while data structures make it easier to add new functions.
The chapter also emphasizes abstraction, avoiding unnecessary exposure of implementation details, following the Law of Demeter, and avoiding hybrid structures that mix objects and data structures.


Overall, these chapters show that clean code is not just about making code work. It is about making the code clear, focused, and easy to modify. Good names, small functions, useful comments, and appropriate object/data structure design all help make the intent of the code easier to understand.
