```
Author: ariyapour
Branch: homework_4
Commit: 0ef6d6f655ceaf241938a4e2e9dbba5d230f15e3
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
|  |  | Inject and build validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
CMake Error at CMakeLists.txt:19:
  Parse error.  Expected a newline, got identifier with text
  "add_subdirectory".


gmake: *** [Makefile:730: cmake_check_build_system] Error 1

```

**`stdout`**
```
-- Configuring incomplete, errors occurred!

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Split string</b></summary>


**`Status code`** 13

**`Input`**
```
echo "hello world" | ./build/examples/split_strings
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,3 +1,3 @@

 Example program that splits strings.
 Please enter a string:
-Your split string: 'hello'  'world'
+Your split string: 'hello' 'world'

```

**`stdout`**
```
Example program that splits strings.
Please enter a string:
Your split string: 'hello'  'world' 
```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
