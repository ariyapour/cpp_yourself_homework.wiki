```
Author: ariyapour
Branch: homework_2
Commit: 032e9c7bed4af1ab1c592003a1a0f75840cef434
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Input`**
```
echo You spring fearless clever | ./fortune_teller
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,7 +1,9 @@

 Welcome to the fortune teller program!
 Please enter your name:
-Please enter the time of year when you were born: 
+Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:
+
+Here is your description:
 You, the clever STL guru that eats UB for breakfast

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born: 
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
You, the clever STL guru that eats UB for breakfast

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
