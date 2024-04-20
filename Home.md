```
Author: ariyapour
Branch: homework_5
Commit: 981d5e907a55ef9cb1ef7d63f285ddf6ea5ace3e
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
|  |  | Run your and validation tests | ✅ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/build
Test project /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/build
    Start 1: pixelator_tests.test1
    Start 2: drawer_tests.test2
1/7 Test #1: pixelator_tests.test1 .............***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = pixelator_tests.test1
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from pixelator_tests
[ RUN      ] pixelator_tests.test1
Failed to load image data from file: ../../pixelator/test_data/grumpy.png
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/pixelator/pixelate_image_test.cpp:28: Failure
Expected equality of these values:
  computed_result
    Which is: "                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    "
  test_data
    Which is: ""
With diff:
@@ -1,40 +1,1 @@
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    \r
-                    
+""


[  FAILED  ] pixelator_tests.test1 (0 ms)
[----------] 1 test from pixelator_tests (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] pixelator_tests.test1

 1 FAILED TEST

    Start 3: image_tests.test1
2/7 Test #2: drawer_tests.test2 ................   Passed    0.00 sec
    Start 4: image_tests.test2
3/7 Test #3: image_tests.test1 .................   Passed    0.00 sec
    Start 5: image_tests.test3
4/7 Test #4: image_tests.test2 .................   Passed    0.00 sec
    Start 6: stb_image_data_view_tests.test1
5/7 Test #5: image_tests.test3 .................   Passed    0.00 sec
    Start 7: stb_image_data_view_tests.test2
6/7 Test #7: stb_image_data_view_tests.test2 ...***Exception: SegFault  0.09 sec
Running main() from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = stb_image_data_view_tests.test2
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from stb_image_data_view_tests
[ RUN      ] stb_image_data_view_tests.test2
Failed to load image data from file: ../../pixelator/test_data/grumpy.png

7/7 Test #6: stb_image_data_view_tests.test1 ...***Exception: SegFault  0.10 sec
Running main() from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = stb_image_data_view_tests.test1
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from stb_image_data_view_tests
[ RUN      ] stb_image_data_view_tests.test1
Failed to load image data from file: ../../pixelator/test_data/grumpy.png


57% tests passed, 3 tests failed out of 7

Total Test time (real) =   0.11 sec

The following tests FAILED:
	  1 - pixelator_tests.test1 (Failed)
	  6 - stb_image_data_view_tests.test1 (SEGFAULT)
	  7 - stb_image_data_view_tests.test2 (SEGFAULT)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
