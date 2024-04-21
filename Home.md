```
Author: ariyapour
Branch: homework_5
Commit: bebf6c76ff06611e1659cbd3b8908bed5a10e275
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
|  |  | Inject and build validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/drawer_test.cpp: In member function ‘virtual void DrawerValidationTest_SetFromImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/drawer_test.cpp:22:24: warning: missing initializer for member ‘pixelator::Size::channel’ [-Wmissing-field-initializers]
   22 |   Image image{Size{1, 2}};
      |                        ^
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_ImageCreatedWithSizeHasCorrectSize_Test::TestBody()’:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp:21:32: warning: missing initializer for member ‘pixelator::Size::channel’ [-Wmissing-field-initializers]
   21 |   const Image image{Size{10, 20}};
      |                                ^
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_ImageCreatedWithSizeHasCorrectDefaultColor_Test::TestBody()’:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp:29:32: warning: missing initializer for member ‘pixelator::Size::channel’ [-Wmissing-field-initializers]
   29 |   const Image image{Size{10, 20}};
      |                                ^
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_AtMethodSetsAndReturnsCorrectColor_Test::TestBody()’:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp:41:26: warning: missing initializer for member ‘pixelator::Size::channel’ [-Wmissing-field-initializers]
   41 |   Image image{Size{10, 20}};
      |                          ^
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_CanBeConstructedByCopyingAnExistingImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp:47:26: warning: missing initializer for member ‘pixelator::Size::channel’ [-Wmissing-field-initializers]
   47 |   Image image{Size{10, 20}};
      |                          ^
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_CanBeConstructedByMovingAnExistingImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/image_test.cpp:56:26: warning: missing initializer for member ‘pixelator::Size::channel’ [-Wmissing-field-initializers]
   56 |   Image image{Size{10, 20}};
      |                          ^
In file included from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/stb_image_data_view_test.cpp:4:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/include/gtest/gtest.h: In instantiation of ‘testing::AssertionResult testing::internal::CmpHelperEQ(const char*, const char*, const T1&, const T2&) [with T1 = pixelator::Color; T2 = ftxui::Color]’:
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/include/gtest/gtest.h:1413:23:   required from ‘static testing::AssertionResult testing::internal::EqHelper::Compare(const char*, const char*, const T1&, const T2&) [with T1 = pixelator::Color; T2 = ftxui::Color; typename std::enable_if<((! std::is_integral<_Tp>::value) || (! std::is_pointer<_Dp>::value))>::type* <anonymous> = 0]’
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/validation_tests/stb_image_data_view_test.cpp:21:3:   required from here
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/include/gtest/gtest.h:1394:11: error: no match for ‘operator==’ (operand types are ‘const pixelator::Color’ and ‘const ftxui::Color’)
 1394 |   if (lhs == rhs) {
      |       ~~~~^~~~~~
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/include/gtest/gtest.h:1386:13: note: candidate: ‘bool testing::internal::operator==(testing::internal::faketype, testing::internal::faketype)’
 1386 | inline bool operator==(faketype, faketype) { return true; }
      |             ^~~~~~~~
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/include/gtest/gtest.h:1386:24: note:   no known conversion for argument 1 from ‘const pixelator::Color’ to ‘testing::internal::faketype’
 1386 | inline bool operator==(faketype, faketype) { return true; }
      |                        ^~~~~~~~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:104: validation_tests/CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1504: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- ┌─ FTXUI options ─────────────────────
-- │ FTXUI_ENABLE_INSTALL     : ON
-- │ FTXUI_BUILD_EXAMPLES     : OFF
-- │ FTXUI_QUIET              : OFF
-- │ FTXUI_BUILD_DOCS         : OFF
-- │ FTXUI_BUILD_TESTS        : OFF
-- │ FTXUI_BUILD_TESTS_FUZZER : OFF
-- │ FTXUI_ENABLE_COVERAGE    : OFF
-- │ FTXUI_DEV_WARNINGS       : OFF
-- │ FTXUI_CLANG_TIDY         : OFF
-- └─────────────────────────────────────
-- Configuring done (0.0s)
-- Generating done (0.1s)
-- Build files have been written to: /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/build
[  2%] Built target gtest
[  9%] Built target screen
[ 11%] Built target use_stb_image
[ 13%] Built target gmock
[ 15%] Built target gtest_main
[ 17%] Built target stb_image_data_view
[ 19%] Built target use_ftxui
[ 21%] Built target gmock_main
[ 40%] Built target image
[ 60%] Built target dom
[ 62%] Built target drawer
[ 64%] Built target pixelate_image_test
[ 66%] Built target image_test
[ 68%] Built target stb_image_data_view_test
[ 69%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o
[ 71%] Built target pixelate
[ 72%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o
[ 73%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o
[ 97%] Built target component
[ 99%] Built target drawer_test

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
