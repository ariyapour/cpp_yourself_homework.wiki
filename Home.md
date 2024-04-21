```
Author: ariyapour
Branch: homework_5
Commit: 4fafe6606d9311670fe069d5638768603c58086a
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
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/build
Test project /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/build
      Start  6: stb_image_data_view_tests.test1
      Start  7: stb_image_data_view_tests.test2
 1/18 Test  #6: stb_image_data_view_tests.test1 ..................................   Passed    0.00 sec
      Start  2: drawer_tests.test2
 2/18 Test  #7: stb_image_data_view_tests.test2 ..................................   Passed    0.00 sec
      Start  1: pixelator_tests.test1
 3/18 Test  #2: drawer_tests.test2 ...............................................   Passed    0.00 sec
      Start  4: image_tests.test2
 4/18 Test  #1: pixelator_tests.test1 ............................................   Passed    0.00 sec
      Start  5: image_tests.test3
 5/18 Test  #4: image_tests.test2 ................................................   Passed    0.00 sec
      Start  3: image_tests.test1
 6/18 Test  #5: image_tests.test3 ................................................   Passed    0.00 sec
      Start  8: DrawerValidationTest.InitializeWithFixedSize
 7/18 Test  #3: image_tests.test1 ................................................   Passed    0.00 sec
      Start  9: DrawerValidationTest.SetFromImage
 8/18 Test  #8: DrawerValidationTest.InitializeWithFixedSize .....................   Passed    0.00 sec
      Start 10: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
 9/18 Test #10: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start 11: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
10/18 Test  #9: DrawerValidationTest.SetFromImage ................................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.SetFromImage
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.SetFromImage
unknown file: Failure
C++ exception with description "vector::_M_range_check: __n (which is 3) >= this->size() (which is 2)" thrown in the test body.

[  FAILED  ] DrawerValidationTest.SetFromImage (1 ms)
[----------] 1 test from DrawerValidationTest (1 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (1 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.SetFromImage

 1 FAILED TEST

      Start 12: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
11/18 Test #11: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start 13: ImageTest.AtMethodSetsAndReturnsCorrectColor
12/18 Test #12: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from ImageValidationTest
[ RUN      ] ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
unknown file: Failure
C++ exception with description "vector::_M_range_check: __n (which is 201) >= this->size() (which is 200)" thrown in the test body.

[  FAILED  ] ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor (0 ms)
[----------] 1 test from ImageValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor

 1 FAILED TEST

      Start 14: ImageTest.CanBeConstructedByCopyingAnExistingImage
13/18 Test #13: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................   Passed    0.00 sec
      Start 15: ImageTest.CanBeConstructedByMovingAnExistingImage
14/18 Test #14: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............   Passed    0.00 sec
      Start 16: StbImageDataViewValidationTest.Initialization
15/18 Test #15: ImageTest.CanBeConstructedByMovingAnExistingImage ................   Passed    0.00 sec
      Start 17: StbImageDataViewValidationTest.MoveConstructor
16/18 Test #16: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 18: StbImageDataViewValidationTest.MoveAssignmentOperator
17/18 Test #17: StbImageDataViewValidationTest.MoveConstructor ...................   Passed    0.00 sec
18/18 Test #18: StbImageDataViewValidationTest.MoveAssignmentOperator ............   Passed    0.00 sec

89% tests passed, 2 tests failed out of 18

Total Test time (real) =   0.03 sec

The following tests FAILED:
	  9 - DrawerValidationTest.SetFromImage (Failed)
	 12 - ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
