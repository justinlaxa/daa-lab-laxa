# Laboratory Activity No. 1

# Part 4: FindMax Edge Cases
- **4.2 Explain the bug. Which test failed, and why?**
  test 2 and  failed because max_val starts at 0 instead of the actual first
  item on the list. Test 6 failed because it returned 0 for an empty list instead of raising an error.

# Part 5.4: Search Questions
1. linear search count also became 10 times bigger, then binary search only 3-4 checks because it cuts the list in half.
2. Yes, the output on binary search is 20 on the 1,000,000 items.
3. Because it will only work on sorted lists like this, from lower to higher, or alphabetical.

# Part 6: Timing Comparison (`n = 1,000,000`)
- **Run 1:** Linear = `0.056131s` | Binary = `0.000068 s`
- **Run 2:** Linear = `0.056460 s` | Binary = `0.000070 s`
- **Run 3:** Linear = `.056581 s` | Binary = `0.000068 s`
- **Why do the times change slightly across runs?**
  - . No they are slightly different from each other each time, and it is because my computer is constantly processing other contents so it will pause or become slower or faster on a fraction of time.
 
## Part 7: AI Code Review
1. I will say yes because the code is similar to the previous Parts of this lecture.
2. Yes, every line is clear, and it always stops because the for loop finishes at the end of the list
3.  All of them passed. Because it starts largest at numbers[0]
    instead of 0, it correctly handles negative numbers, single-item lists, and duplicates.
5.  About n - 1 comparisons, because it compares every item after the first one against largest once.
6.  No, it did not have any problems and also it did not use python’s built-in max() function, it used manual for loop instead

## Reflection
1. To comprehend the changes that binary search makes to the low and high variables (mid+1 and mid-1), and to identify and amend Python’s indents were both difficult. To help overcome my issues I worked through some simple examples manually to understand visually how the list is halved. I then analysed and trialled each section of code on Colab so that it could execute smoothly.

2. The number of steps can be used to analyse algorithms. Unfortunately the number of seconds taken to execute a programme will change due to both the speed of the computer and what else is being done on it. Step counting however is independent of computers meaning that it provides a fair and reliable method of assessing an algorithm’s speed.
