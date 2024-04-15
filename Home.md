```
Author: ariyapour
Branch: homework_4
Commit: 229f47f05589fe7c003e3f87326fb3a29943482a
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/no_strings_attached_2d3acfbeef234c55dfa7cb7205f14738/build
Test project /tmp/homework_checker/no_strings_attached_2d3acfbeef234c55dfa7cb7205f14738/build
      Start  2: StringSplit.test2
      Start  1: StringSplit.test1
 1/17 Test  #2: StringSplit.test2 ............................   Passed    0.00 sec
      Start  8: StringTrim.test3
 2/17 Test  #1: StringSplit.test1 ............................   Passed    0.00 sec
      Start  4: StringSplit.test4
 3/17 Test  #8: StringTrim.test3 .............................   Passed    0.00 sec
      Start  6: StringTrim.test1
 4/17 Test  #4: StringSplit.test4 ............................   Passed    0.00 sec
      Start  7: StringTrim.test2
 5/17 Test  #6: StringTrim.test1 .............................   Passed    0.00 sec
      Start  5: StringSplit.test5
 6/17 Test  #7: StringTrim.test2 .............................   Passed    0.00 sec
      Start  9: StringTrim.test4
 7/17 Test  #5: StringSplit.test5 ............................   Passed    0.00 sec
      Start 10: StringTrim.test5
 8/17 Test  #9: StringTrim.test4 .............................   Passed    0.00 sec
      Start  3: StringSplit.test3
 9/17 Test #10: StringTrim.test5 .............................   Passed    0.00 sec
      Start 11: SplitValidationTest.SplitDelimeterNotFound
10/17 Test  #3: StringSplit.test3 ............................   Passed    0.00 sec
      Start 12: SplitValidationTest.SplitTwoWordsOnString
11/17 Test #11: SplitValidationTest.SplitDelimeterNotFound ...   Passed    0.00 sec
      Start 13: SplitValidationTest.SplitMoreWords
12/17 Test #12: SplitValidationTest.SplitTwoWordsOnString ....   Passed    0.00 sec
      Start 14: SplitValidationTest.RepeatedString
13/17 Test #13: SplitValidationTest.SplitMoreWords ...........   Passed    0.00 sec
      Start 15: TrimValidationTest.TrimEmpty
14/17 Test #14: SplitValidationTest.RepeatedString ...........   Passed    0.00 sec
      Start 16: TrimValidationTest.TrimTrivial
15/17 Test #15: TrimValidationTest.TrimEmpty .................***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_2d3acfbeef234c55dfa7cb7205f14738/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = TrimValidationTest.TrimEmpty
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from TrimValidationTest
[ RUN      ] TrimValidationTest.TrimEmpty
unknown file: Failure
C++ exception with description "basic_string::at: __n (which is 0) >= this->size() (which is 0)" thrown in the test body.

[  FAILED  ] TrimValidationTest.TrimEmpty (0 ms)
[----------] 1 test from TrimValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TrimValidationTest.TrimEmpty

 1 FAILED TEST

      Start 17: TrimValidationTest.TrimCorrect
16/17 Test #16: TrimValidationTest.TrimTrivial ...............***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_2d3acfbeef234c55dfa7cb7205f14738/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = TrimValidationTest.TrimTrivial
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from TrimValidationTest
[ RUN      ] TrimValidationTest.TrimTrivial
/tmp/homework_checker/no_strings_attached_2d3acfbeef234c55dfa7cb7205f14738/validation_tests/test_string_trim.cpp:27: Failure
Expected equality of these values:
  trimmed_both_sides
    Which is: "hell"
  test_string
    Which is: "hello"
Failed to trim string: 'hello'

/tmp/homework_checker/no_strings_attached_2d3acfbeef234c55dfa7cb7205f14738/validation_tests/test_string_trim.cpp:29: Failure
Expected equality of these values:
  trimmed_both_sides_explicit
    Which is: "hell"
  test_string
    Which is: "hello"
Failed to trim string: 'hello'

/tmp/homework_checker/no_strings_attached_2d3acfbeef234c55dfa7cb7205f14738/validation_tests/test_string_trim.cpp:31: Failure
Expected equality of these values:
  trimmed_left_side
    Which is: "hell"
  test_string
    Which is: "hello"
Failed to trim string: 'hello'

[  FAILED  ] TrimValidationTest.TrimTrivial (0 ms)
[----------] 1 test from TrimValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TrimValidationTest.TrimTrivial

 1 FAILED TEST

17/17 Test #17: TrimValidationTest.TrimCorrect ...............   Passed    0.00 sec

88% tests passed, 2 tests failed out of 17

Total Test time (real) =   0.02 sec

The following tests FAILED:
	 15 - TrimValidationTest.TrimEmpty (Failed)
	 16 - TrimValidationTest.TrimTrivial (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
