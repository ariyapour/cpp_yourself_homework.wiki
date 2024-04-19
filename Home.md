```
Author: ariyapour
Branch: homework_5
Commit: fb9251e8f6f12bd1750c68af59e2aa183542dec5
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
1/7 Test #2: drawer_tests.test2 ................   Passed    0.00 sec
    Start 3: image_tests.test1
2/7 Test #3: image_tests.test1 .................   Passed    0.00 sec
    Start 4: image_tests.test2
3/7 Test #1: pixelator_tests.test1 .............***Failed    0.01 sec
Running main() from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = pixelator_tests.test1
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from pixelator_tests
[ RUN      ] pixelator_tests.test1
Image at ----------------------------------------------:R: 185 G: 168 B: 153
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/pixelator/pixelate_image_test.cpp:28: Failure
Expected equality of these values:
  computed_result
    Which is: "\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m            \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m            \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m              \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m              \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m          \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m          \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m        \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    "
  test_data
    Which is: "\x1B[39m\x1B[48;2;254;254;254m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;221;220;220m  \x1B[39m\x1B[48;2;250;250;249m  \x1B[39m\x1B[48;2;255;255;255m    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;221;217;216m  \x1B[39m\x1B[48;2;107;91;85m  \x1B[39m\x1B[48;2;229;227;227m  \x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;119;104;100m  \x1B[39m\x1B[48;2;53;40;40m  \x1B[39m\x1B[48;2;166;155;149m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;155;146;144m  \x1B[39m\x1B[48;2;63;47;42m  \x1B[39m\x1B[48;2;114;92;74m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;166;158;154m  \x1B[39m\x1B[48;2;180;163;143m  \x1B[39m\x1B[48;2;174;146;113m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;187;171;152m  \x1B[39m\x1B[48;2;164;134;100m  \x1B[39m\x1B[48;2;119;83;57m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;246;243;238m  \x1B[39m\x1B[48;2;177;152;123m  \x1B[39m\x1B[48;2;89;64;51m  \x1B[39m\x1B[48;2;82;65;61m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m          \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;231;222;210m  \x1B[39m\x1B[48;2;119;93;72m  \x1B[39m\x1B[48;2;62;45;40m  \x1B[39m\x1B[48;2;131;114;110m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m          \x1B[39m\x1B[48;2;244;242;238m  \x1B[39m\x1B[48;2;209;195;176m  \x1B[39m\x1B[48;2;145;118;90m  \x1B[39m\x1B[48;2;76;55;46m  \x1B[39m\x1B[48;2;109;86;74m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;254;255;254m  \x1B[39m\x1B[48;2;222;214;202m  \x1B[39m\x1B[48;2;186;170;153m  \x1B[39m\x1B[48;2;178;156;132m  \x1B[39m\x1B[48;2;144;119;97m  \x1B[39m\x1B[48;2;179;162;151m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;244;241;236m  \x1B[39m\x1B[48;2;185;164;142m  \x1B[39m\x1B[48;2;161;143;124m  \x1B[39m\x1B[48;2;181;166;149m  \x1B[39m\x1B[48;2;186;171;156m  \x1B[39m\x1B[48;2;167;154;141m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;225;218;209m  \x1B[39m\x1B[48;2;162;134;108m  \x1B[39m\x1B[48;2;99;72;54m  \x1B[39m\x1B[48;2;120;103;92m  \x1B[39m\x1B[48;2;176;163;149m  \x1B[39m\x1B[48;2;187;177;165m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;254;254;253m  \x1B[39m\x1B[48;2;237;231;228m  \x1B[39m\x1B[48;2;241;235;234m  \x1B[39m\x1B[48;2;199;184;174m  \x1B[39m\x1B[48;2;114;88;70m  \x1B[39m\x1B[48;2;152;134;111m  \x1B[39m\x1B[48;2;170;154;130m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;252;252;251m  \x1B[39m\x1B[48;2;196;184;174m  \x1B[39m\x1B[48;2;209;193;178m  \x1B[39m\x1B[48;2;225;213;205m  \x1B[39m\x1B[48;2;207;195;186m  \x1B[39m\x1B[48;2;191;179;166m  \x1B[39m\x1B[48;2;195;184;168m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;250;250;250m  \x1B[39m\x1B[48;2;215;211;208m  \x1B[39m\x1B[48;2;219;211;204m  \x1B[39m\x1B[48;2;211;204;198m  \x1B[39m\x1B[48;2;228;225;222m  \x1B[39m\x1B[48;2;230;228;226m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    \r\n                    "
With diff:
@@ -1,22 +1,22 @@
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m            \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m    \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m            \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m              \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m              \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m          \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m          \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m        \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;254;254;254m                    \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;221;220;220m  \x1B[39m\x1B[48;2;250;250;249m  \x1B[39m\x1B[48;2;255;255;255m    \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;221;217;216m  \x1B[39m\x1B[48;2;107;91;85m  \x1B[39m\x1B[48;2;229;227;227m  \x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;119;104;100m  \x1B[39m\x1B[48;2;53;40;40m  \x1B[39m\x1B[48;2;166;155;149m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;155;146;144m  \x1B[39m\x1B[48;2;63;47;42m  \x1B[39m\x1B[48;2;114;92;74m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;166;158;154m  \x1B[39m\x1B[48;2;180;163;143m  \x1B[39m\x1B[48;2;174;146;113m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;187;171;152m  \x1B[39m\x1B[48;2;164;134;100m  \x1B[39m\x1B[48;2;119;83;57m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;246;243;238m  \x1B[39m\x1B[48;2;177;152;123m  \x1B[39m\x1B[48;2;89;64;51m  \x1B[39m\x1B[48;2;82;65;61m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m          \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;231;222;210m  \x1B[39m\x1B[48;2;119;93;72m  \x1B[39m\x1B[48;2;62;45;40m  \x1B[39m\x1B[48;2;131;114;110m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m          \x1B[39m\x1B[48;2;244;242;238m  \x1B[39m\x1B[48;2;209;195;176m  \x1B[39m\x1B[48;2;145;118;90m  \x1B[39m\x1B[48;2;76;55;46m  \x1B[39m\x1B[48;2;109;86;74m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;254;255;254m  \x1B[39m\x1B[48;2;222;214;202m  \x1B[39m\x1B[48;2;186;170;153m  \x1B[39m\x1B[48;2;178;156;132m  \x1B[39m\x1B[48;2;144;119;97m  \x1B[39m\x1B[48;2;179;162;151m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;244;241;236m  \x1B[39m\x1B[48;2;185;164;142m  \x1B[39m\x1B[48;2;161;143;124m  \x1B[39m\x1B[48;2;181;166;149m  \x1B[39m\x1B[48;2;186;171;156m  \x1B[39m\x1B[48;2;167;154;141m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;225;218;209m  \x1B[39m\x1B[48;2;162;134;108m  \x1B[39m\x1B[48;2;99;72;54m  \x1B[39m\x1B[48;2;120;103;92m  \x1B[39m\x1B[48;2;176;163;149m  \x1B[39m\x1B[48;2;187;177;165m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;254;254;253m  \x1B[39m\x1B[48;2;237;231;228m  \x1B[39m\x1B[48;2;241;235;234m  \x1B[39m\x1B[48;2;199;184;174m  \x1B[39m\x1B[48;2;114;88;70m  \x1B[39m\x1B[48;2;152;134;111m  \x1B[39m\x1B[48;2;170;154;130m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;252;252;251m  \x1B[39m\x1B[48;2;196;184;174m  \x1B[39m\x1B[48;2;209;193;178m  \x1B[39m\x1B[48;2;225;213;205m  \x1B[39m\x1B[48;2;207;195;186m  \x1B[39m\x1B[48;2;191;179;166m  \x1B[39m\x1B[48;2;195;184;168m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;250;250;250m  \x1B[39m\x1B[48;2;215;211;208m  \x1B[39m\x1B[48;2;219;211;204m  \x1B[39m\x1B[48;2;211;204;198m  \x1B[39m\x1B[48;2;228;225;222m  \x1B[39m\x1B[48;2;230;228;226m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r
                     \r
                     \r


[  FAILED  ] pixelator_tests.test1 (4 ms)
[----------] 1 test from pixelator_tests (4 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (4 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] pixelator_tests.test1

 1 FAILED TEST

    Start 5: image_tests.test3
4/7 Test #4: image_tests.test2 .................   Passed    0.00 sec
    Start 6: stb_image_data_view_tests.test1
5/7 Test #5: image_tests.test3 .................   Passed    0.00 sec
    Start 7: stb_image_data_view_tests.test2
6/7 Test #6: stb_image_data_view_tests.test1 ...   Passed    0.00 sec
7/7 Test #7: stb_image_data_view_tests.test2 ...   Passed    0.00 sec

86% tests passed, 1 tests failed out of 7

Total Test time (real) =   0.02 sec

The following tests FAILED:
	  1 - pixelator_tests.test1 (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
