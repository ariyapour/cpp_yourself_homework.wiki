```
Author: ariyapour
Branch: homework_5
Commit: f23517e28028ad4232f9534052e3d37889882075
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
3/7 Test #4: image_tests.test2 .................   Passed    0.00 sec
    Start 5: image_tests.test3
4/7 Test #5: image_tests.test3 .................   Passed    0.00 sec
    Start 6: stb_image_data_view_tests.test1
5/7 Test #6: stb_image_data_view_tests.test1 ...   Passed    0.00 sec
    Start 7: stb_image_data_view_tests.test2
6/7 Test #1: pixelator_tests.test1 .............***Failed    0.02 sec
Running main() from /tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = pixelator_tests.test1
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from pixelator_tests
[ RUN      ] pixelator_tests.test1
Loded image size: 268 X 273
Image color at 100X150: 155 140 133
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 255 255
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 228 228 227
Setting new color: 171 168 168
Setting new color: 250 250 250
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 231 230 230
Setting new color: 163 158 158
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 191 187 186
Setting new color: 55 37 34
Setting new color: 47 26 21
Setting new color: 172 170 170
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 243 242 242
Setting new color: 42 28 26
Setting new color: 120 113 112
Setting new color: 248 248 248
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 212 209 208
Setting new color: 61 37 31
Setting new color: 79 44 30
Setting new color: 84 48 32
Setting new color: 139 130 129
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 118 104 100
Setting new color: 73 46 31
Setting new color: 92 82 82
Setting new color: 235 234 234
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 239 238 238
Setting new color: 75 57 56
Setting new color: 73 43 33
Setting new color: 114 78 53
Setting new color: 122 84 58
Setting new color: 152 140 138
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 222 219 218
Setting new color: 82 50 36
Setting new color: 63 39 31
Setting new color: 58 45 45
Setting new color: 185 180 180
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 253 253 253
Setting new color: 109 98 96
Setting new color: 60 36 29
Setting new color: 88 63 53
Setting new color: 148 116 92
Setting new color: 129 89 68
Setting new color: 184 176 174
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 133 115 109
Setting new color: 78 48 34
Setting new color: 40 25 23
Setting new color: 37 24 24
Setting new color: 121 114 114
Setting new color: 243 242 242
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 137 128 128
Setting new color: 52 31 27
Setting new color: 102 80 69
Setting new color: 141 119 107
Setting new color: 160 138 125
Setting new color: 146 120 106
Setting new color: 214 209 208
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 199 193 191
Setting new color: 88 64 57
Setting new color: 44 25 23
Setting new color: 32 20 21
Setting new color: 33 21 22
Setting new color: 76 64 63
Setting new color: 165 157 155
Setting new color: 233 231 230
Setting new color: 254 254 254
Setting new color: 247 246 244
Setting new color: 246 245 244
Setting new color: 248 247 246
Setting new color: 250 249 248
Setting new color: 251 251 250
Setting new color: 252 251 251
Setting new color: 253 253 253
Setting new color: 250 250 249
Setting new color: 250 249 248
Setting new color: 249 249 248
Setting new color: 249 249 248
Setting new color: 254 254 254
Setting new color: 250 249 249
Setting new color: 158 150 148
Setting new color: 55 36 32
Setting new color: 81 59 50
Setting new color: 114 90 78
Setting new color: 130 102 90
Setting new color: 143 118 104
Setting new color: 118 90 77
Setting new color: 229 228 227
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 238 238 237
Setting new color: 80 61 57
Setting new color: 73 53 47
Setting new color: 39 24 23
Setting new color: 36 22 23
Setting new color: 33 21 21
Setting new color: 54 38 36
Setting new color: 86 68 63
Setting new color: 184 170 157
Setting new color: 219 206 192
Setting new color: 243 237 231
Setting new color: 246 241 236
Setting new color: 246 242 238
Setting new color: 247 243 240
Setting new color: 244 241 238
Setting new color: 245 243 241
Setting new color: 246 243 239
Setting new color: 244 240 234
Setting new color: 242 235 227
Setting new color: 234 224 214
Setting new color: 216 206 195
Setting new color: 130 118 113
Setting new color: 84 66 60
Setting new color: 63 42 36
Setting new color: 95 67 55
Setting new color: 117 91 80
Setting new color: 123 105 98
Setting new color: 137 116 107
Setting new color: 116 94 85
Setting new color: 248 247 247
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 159 148 145
Setting new color: 130 113 107
Setting new color: 83 66 61
Setting new color: 41 26 25
Setting new color: 49 33 31
Setting new color: 39 27 29
Setting new color: 78 54 43
Setting new color: 186 162 132
Setting new color: 213 195 173
Setting new color: 242 233 222
Setting new color: 244 234 222
Setting new color: 246 240 234
Setting new color: 250 246 245
Setting new color: 251 247 247
Setting new color: 250 248 248
Setting new color: 250 246 244
Setting new color: 250 245 241
Setting new color: 241 229 216
Setting new color: 227 213 195
Setting new color: 186 163 142
Setting new color: 94 75 69
Setting new color: 69 47 42
Setting new color: 81 60 52
Setting new color: 115 92 81
Setting new color: 114 91 83
Setting new color: 107 84 77
Setting new color: 116 89 78
Setting new color: 123 98 89
Setting new color: 252 252 252
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 252 252 252
Setting new color: 168 160 157
Setting new color: 122 106 101
Setting new color: 97 81 75
Setting new color: 57 41 37
Setting new color: 55 32 28
Setting new color: 47 29 27
Setting new color: 60 39 33
Setting new color: 138 110 85
Setting new color: 184 158 126
Setting new color: 228 210 187
Setting new color: 236 220 198
Setting new color: 232 216 197
Setting new color: 237 225 207
Setting new color: 234 221 205
Setting new color: 241 230 218
Setting new color: 241 231 219
Setting new color: 241 229 215
Setting new color: 214 191 164
Setting new color: 154 124 97
Setting new color: 82 62 51
Setting new color: 69 47 41
Setting new color: 75 54 48
Setting new color: 87 67 59
Setting new color: 95 75 68
Setting new color: 96 73 67
Setting new color: 104 78 68
Setting new color: 101 72 59
Setting new color: 136 123 117
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 252 252 252
Setting new color: 145 140 139
Setting new color: 60 45 44
Setting new color: 79 60 54
Setting new color: 58 43 38
Setting new color: 41 24 22
Setting new color: 73 54 44
Setting new color: 91 74 60
Setting new color: 141 112 83
Setting new color: 200 174 141
Setting new color: 219 197 166
Setting new color: 219 197 166
Setting new color: 216 191 159
Setting new color: 202 174 138
Setting new color: 191 161 126
Setting new color: 205 179 146
Setting new color: 213 188 155
Setting new color: 216 193 160
Setting new color: 211 187 153
Setting new color: 168 138 101
Setting new color: 124 98 74
Setting new color: 114 89 67
Setting new color: 79 56 44
Setting new color: 75 56 47
Setting new color: 70 51 46
Setting new color: 71 52 46
Setting new color: 80 62 57
Setting new color: 79 58 53
Setting new color: 154 144 142
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 142 138 137
Setting new color: 46 33 30
Setting new color: 63 51 46
Setting new color: 86 75 67
Setting new color: 104 91 79
Setting new color: 132 111 92
Setting new color: 171 147 121
Setting new color: 192 167 134
Setting new color: 200 174 138
Setting new color: 207 180 146
Setting new color: 191 163 127
Setting new color: 176 143 104
Setting new color: 171 139 102
Setting new color: 151 116 83
Setting new color: 161 128 93
Setting new color: 163 129 90
Setting new color: 181 149 109
Setting new color: 208 183 148
Setting new color: 189 159 125
Setting new color: 173 144 107
Setting new color: 148 120 90
Setting new color: 155 131 103
Setting new color: 140 117 92
Setting new color: 97 79 63
Setting new color: 70 50 43
Setting new color: 68 45 37
Setting new color: 66 47 43
Setting new color: 160 154 153
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 127 119 118
Setting new color: 82 67 60
Setting new color: 144 130 119
Setting new color: 181 168 152
Setting new color: 200 183 161
Setting new color: 195 175 149
Setting new color: 196 171 141
Setting new color: 184 155 121
Setting new color: 176 145 109
Setting new color: 171 140 104
Setting new color: 157 125 93
Setting new color: 121 82 51
Setting new color: 138 101 69
Setting new color: 119 82 54
Setting new color: 129 93 63
Setting new color: 129 92 60
Setting new color: 118 81 51
Setting new color: 153 117 80
Setting new color: 176 145 109
Setting new color: 169 136 97
Setting new color: 178 149 116
Setting new color: 187 161 130
Setting new color: 187 166 141
Setting new color: 187 170 149
Setting new color: 141 122 106
Setting new color: 99 76 64
Setting new color: 55 41 38
Setting new color: 160 154 154
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 169 164 162
Setting new color: 126 111 100
Setting new color: 187 172 156
Setting new color: 198 180 160
Setting new color: 196 175 148
Setting new color: 192 168 137
Setting new color: 171 141 105
Setting new color: 153 118 82
Setting new color: 144 110 78
Setting new color: 134 98 67
Setting new color: 126 91 66
Setting new color: 103 66 41
Setting new color: 102 67 44
Setting new color: 109 72 47
Setting new color: 105 69 46
Setting new color: 94 59 39
Setting new color: 81 47 30
Setting new color: 105 67 41
Setting new color: 140 106 74
Setting new color: 148 111 75
Setting new color: 165 133 96
Setting new color: 183 156 122
Setting new color: 194 170 143
Setting new color: 199 180 158
Setting new color: 192 173 154
Setting new color: 159 142 125
Setting new color: 117 100 89
Setting new color: 177 174 172
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 186 183 181
Setting new color: 130 117 103
Setting new color: 185 166 143
Setting new color: 192 172 145
Setting new color: 180 156 124
Setting new color: 172 142 107
Setting new color: 150 117 79
Setting new color: 131 94 61
Setting new color: 128 94 69
Setting new color: 109 77 56
Setting new color: 93 64 48
Setting new color: 88 55 37
Setting new color: 79 48 31
Setting new color: 86 55 36
Setting new color: 84 50 32
Setting new color: 82 52 35
Setting new color: 75 43 28
Setting new color: 103 67 42
Setting new color: 132 100 71
Setting new color: 130 93 61
Setting new color: 153 119 84
Setting new color: 172 143 109
Setting new color: 185 159 129
Setting new color: 198 177 151
Setting new color: 199 178 154
Setting new color: 198 182 162
Setting new color: 157 142 128
Setting new color: 217 214 213
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 250 249 249
Setting new color: 144 130 121
Setting new color: 158 136 111
Setting new color: 183 158 130
Setting new color: 183 157 124
Setting new color: 169 140 104
Setting new color: 158 124 89
Setting new color: 127 91 60
Setting new color: 117 79 52
Setting new color: 114 78 56
Setting new color: 108 80 65
Setting new color: 73 47 35
Setting new color: 93 61 41
Setting new color: 57 32 22
Setting new color: 63 37 26
Setting new color: 76 53 45
Setting new color: 66 44 33
Setting new color: 71 42 28
Setting new color: 90 61 45
Setting new color: 130 95 68
Setting new color: 129 93 64
Setting new color: 142 108 75
Setting new color: 160 128 94
Setting new color: 177 150 117
Setting new color: 189 164 134
Setting new color: 193 170 144
Setting new color: 180 157 131
Setting new color: 121 105 91
Setting new color: 170 166 167
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 227 220 214
Setting new color: 173 150 125
Setting new color: 186 161 130
Setting new color: 174 145 111
Setting new color: 160 128 90
Setting new color: 148 113 77
Setting new color: 137 100 69
Setting new color: 102 66 43
Setting new color: 92 56 37
Setting new color: 100 66 45
Setting new color: 76 55 48
Setting new color: 61 35 25
Setting new color: 77 48 33
Setting new color: 45 25 20
Setting new color: 57 36 26
Setting new color: 99 86 83
Setting new color: 74 60 54
Setting new color: 71 44 30
Setting new color: 80 53 40
Setting new color: 128 95 70
Setting new color: 122 87 58
Setting new color: 128 91 61
Setting new color: 155 122 89
Setting new color: 165 135 103
Setting new color: 177 150 119
Setting new color: 182 154 124
Setting new color: 174 147 117
Setting new color: 143 121 98
Setting new color: 138 128 123
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 251 249 247
Setting new color: 208 191 171
Setting new color: 199 178 150
Setting new color: 186 162 131
Setting new color: 155 123 87
Setting new color: 133 98 67
Setting new color: 128 93 66
Setting new color: 123 89 64
Setting new color: 92 62 45
Setting new color: 81 52 41
Setting new color: 72 47 37
Setting new color: 49 30 27
Setting new color: 54 31 24
Setting new color: 59 35 24
Setting new color: 37 23 23
Setting new color: 122 109 106
Setting new color: 142 130 127
Setting new color: 66 51 47
Setting new color: 65 40 30
Setting new color: 66 43 36
Setting new color: 94 62 45
Setting new color: 94 59 39
Setting new color: 115 77 53
Setting new color: 136 100 69
Setting new color: 152 118 87
Setting new color: 161 129 97
Setting new color: 163 130 97
Setting new color: 171 143 111
Setting new color: 173 146 117
Setting new color: 130 110 96
Setting new color: 227 225 223
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 244 239 233
Setting new color: 209 190 167
Setting new color: 192 169 141
Setting new color: 177 149 117
Setting new color: 118 85 59
Setting new color: 90 64 49
Setting new color: 101 73 59
Setting new color: 99 69 54
Setting new color: 81 55 43
Setting new color: 63 40 32
Setting new color: 47 30 25
Setting new color: 35 22 22
Setting new color: 39 23 21
Setting new color: 43 24 21
Setting new color: 64 54 52
Setting new color: 175 165 164
Setting new color: 140 129 125
Setting new color: 60 45 41
Setting new color: 61 40 32
Setting new color: 52 33 28
Setting new color: 61 39 32
Setting new color: 93 65 52
Setting new color: 123 92 71
Setting new color: 132 99 72
Setting new color: 128 95 70
Setting new color: 117 83 59
Setting new color: 117 82 55
Setting new color: 160 129 97
Setting new color: 181 154 125
Setting new color: 196 173 149
Setting new color: 210 201 191
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 234 227 216
Setting new color: 197 176 150
Setting new color: 187 161 130
Setting new color: 154 124 92
Setting new color: 88 60 47
Setting new color: 52 35 31
Setting new color: 80 57 47
Setting new color: 77 68 65
Setting new color: 55 43 46
Setting new color: 77 65 63
Setting new color: 56 38 34
Setting new color: 46 28 26
Setting new color: 30 17 18
Setting new color: 40 29 28
Setting new color: 129 121 119
Setting new color: 220 216 217
Setting new color: 184 175 173
Setting new color: 68 56 52
Setting new color: 43 28 28
Setting new color: 51 32 29
Setting new color: 89 65 55
Setting new color: 90 65 54
Setting new color: 97 73 60
Setting new color: 106 83 68
Setting new color: 107 81 65
Setting new color: 79 54 42
Setting new color: 76 50 38
Setting new color: 118 86 61
Setting new color: 172 143 113
Setting new color: 195 172 148
Setting new color: 218 206 193
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 253 253
Setting new color: 221 209 191
Setting new color: 192 170 142
Setting new color: 170 143 111
Setting new color: 105 79 63
Setting new color: 51 34 31
Setting new color: 63 45 40
Setting new color: 102 77 64
Setting new color: 156 153 154
Setting new color: 110 104 112
Setting new color: 87 76 79
Setting new color: 131 126 129
Setting new color: 68 50 46
Setting new color: 40 23 22
Setting new color: 49 37 36
Setting new color: 191 185 186
Setting new color: 238 234 236
Setting new color: 203 197 196
Setting new color: 55 44 42
Setting new color: 55 35 31
Setting new color: 92 67 56
Setting new color: 112 100 97
Setting new color: 99 91 93
Setting new color: 86 75 80
Setting new color: 128 125 130
Setting new color: 128 105 89
Setting new color: 86 62 52
Setting new color: 80 57 49
Setting new color: 76 51 42
Setting new color: 133 104 81
Setting new color: 178 155 130
Setting new color: 224 216 207
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 249 247 244
Setting new color: 214 197 176
Setting new color: 188 164 137
Setting new color: 130 100 72
Setting new color: 68 47 41
Setting new color: 46 30 27
Setting new color: 56 39 35
Setting new color: 70 49 43
Setting new color: 149 132 124
Setting new color: 165 166 174
Setting new color: 168 168 176
Setting new color: 176 174 177
Setting new color: 104 83 79
Setting new color: 56 37 34
Setting new color: 69 59 61
Setting new color: 214 208 211
Setting new color: 243 241 246
Setting new color: 207 200 202
Setting new color: 80 68 66
Setting new color: 84 58 48
Setting new color: 126 110 112
Setting new color: 188 189 195
Setting new color: 155 150 157
Setting new color: 121 115 124
Setting new color: 165 160 164
Setting new color: 125 95 78
Setting new color: 93 68 57
Setting new color: 87 65 54
Setting new color: 84 60 49
Setting new color: 114 85 66
Setting new color: 169 145 120
Setting new color: 223 214 203
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 240 233 225
Setting new color: 212 193 169
Setting new color: 176 150 119
Setting new color: 119 88 62
Setting new color: 70 47 37
Setting new color: 61 46 43
Setting new color: 51 35 33
Setting new color: 66 48 42
Setting new color: 102 77 66
Setting new color: 127 97 81
Setting new color: 136 110 96
Setting new color: 132 98 79
Setting new color: 115 82 70
Setting new color: 74 58 56
Setting new color: 153 142 142
Setting new color: 226 217 219
Setting new color: 239 232 234
Setting new color: 230 223 226
Setting new color: 137 126 125
Setting new color: 83 56 49
Setting new color: 154 121 107
Setting new color: 154 140 134
Setting new color: 178 175 178
Setting new color: 169 160 160
Setting new color: 149 121 106
Setting new color: 109 84 69
Setting new color: 90 67 56
Setting new color: 88 64 55
Setting new color: 91 65 53
Setting new color: 118 90 71
Setting new color: 167 145 123
Setting new color: 224 216 208
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 244 240 235
Setting new color: 229 219 207
Setting new color: 202 181 153
Setting new color: 167 141 108
Setting new color: 119 89 62
Setting new color: 80 53 38
Setting new color: 50 31 26
Setting new color: 68 51 49
Setting new color: 61 44 40
Setting new color: 72 53 48
Setting new color: 90 67 58
Setting new color: 82 57 48
Setting new color: 100 70 57
Setting new color: 98 71 61
Setting new color: 149 137 136
Setting new color: 219 209 209
Setting new color: 234 225 226
Setting new color: 242 234 238
Setting new color: 230 222 224
Setting new color: 218 210 213
Setting new color: 101 80 73
Setting new color: 132 102 89
Setting new color: 123 87 70
Setting new color: 134 104 88
Setting new color: 126 93 74
Setting new color: 95 69 55
Setting new color: 84 61 52
Setting new color: 77 56 48
Setting new color: 86 62 53
Setting new color: 89 63 48
Setting new color: 129 100 77
Setting new color: 180 160 138
Setting new color: 231 227 222
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 253 253 253
Setting new color: 237 233 228
Setting new color: 231 223 215
Setting new color: 224 213 200
Setting new color: 190 167 140
Setting new color: 169 144 115
Setting new color: 154 127 99
Setting new color: 123 95 74
Setting new color: 86 64 56
Setting new color: 57 39 36
Setting new color: 74 54 50
Setting new color: 76 53 46
Setting new color: 65 46 41
Setting new color: 84 58 50
Setting new color: 114 86 70
Setting new color: 143 122 113
Setting new color: 197 187 185
Setting new color: 220 205 200
Setting new color: 234 220 219
Setting new color: 237 220 220
Setting new color: 231 217 216
Setting new color: 225 217 217
Setting new color: 179 165 165
Setting new color: 94 66 54
Setting new color: 77 48 37
Setting new color: 60 36 28
Setting new color: 70 46 38
Setting new color: 84 61 54
Setting new color: 85 62 54
Setting new color: 88 66 58
Setting new color: 93 67 56
Setting new color: 104 75 57
Setting new color: 144 114 89
Setting new color: 187 167 146
Setting new color: 245 243 240
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 248 247 246
Setting new color: 231 224 216
Setting new color: 221 211 199
Setting new color: 212 201 185
Setting new color: 190 170 143
Setting new color: 171 145 114
Setting new color: 152 122 92
Setting new color: 129 98 68
Setting new color: 94 67 47
Setting new color: 67 48 44
Setting new color: 67 49 42
Setting new color: 89 63 48
Setting new color: 101 74 59
Setting new color: 140 115 97
Setting new color: 185 168 159
Setting new color: 225 219 221
Setting new color: 222 209 209
Setting new color: 190 159 151
Setting new color: 201 162 153
Setting new color: 217 176 169
Setting new color: 187 152 144
Setting new color: 202 181 174
Setting new color: 230 222 223
Setting new color: 168 148 138
Setting new color: 105 77 62
Setting new color: 75 49 41
Setting new color: 66 45 39
Setting new color: 84 61 55
Setting new color: 84 61 53
Setting new color: 73 50 41
Setting new color: 79 52 38
Setting new color: 120 88 62
Setting new color: 155 128 99
Setting new color: 187 169 147
Setting new color: 241 238 234
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 237 234 231
Setting new color: 222 212 198
Setting new color: 211 198 183
Setting new color: 202 190 174
Setting new color: 195 179 158
Setting new color: 196 174 150
Setting new color: 164 138 108
Setting new color: 149 119 94
Setting new color: 140 112 92
Setting new color: 112 91 81
Setting new color: 119 99 90
Setting new color: 143 123 110
Setting new color: 170 149 131
Setting new color: 204 189 181
Setting new color: 232 225 228
Setting new color: 236 231 234
Setting new color: 237 231 235
Setting new color: 232 221 220
Setting new color: 222 186 185
Setting new color: 214 168 165
Setting new color: 226 209 204
Setting new color: 234 225 226
Setting new color: 237 233 237
Setting new color: 231 225 227
Setting new color: 199 184 179
Setting new color: 134 113 102
Setting new color: 102 76 59
Setting new color: 77 49 35
Setting new color: 85 57 44
Setting new color: 92 63 47
Setting new color: 116 85 63
Setting new color: 146 115 84
Setting new color: 168 141 111
Setting new color: 187 169 148
Setting new color: 223 217 210
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 231 226 217
Setting new color: 216 204 188
Setting new color: 197 183 163
Setting new color: 194 181 166
Setting new color: 196 183 167
Setting new color: 196 178 158
Setting new color: 185 163 137
Setting new color: 142 113 83
Setting new color: 129 99 68
Setting new color: 126 99 73
Setting new color: 121 96 76
Setting new color: 151 126 107
Setting new color: 174 152 134
Setting new color: 220 210 208
Setting new color: 231 224 228
Setting new color: 231 222 225
Setting new color: 229 218 217
Setting new color: 220 203 200
Setting new color: 218 188 184
Setting new color: 215 184 180
Setting new color: 221 204 202
Setting new color: 230 220 221
Setting new color: 237 230 233
Setting new color: 236 229 233
Setting new color: 233 227 230
Setting new color: 199 187 180
Setting new color: 138 117 104
Setting new color: 125 103 90
Setting new color: 128 106 91
Setting new color: 132 107 89
Setting new color: 155 129 106
Setting new color: 171 147 122
Setting new color: 184 164 139
Setting new color: 202 186 165
Setting new color: 217 211 202
Setting new color: 254 254 254
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 249 248 246
Setting new color: 221 210 197
Setting new color: 197 181 161
Setting new color: 183 166 146
Setting new color: 187 173 157
Setting new color: 186 172 155
Setting new color: 188 171 149
Setting new color: 184 161 134
Setting new color: 165 139 109
Setting new color: 151 126 100
Setting new color: 137 112 92
Setting new color: 133 108 88
Setting new color: 145 122 106
Setting new color: 169 150 136
Setting new color: 216 206 206
Setting new color: 222 214 215
Setting new color: 218 208 208
Setting new color: 204 186 181
Setting new color: 205 180 179
Setting new color: 218 195 195
Setting new color: 226 204 204
Setting new color: 215 188 187
Setting new color: 210 189 187
Setting new color: 226 216 218
Setting new color: 233 226 230
Setting new color: 231 224 228
Setting new color: 214 204 204
Setting new color: 156 137 127
Setting new color: 149 128 113
Setting new color: 142 119 102
Setting new color: 148 120 96
Setting new color: 155 127 99
Setting new color: 166 138 107
Setting new color: 184 160 131
Setting new color: 199 182 160
Setting new color: 206 198 189
Setting new color: 251 251 250
Setting new color: 255 255 255
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 234 229 223
Setting new color: 217 205 188
Setting new color: 193 176 155
Setting new color: 162 138 114
Setting new color: 165 145 123
Setting new color: 176 160 143
Setting new color: 181 165 148
Setting new color: 197 181 164
Setting new color: 188 170 150
Setting new color: 176 153 127
Setting new color: 161 138 111
Setting new color: 149 128 108
Setting new color: 155 134 117
Setting new color: 132 110 93
Setting new color: 166 149 139
Setting new color: 195 185 181
Setting new color: 189 175 169
Setting new color: 196 180 175
Setting new color: 209 197 194
Setting new color: 215 202 199
Setting new color: 211 196 192
Setting new color: 217 204 202
Setting new color: 210 196 194
Setting new color: 197 183 180
Setting new color: 216 209 210
Setting new color: 219 211 213
Setting new color: 191 181 176
Setting new color: 157 140 126
Setting new color: 162 142 129
Setting new color: 172 152 136
Setting new color: 167 144 118
Setting new color: 165 139 110
Setting new color: 191 168 141
Setting new color: 201 184 163
Setting new color: 202 188 173
Setting new color: 216 209 202
Setting new color: 246 245 244
Setting new color: 255 255 255
Setting new color: 254 254 254
Setting new color: 239 237 233
Setting new color: 231 223 211
Setting new color: 220 208 192
Setting new color: 197 181 161
Setting new color: 182 163 143
Setting new color: 169 149 127
Setting new color: 180 163 146
Setting new color: 179 165 149
Setting new color: 176 161 144
Setting new color: 192 177 158
Setting new color: 190 174 156
Setting new color: 184 167 147
Setting new color: 177 158 139
Setting new color: 147 129 108
Setting new color: 147 131 112
Setting new color: 148 135 120
Setting new color: 173 162 152
Setting new color: 183 172 165
Setting new color: 192 184 177
Setting new color: 198 188 186
Setting new color: 202 193 189
Setting new color: 199 189 185
Setting new color: 211 202 201
Setting new color: 211 201 200
Setting new color: 197 187 182
Setting new color: 193 184 181
Setting new color: 189 178 172
Setting new color: 159 143 131
Setting new color: 164 147 132
Setting new color: 168 147 131
Setting new color: 181 162 143
Setting new color: 185 163 144
Setting new color: 191 170 143
Setting new color: 197 178 154
Setting new color: 208 194 179
Setting new color: 204 194 184
Setting new color: 226 218 213
Setting new color: 227 222 219
Setting new color: 255 255 255
Setting new color: 244 242 240
Setting new color: 233 225 213
Setting new color: 219 201 179
Setting new color: 172 146 118
Setting new color: 139 114 90
Setting new color: 150 132 114
Setting new color: 171 156 138
Setting new color: 166 146 126
Setting new color: 172 155 135
Setting new color: 180 164 150
Setting new color: 188 174 161
Setting new color: 191 178 164
Setting new color: 194 182 168
Setting new color: 190 178 166
Setting new color: 184 171 160
Setting new color: 177 167 156
Setting new color: 172 164 154
Setting new color: 174 165 156
Setting new color: 176 168 159
Setting new color: 178 169 161
Setting new color: 176 167 159
Setting new color: 184 175 169
Setting new color: 179 169 164
Setting new color: 192 183 180
Setting new color: 192 184 179
Setting new color: 195 187 184
Setting new color: 183 174 167
Setting new color: 159 144 128
Setting new color: 165 147 129
Setting new color: 178 159 140
Setting new color: 195 178 161
Setting new color: 197 179 161
Setting new color: 200 182 159
Setting new color: 205 188 168
Setting new color: 208 196 183
Setting new color: 202 192 181
Setting new color: 205 196 191
Setting new color: 224 217 215
Setting new color: 242 235 232
Setting new color: 255 255 255
Setting new color: 238 235 231
Setting new color: 216 202 184
Setting new color: 188 164 138
Setting new color: 142 109 76
Setting new color: 114 82 54
Setting new color: 101 78 60
Setting new color: 108 90 77
Setting new color: 148 131 118
Setting new color: 162 144 125
Setting new color: 183 167 151
Setting new color: 178 163 147
Setting new color: 190 178 167
Setting new color: 189 178 166
Setting new color: 188 177 165
Setting new color: 187 176 166
Setting new color: 193 183 175
Setting new color: 189 181 173
Setting new color: 183 174 167
Setting new color: 176 167 158
Setting new color: 179 169 160
Setting new color: 171 161 151
Setting new color: 168 158 145
Setting new color: 169 160 146
Setting new color: 172 162 151
Setting new color: 180 170 161
Setting new color: 186 177 168
Setting new color: 191 180 172
Setting new color: 187 171 153
Setting new color: 189 171 153
Setting new color: 199 182 165
Setting new color: 200 182 163
Setting new color: 199 180 158
Setting new color: 206 190 174
Setting new color: 208 193 177
Setting new color: 210 198 190
Setting new color: 208 199 194
Setting new color: 205 197 192
Setting new color: 212 201 192
Setting new color: 235 227 222
Setting new color: 255 255 255
Setting new color: 233 230 225
Setting new color: 205 188 168
Setting new color: 181 155 125
Setting new color: 142 110 73
Setting new color: 128 94 63
Setting new color: 109 76 53
Setting new color: 84 61 48
Setting new color: 72 58 51
Setting new color: 109 97 92
Setting new color: 136 119 104
Setting new color: 183 169 156
Setting new color: 184 171 159
Setting new color: 183 173 159
Setting new color: 186 175 164
Setting new color: 185 175 163
Setting new color: 184 175 164
Setting new color: 182 173 160
Setting new color: 183 173 162
Setting new color: 186 177 166
Setting new color: 188 178 168
Setting new color: 188 178 169
Setting new color: 189 179 169
Setting new color: 188 178 167
Setting new color: 190 180 168
Setting new color: 195 185 174
Setting new color: 203 194 185
Setting new color: 209 198 192
Setting new color: 210 198 187
Setting new color: 210 197 184
Setting new color: 211 197 183
Setting new color: 212 197 182
Setting new color: 213 198 182
Setting new color: 209 195 180
Setting new color: 209 199 190
Setting new color: 215 206 201
Setting new color: 216 207 204
Setting new color: 219 211 209
Setting new color: 216 206 197
Setting new color: 226 215 203
Setting new color: 255 255 255
Setting new color: 230 225 221
Setting new color: 198 182 163
Setting new color: 189 165 140
Setting new color: 167 139 111
Setting new color: 141 108 79
Setting new color: 126 91 62
Setting new color: 105 71 48
Setting new color: 79 53 42
Setting new color: 60 42 35
Setting new color: 95 80 75
Setting new color: 127 110 96
Setting new color: 158 143 128
Setting new color: 179 168 154
Setting new color: 186 175 164
Setting new color: 189 180 168
Setting new color: 191 182 171
Setting new color: 191 181 169
Setting new color: 192 182 172
Setting new color: 191 181 172
Setting new color: 187 177 164
Setting new color: 195 185 174
Setting new color: 192 183 170
Setting new color: 198 187 173
Setting new color: 198 188 172
Setting new color: 207 198 187
Setting new color: 220 212 207
Setting new color: 218 209 203
Setting new color: 223 214 208
Setting new color: 223 213 207
Setting new color: 224 214 207
Setting new color: 222 211 202
Setting new color: 218 206 198
Setting new color: 214 203 195
Setting new color: 215 206 200
Setting new color: 215 206 199
Setting new color: 220 210 205
Setting new color: 214 204 196
Setting new color: 217 207 197
Setting new color: 230 220 210
Setting new color: 255 255 255
Setting new color: 220 216 210
Setting new color: 205 192 179
Setting new color: 217 206 198
Setting new color: 222 213 207
Setting new color: 198 181 165
Setting new color: 148 120 96
Setting new color: 122 88 60
Setting new color: 95 63 46
Setting new color: 75 46 33
Setting new color: 75 52 41
Setting new color: 87 67 53
Setting new color: 136 117 95
Setting new color: 154 138 119
Setting new color: 164 149 130
Setting new color: 174 161 147
Setting new color: 174 161 144
Setting new color: 189 178 166
Setting new color: 193 182 173
Setting new color: 193 183 174
Setting new color: 196 186 175
Setting new color: 201 191 182
Setting new color: 200 191 180
Setting new color: 202 192 181
Setting new color: 198 188 171
Setting new color: 199 187 169
Setting new color: 205 193 179
Setting new color: 204 192 174
Setting new color: 207 195 179
Setting new color: 212 201 188
Setting new color: 208 197 183
Setting new color: 208 198 184
Setting new color: 211 201 191
Setting new color: 211 201 192
Setting new color: 214 203 195
Setting new color: 215 205 194
Setting new color: 209 197 185
Setting new color: 207 192 177
Setting new color: 208 196 183
Setting new color: 212 197 181
Setting new color: 242 241 240
Setting new color: 232 229 226
Setting new color: 240 235 235
Setting new color: 244 240 241
Setting new color: 245 241 242
Setting new color: 244 240 239
Setting new color: 227 216 211
Setting new color: 188 172 157
Setting new color: 114 84 63
Setting new color: 97 67 52
Setting new color: 78 45 29
Setting new color: 109 86 69
Setting new color: 137 118 94
Setting new color: 142 123 95
Setting new color: 158 141 118
Setting new color: 156 140 113
Setting new color: 164 150 128
Setting new color: 167 152 131
Setting new color: 167 152 129
Setting new color: 172 158 138
Setting new color: 180 166 148
Setting new color: 185 172 157
Setting new color: 188 176 160
Setting new color: 189 177 160
Setting new color: 187 174 154
Setting new color: 184 169 146
Setting new color: 199 186 167
Setting new color: 206 192 171
Setting new color: 206 193 173
Setting new color: 195 180 158
Setting new color: 198 185 167
Setting new color: 199 185 170
Setting new color: 196 183 166
Setting new color: 199 186 171
Setting new color: 206 196 183
Setting new color: 202 191 178
Setting new color: 196 183 170
Setting new color: 193 181 169
Setting new color: 186 170 156
Setting new color: 185 166 146
Setting new color: 247 245 246
Setting new color: 243 239 238
Setting new color: 240 232 228
Setting new color: 244 240 241
Setting new color: 244 242 243
Setting new color: 244 239 240
Setting new color: 242 236 233
Setting new color: 239 233 229
Setting new color: 214 203 192
Setting new color: 150 128 110
Setting new color: 90 59 41
Setting new color: 130 106 84
Setting new color: 140 122 100
Setting new color: 147 129 103
Setting new color: 167 149 124
Setting new color: 169 152 127
Setting new color: 166 150 121
Setting new color: 166 149 118
Setting new color: 173 158 135
Setting new color: 177 161 139
Setting new color: 175 160 137
Setting new color: 179 166 146
Setting new color: 188 176 160
Setting new color: 193 182 167
Setting new color: 198 187 173
Setting new color: 207 197 182
Setting new color: 209 197 179
Setting new color: 215 204 187
Setting new color: 222 211 199
Setting new color: 221 210 199
Setting new color: 224 215 206
Setting new color: 213 202 193
Setting new color: 207 196 185
Setting new color: 207 196 186
Setting new color: 205 195 185
Setting new color: 212 202 194
Setting new color: 207 198 190
Setting new color: 203 194 187
Setting new color: 198 188 182
Setting new color: 178 161 147
Setting new color: 243 239 237
Setting new color: 222 206 192
Setting new color: 227 214 201
Setting new color: 238 231 226
Setting new color: 221 203 187
Setting new color: 238 230 226
Setting new color: 236 228 221
Setting new color: 239 231 226
Setting new color: 237 230 224
Setting new color: 208 195 185
Setting new color: 133 108 90
Setting new color: 127 99 73
Setting new color: 142 123 103
Setting new color: 166 149 127
Setting new color: 188 173 154
Setting new color: 185 169 147
Setting new color: 183 166 142
Setting new color: 184 167 143
Setting new color: 172 153 123
Setting new color: 193 180 161
Setting new color: 187 173 154
Setting new color: 197 187 175
Setting new color: 208 198 190
Setting new color: 202 192 181
Setting new color: 212 202 193
Setting new color: 217 207 198
Setting new color: 225 215 206
Setting new color: 224 215 205
Setting new color: 230 219 210
Setting new color: 225 213 206
Setting new color: 228 216 205
Setting new color: 228 216 211
Setting new color: 229 218 215
Setting new color: 213 204 199
Setting new color: 212 204 197
Setting new color: 219 210 207
Setting new color: 219 211 209
Setting new color: 214 205 203
Setting new color: 191 178 169
Setting new color: 164 146 128
Setting new color: 223 217 209
Setting new color: 222 211 200
Setting new color: 208 189 166
Setting new color: 225 215 205
Setting new color: 200 173 148
Setting new color: 221 209 195
Setting new color: 230 221 213
Setting new color: 238 229 227
Setting new color: 235 226 221
Setting new color: 230 221 215
Setting new color: 215 203 194
Setting new color: 187 172 160
Setting new color: 158 141 122
Setting new color: 195 182 168
Setting new color: 202 190 174
Setting new color: 195 182 168
Setting new color: 195 182 165
Setting new color: 186 170 144
Setting new color: 184 167 144
Setting new color: 193 181 161
Setting new color: 196 184 167
Setting new color: 202 192 183
Setting new color: 189 177 163
Setting new color: 188 177 164
Setting new color: 214 203 195
Setting new color: 225 215 207
Setting new color: 221 211 202
Setting new color: 224 213 203
Setting new color: 209 191 175
Setting new color: 217 202 193
Setting new color: 205 186 169
Setting new color: 229 219 215
Setting new color: 229 220 217
Setting new color: 217 205 194
Setting new color: 212 204 195
Setting new color: 211 203 198
Setting new color: 220 212 211
Setting new color: 220 212 212
Setting new color: 204 192 187
Setting new color: 169 151 136
/tmp/homework_checker/pixelator_4c030fba7f45efa0036dbf74caf355c0/pixelator/pixelate_image_test.cpp:26: Failure
Expected equality of these values:
  drawer.ToString()
    Which is: "\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[107m                      \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m                  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m              \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                \x1B[39m\x1B[47m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m            \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m        \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                    \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                    \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                    \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m          \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m    \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        "
  test_data
    Which is: "\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;254;255;255m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m                      \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;231;230;230m  \x1B[39m\x1B[48;2;163;158;158m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;243;242;242m  \x1B[39m\x1B[48;2;42;28;26m  \x1B[39m\x1B[48;2;120;113;112m  \x1B[39m\x1B[48;2;248;248;248m  \x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;118;104;100m  \x1B[39m\x1B[48;2;73;46;31m  \x1B[39m\x1B[48;2;92;82;82m  \x1B[39m\x1B[48;2;235;234;234m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;222;219;218m  \x1B[39m\x1B[48;2;82;50;36m  \x1B[39m\x1B[48;2;63;39;31m  \x1B[39m\x1B[48;2;58;45;45m  \x1B[39m\x1B[48;2;185;180;180m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;133;115;109m  \x1B[39m\x1B[48;2;78;48;34m  \x1B[39m\x1B[48;2;40;25;23m  \x1B[39m\x1B[48;2;37;24;24m  \x1B[39m\x1B[48;2;121;114;114m  \x1B[39m\x1B[48;2;243;242;242m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;199;193;191m  \x1B[39m\x1B[48;2;88;64;57m  \x1B[39m\x1B[48;2;44;25;23m  \x1B[39m\x1B[48;2;32;20;21m  \x1B[39m\x1B[48;2;33;21;22m  \x1B[39m\x1B[48;2;76;64;63m  \x1B[39m\x1B[48;2;165;157;155m  \x1B[39m\x1B[48;2;233;231;230m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;247;246;244m  \x1B[39m\x1B[48;2;246;245;244m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;238;238;237m  \x1B[39m\x1B[48;2;80;61;57m  \x1B[39m\x1B[48;2;73;53;47m  \x1B[39m\x1B[48;2;39;24;23m  \x1B[39m\x1B[48;2;36;22;23m  \x1B[39m\x1B[48;2;33;21;21m  \x1B[39m\x1B[48;2;54;38;36m  \x1B[39m\x1B[48;2;86;68;63m  \x1B[39m\x1B[48;2;184;170;157m  \x1B[39m\x1B[48;2;219;206;192m  \x1B[39m\x1B[48;2;243;237;231m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;159;148;145m  \x1B[39m\x1B[48;2;130;113;107m  \x1B[39m\x1B[48;2;83;66;61m  \x1B[39m\x1B[48;2;41;26;25m  \x1B[39m\x1B[48;2;49;33;31m  \x1B[39m\x1B[48;2;39;27;29m  \x1B[39m\x1B[48;2;78;54;43m  \x1B[39m\x1B[48;2;186;162;132m  \x1B[39m\x1B[48;2;213;195;173m  \x1B[39m\x1B[48;2;242;233;222m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;252;252;252m  \x1B[39m\x1B[48;2;168;160;157m  \x1B[39m\x1B[48;2;122;106;101m  \x1B[39m\x1B[48;2;97;81;75m  \x1B[39m\x1B[48;2;57;41;37m  \x1B[39m\x1B[48;2;55;32;28m  \x1B[39m\x1B[48;2;47;29;27m  \x1B[39m\x1B[48;2;60;39;33m  \x1B[39m\x1B[48;2;138;110;85m  \x1B[39m\x1B[48;2;184;158;126m  \x1B[39m\x1B[48;2;228;210;187m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;252;252;252m  \x1B[39m\x1B[48;2;145;140;139m  \x1B[39m\x1B[48;2;60;45;44m  \x1B[39m\x1B[48;2;79;60;54m  \x1B[39m\x1B[48;2;58;43;38m  \x1B[39m\x1B[48;2;41;24;22m  \x1B[39m\x1B[48;2;73;54;44m  \x1B[39m\x1B[48;2;91;74;60m  \x1B[39m\x1B[48;2;141;112;83m  \x1B[39m\x1B[48;2;200;174;141m  \x1B[39m\x1B[48;2;219;197;166m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[48;2;142;138;137m  \x1B[39m\x1B[48;2;46;33;30m  \x1B[39m\x1B[48;2;63;51;46m  \x1B[39m\x1B[48;2;86;75;67m  \x1B[39m\x1B[48;2;104;91;79m  \x1B[39m\x1B[48;2;132;111;92m  \x1B[39m\x1B[48;2;171;147;121m  \x1B[39m\x1B[48;2;192;167;134m  \x1B[39m\x1B[48;2;200;174;138m  \x1B[39m\x1B[48;2;207;180;146m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;127;119;118m  \x1B[39m\x1B[48;2;82;67;60m  \x1B[39m\x1B[48;2;144;130;119m  \x1B[39m\x1B[48;2;181;168;152m  \x1B[39m\x1B[48;2;200;183;161m  \x1B[39m\x1B[48;2;195;175;149m  \x1B[39m\x1B[48;2;196;171;141m  \x1B[39m\x1B[48;2;184;155;121m  \x1B[39m\x1B[48;2;176;145;109m  \x1B[39m\x1B[48;2;171;140;104m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[48;2;169;164;162m  \x1B[39m\x1B[48;2;126;111;100m  \x1B[39m\x1B[48;2;187;172;156m  \x1B[39m\x1B[48;2;198;180;160m  \x1B[39m\x1B[48;2;196;175;148m  \x1B[39m\x1B[48;2;192;168;137m  \x1B[39m\x1B[48;2;171;141;105m  \x1B[39m\x1B[48;2;153;118;82m  \x1B[39m\x1B[48;2;144;110;78m  \x1B[39m\x1B[48;2;134;98;67m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[48;2;186;183;181m  \x1B[39m\x1B[48;2;130;117;103m  \x1B[39m\x1B[48;2;185;166;143m  \x1B[39m\x1B[48;2;192;172;145m  \x1B[39m\x1B[48;2;180;156;124m  \x1B[39m\x1B[48;2;172;142;107m  \x1B[39m\x1B[48;2;150;117;79m  \x1B[39m\x1B[48;2;131;94;61m  \x1B[39m\x1B[48;2;128;94;69m  \x1B[39m\x1B[48;2;109;77;56m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;250;249;249m  \x1B[39m\x1B[48;2;144;130;121m  \x1B[39m\x1B[48;2;158;136;111m  \x1B[39m\x1B[48;2;183;158;130m  \x1B[39m\x1B[48;2;183;157;124m  \x1B[39m\x1B[48;2;169;140;104m  \x1B[39m\x1B[48;2;158;124;89m  \x1B[39m\x1B[48;2;127;91;60m  \x1B[39m\x1B[48;2;117;79;52m  \x1B[39m\x1B[48;2;114;78;56m  \x1B[39m\x1B[48;2;108;80;65m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;227;220;214m  \x1B[39m\x1B[48;2;173;150;125m  \x1B[39m\x1B[48;2;186;161;130m  \x1B[39m\x1B[48;2;174;145;111m  \x1B[39m\x1B[48;2;160;128;90m  \x1B[39m\x1B[48;2;148;113;77m  \x1B[39m\x1B[48;2;137;100;69m  \x1B[39m\x1B[48;2;102;66;43m  \x1B[39m\x1B[48;2;92;56;37m  \x1B[39m\x1B[48;2;100;66;45m  \x1B[39m\x1B[48;2;76;55;48m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;251;249;247m  \x1B[39m\x1B[48;2;208;191;171m  \x1B[39m\x1B[48;2;199;178;150m  \x1B[39m\x1B[48;2;186;162;131m  \x1B[39m\x1B[48;2;155;123;87m  \x1B[39m\x1B[48;2;133;98;67m  \x1B[39m\x1B[48;2;128;93;66m  \x1B[39m\x1B[48;2;123;89;64m  \x1B[39m\x1B[48;2;92;62;45m  \x1B[39m\x1B[48;2;81;52;41m  \x1B[39m\x1B[48;2;72;47;37m  \x1B[39m\x1B[48;2;49;30;27m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;244;239;233m  \x1B[39m\x1B[48;2;209;190;167m  \x1B[39m\x1B[48;2;192;169;141m  \x1B[39m\x1B[48;2;177;149;117m  \x1B[39m\x1B[48;2;118;85;59m  \x1B[39m\x1B[48;2;90;64;49m  \x1B[39m\x1B[48;2;101;73;59m  \x1B[39m\x1B[48;2;99;69;54m  \x1B[39m\x1B[48;2;81;55;43m  \x1B[39m\x1B[48;2;63;40;32m  \x1B[39m\x1B[48;2;47;30;25m  \x1B[39m\x1B[48;2;35;22;22m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;234;227;216m  \x1B[39m\x1B[48;2;197;176;150m  \x1B[39m\x1B[48;2;187;161;130m  \x1B[39m\x1B[48;2;154;124;92m  \x1B[39m\x1B[48;2;88;60;47m  \x1B[39m\x1B[48;2;52;35;31m  \x1B[39m\x1B[48;2;80;57;47m  \x1B[39m\x1B[48;2;77;68;65m  \x1B[39m\x1B[48;2;55;43;46m  \x1B[39m\x1B[48;2;77;65;63m  \x1B[39m\x1B[48;2;56;38;34m  \x1B[39m\x1B[48;2;46;28;26m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;254;253;253m  \x1B[39m\x1B[48;2;221;209;191m  \x1B[39m\x1B[48;2;192;170;142m  \x1B[39m\x1B[48;2;170;143;111m  \x1B[39m\x1B[48;2;105;79;63m  \x1B[39m\x1B[48;2;51;34;31m  \x1B[39m\x1B[48;2;63;45;40m  \x1B[39m\x1B[48;2;102;77;64m  \x1B[39m\x1B[48;2;156;153;154m  \x1B[39m\x1B[48;2;110;104;112m  \x1B[39m\x1B[48;2;87;76;79m  \x1B[39m\x1B[48;2;131;126;129m  \x1B[39m\x1B[48;2;68;50;46m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;249;247;244m  \x1B[39m\x1B[48;2;214;197;176m  \x1B[39m\x1B[48;2;188;164;137m  \x1B[39m\x1B[48;2;130;100;72m  \x1B[39m\x1B[48;2;68;47;41m  \x1B[39m\x1B[48;2;46;30;27m  \x1B[39m\x1B[48;2;56;39;35m  \x1B[39m\x1B[48;2;70;49;43m  \x1B[39m\x1B[48;2;149;132;124m  \x1B[39m\x1B[48;2;165;166;174m  \x1B[39m\x1B[48;2;168;168;176m  \x1B[39m\x1B[48;2;176;174;177m  \x1B[39m\x1B[48;2;104;83;79m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;240;233;225m  \x1B[39m\x1B[48;2;212;193;169m  \x1B[39m\x1B[48;2;176;150;119m  \x1B[39m\x1B[48;2;119;88;62m  \x1B[39m\x1B[48;2;70;47;37m  \x1B[39m\x1B[48;2;61;46;43m  \x1B[39m\x1B[48;2;51;35;33m  \x1B[39m\x1B[48;2;66;48;42m  \x1B[39m\x1B[48;2;102;77;66m  \x1B[39m\x1B[48;2;127;97;81m  \x1B[39m\x1B[48;2;136;110;96m  \x1B[39m\x1B[48;2;132;98;79m  \x1B[39m\x1B[48;2;115;82;70m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m          \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;244;240;235m  \x1B[39m\x1B[48;2;229;219;207m  \x1B[39m\x1B[48;2;202;181;153m  \x1B[39m\x1B[48;2;167;141;108m  \x1B[39m\x1B[48;2;119;89;62m  \x1B[39m\x1B[48;2;80;53;38m  \x1B[39m\x1B[48;2;50;31;26m  \x1B[39m\x1B[48;2;68;51;49m  \x1B[39m\x1B[48;2;61;44;40m  \x1B[39m\x1B[48;2;72;53;48m  \x1B[39m\x1B[48;2;90;67;58m  \x1B[39m\x1B[48;2;82;57;48m  \x1B[39m\x1B[48;2;100;70;57m  \x1B[39m\x1B[48;2;98;71;61m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;253;253;253m  \x1B[39m\x1B[48;2;237;233;228m  \x1B[39m\x1B[48;2;231;223;215m  \x1B[39m\x1B[48;2;224;213;200m  \x1B[39m\x1B[48;2;190;167;140m  \x1B[39m\x1B[48;2;169;144;115m  \x1B[39m\x1B[48;2;154;127;99m  \x1B[39m\x1B[48;2;123;95;74m  \x1B[39m\x1B[48;2;86;64;56m  \x1B[39m\x1B[48;2;57;39;36m  \x1B[39m\x1B[48;2;74;54;50m  \x1B[39m\x1B[48;2;76;53;46m  \x1B[39m\x1B[48;2;65;46;41m  \x1B[39m\x1B[48;2;84;58;50m  \x1B[39m\x1B[48;2;114;86;70m  \x1B[39m\x1B[48;2;143;122;113m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;248;247;246m  \x1B[39m\x1B[48;2;231;224;216m  \x1B[39m\x1B[48;2;221;211;199m  \x1B[39m\x1B[48;2;212;201;185m  \x1B[39m\x1B[48;2;190;170;143m  \x1B[39m\x1B[48;2;171;145;114m  \x1B[39m\x1B[48;2;152;122;92m  \x1B[39m\x1B[48;2;129;98;68m  \x1B[39m\x1B[48;2;94;67;47m  \x1B[39m\x1B[48;2;67;48;44m  \x1B[39m\x1B[48;2;67;49;42m  \x1B[39m\x1B[48;2;89;63;48m  \x1B[39m\x1B[48;2;101;74;59m  \x1B[39m\x1B[48;2;140;115;97m  \x1B[39m\x1B[48;2;185;168;159m  \x1B[39m\x1B[48;2;225;219;221m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;237;234;231m  \x1B[39m\x1B[48;2;222;212;198m  \x1B[39m\x1B[48;2;211;198;183m  \x1B[39m\x1B[48;2;202;190;174m  \x1B[39m\x1B[48;2;195;179;158m  \x1B[39m\x1B[48;2;196;174;150m  \x1B[39m\x1B[48;2;164;138;108m  \x1B[39m\x1B[48;2;149;119;94m  \x1B[39m\x1B[48;2;140;112;92m  \x1B[39m\x1B[48;2;112;91;81m  \x1B[39m\x1B[48;2;119;99;90m  \x1B[39m\x1B[48;2;143;123;110m  \x1B[39m\x1B[48;2;170;149;131m  \x1B[39m\x1B[48;2;204;189;181m  \x1B[39m\x1B[48;2;232;225;228m  \x1B[39m\x1B[48;2;236;231;234m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;231;226;217m  \x1B[39m\x1B[48;2;216;204;188m  \x1B[39m\x1B[48;2;197;183;163m  \x1B[39m\x1B[48;2;194;181;166m  \x1B[39m\x1B[48;2;196;183;167m  \x1B[39m\x1B[48;2;196;178;158m  \x1B[39m\x1B[48;2;185;163;137m  \x1B[39m\x1B[48;2;142;113;83m  \x1B[39m\x1B[48;2;129;99;68m  \x1B[39m\x1B[48;2;126;99;73m  \x1B[39m\x1B[48;2;121;96;76m  \x1B[39m\x1B[48;2;151;126;107m  \x1B[39m\x1B[48;2;174;152;134m  \x1B[39m\x1B[48;2;220;210;208m  \x1B[39m\x1B[48;2;231;224;228m  \x1B[39m\x1B[48;2;231;222;225m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;249;248;246m  \x1B[39m\x1B[48;2;221;210;197m  \x1B[39m\x1B[48;2;197;181;161m  \x1B[39m\x1B[48;2;183;166;146m  \x1B[39m\x1B[48;2;187;173;157m  \x1B[39m\x1B[48;2;186;172;155m  \x1B[39m\x1B[48;2;188;171;149m  \x1B[39m\x1B[48;2;184;161;134m  \x1B[39m\x1B[48;2;165;139;109m  \x1B[39m\x1B[48;2;151;126;100m  \x1B[39m\x1B[48;2;137;112;92m  \x1B[39m\x1B[48;2;133;108;88m  \x1B[39m\x1B[48;2;145;122;106m  \x1B[39m\x1B[48;2;169;150;136m  \x1B[39m\x1B[48;2;216;206;206m  \x1B[39m\x1B[48;2;222;214;215m  \x1B[39m\x1B[48;2;218;208;208m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m    \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;234;229;223m  \x1B[39m\x1B[48;2;217;205;188m  \x1B[39m\x1B[48;2;193;176;155m  \x1B[39m\x1B[48;2;162;138;114m  \x1B[39m\x1B[48;2;165;145;123m  \x1B[39m\x1B[48;2;176;160;143m  \x1B[39m\x1B[48;2;181;165;148m  \x1B[39m\x1B[48;2;197;181;164m  \x1B[39m\x1B[48;2;188;170;150m  \x1B[39m\x1B[48;2;176;153;127m  \x1B[39m\x1B[48;2;161;138;111m  \x1B[39m\x1B[48;2;149;128;108m  \x1B[39m\x1B[48;2;155;134;117m  \x1B[39m\x1B[48;2;132;110;93m  \x1B[39m\x1B[48;2;166;149;139m  \x1B[39m\x1B[48;2;195;185;181m  \x1B[39m\x1B[48;2;189;175;169m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;239;237;233m  \x1B[39m\x1B[48;2;231;223;211m  \x1B[39m\x1B[48;2;220;208;192m  \x1B[39m\x1B[48;2;197;181;161m  \x1B[39m\x1B[48;2;182;163;143m  \x1B[39m\x1B[48;2;169;149;127m  \x1B[39m\x1B[48;2;180;163;146m  \x1B[39m\x1B[48;2;179;165;149m  \x1B[39m\x1B[48;2;176;161;144m  \x1B[39m\x1B[48;2;192;177;158m  \x1B[39m\x1B[48;2;190;174;156m  \x1B[39m\x1B[48;2;184;167;147m  \x1B[39m\x1B[48;2;177;158;139m  \x1B[39m\x1B[48;2;147;129;108m  \x1B[39m\x1B[48;2;147;131;112m  \x1B[39m\x1B[48;2;148;135;120m  \x1B[39m\x1B[48;2;173;162;152m  \x1B[39m\x1B[48;2;183;172;165m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;244;242;240m  \x1B[39m\x1B[48;2;233;225;213m  \x1B[39m\x1B[48;2;219;201;179m  \x1B[39m\x1B[48;2;172;146;118m  \x1B[39m\x1B[48;2;139;114;90m  \x1B[39m\x1B[48;2;150;132;114m  \x1B[39m\x1B[48;2;171;156;138m  \x1B[39m\x1B[48;2;166;146;126m  \x1B[39m\x1B[48;2;172;155;135m  \x1B[39m\x1B[48;2;180;164;150m  \x1B[39m\x1B[48;2;188;174;161m  \x1B[39m\x1B[48;2;191;178;164m  \x1B[39m\x1B[48;2;194;182;168m  \x1B[39m\x1B[48;2;190;178;166m  \x1B[39m\x1B[48;2;184;171;160m  \x1B[39m\x1B[48;2;177;167;156m  \x1B[39m\x1B[48;2;172;164;154m  \x1B[39m\x1B[48;2;174;165;156m  \x1B[39m\x1B[48;2;176;168;159m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;238;235;231m  \x1B[39m\x1B[48;2;216;202;184m  \x1B[39m\x1B[48;2;188;164;138m  \x1B[39m\x1B[48;2;142;109;76m  \x1B[39m\x1B[48;2;114;82;54m  \x1B[39m\x1B[48;2;101;78;60m  \x1B[39m\x1B[48;2;108;90;77m  \x1B[39m\x1B[48;2;148;131;118m  \x1B[39m\x1B[48;2;162;144;125m  \x1B[39m\x1B[48;2;183;167;151m  \x1B[39m\x1B[48;2;178;163;147m  \x1B[39m\x1B[48;2;190;178;167m  \x1B[39m\x1B[48;2;189;178;166m  \x1B[39m\x1B[48;2;188;177;165m  \x1B[39m\x1B[48;2;187;176;166m  \x1B[39m\x1B[48;2;193;183;175m  \x1B[39m\x1B[48;2;189;181;173m  \x1B[39m\x1B[48;2;183;174;167m  \x1B[39m\x1B[48;2;176;167;158m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;233;230;225m  \x1B[39m\x1B[48;2;205;188;168m  \x1B[39m\x1B[48;2;181;155;125m  \x1B[39m\x1B[48;2;142;110;73m  \x1B[39m\x1B[48;2;128;94;63m  \x1B[39m\x1B[48;2;109;76;53m  \x1B[39m\x1B[48;2;84;61;48m  \x1B[39m\x1B[48;2;72;58;51m  \x1B[39m\x1B[48;2;109;97;92m  \x1B[39m\x1B[48;2;136;119;104m  \x1B[39m\x1B[48;2;183;169;156m  \x1B[39m\x1B[48;2;184;171;159m  \x1B[39m\x1B[48;2;183;173;159m  \x1B[39m\x1B[48;2;186;175;164m  \x1B[39m\x1B[48;2;185;175;163m  \x1B[39m\x1B[48;2;184;175;164m  \x1B[39m\x1B[48;2;182;173;160m  \x1B[39m\x1B[48;2;183;173;162m  \x1B[39m\x1B[48;2;186;177;166m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;230;225;221m  \x1B[39m\x1B[48;2;198;182;163m  \x1B[39m\x1B[48;2;189;165;140m  \x1B[39m\x1B[48;2;167;139;111m  \x1B[39m\x1B[48;2;141;108;79m  \x1B[39m\x1B[48;2;126;91;62m  \x1B[39m\x1B[48;2;105;71;48m  \x1B[39m\x1B[48;2;79;53;42m  \x1B[39m\x1B[48;2;60;42;35m  \x1B[39m\x1B[48;2;95;80;75m  \x1B[39m\x1B[48;2;127;110;96m  \x1B[39m\x1B[48;2;158;143;128m  \x1B[39m\x1B[48;2;179;168;154m  \x1B[39m\x1B[48;2;186;175;164m  \x1B[39m\x1B[48;2;189;180;168m  \x1B[39m\x1B[48;2;191;182;171m  \x1B[39m\x1B[48;2;191;181;169m  \x1B[39m\x1B[48;2;192;182;172m  \x1B[39m\x1B[48;2;191;181;172m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;220;216;210m  \x1B[39m\x1B[48;2;205;192;179m  \x1B[39m\x1B[48;2;217;206;198m  \x1B[39m\x1B[48;2;222;213;207m  \x1B[39m\x1B[48;2;198;181;165m  \x1B[39m\x1B[48;2;148;120;96m  \x1B[39m\x1B[48;2;122;88;60m  \x1B[39m\x1B[48;2;95;63;46m  \x1B[39m\x1B[48;2;75;46;33m  \x1B[39m\x1B[48;2;75;52;41m  \x1B[39m\x1B[48;2;87;67;53m  \x1B[39m\x1B[48;2;136;117;95m  \x1B[39m\x1B[48;2;154;138;119m  \x1B[39m\x1B[48;2;164;149;130m  \x1B[39m\x1B[48;2;174;161;147m  \x1B[39m\x1B[48;2;174;161;144m  \x1B[39m\x1B[48;2;189;178;166m  \x1B[39m\x1B[48;2;193;182;173m  \x1B[39m\x1B[48;2;193;183;174m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;242;241;240m  \x1B[39m\x1B[48;2;232;229;226m  \x1B[39m\x1B[48;2;240;235;235m  \x1B[39m\x1B[48;2;244;240;241m  \x1B[39m\x1B[48;2;245;241;242m  \x1B[39m\x1B[48;2;244;240;239m  \x1B[39m\x1B[48;2;227;216;211m  \x1B[39m\x1B[48;2;188;172;157m  \x1B[39m\x1B[48;2;114;84;63m  \x1B[39m\x1B[48;2;97;67;52m  \x1B[39m\x1B[48;2;78;45;29m  \x1B[39m\x1B[48;2;109;86;69m  \x1B[39m\x1B[48;2;137;118;94m  \x1B[39m\x1B[48;2;142;123;95m  \x1B[39m\x1B[48;2;158;141;118m  \x1B[39m\x1B[48;2;156;140;113m  \x1B[39m\x1B[48;2;164;150;128m  \x1B[39m\x1B[48;2;167;152;131m  \x1B[39m\x1B[48;2;167;152;129m  \x1B[39m\x1B[48;2;172;158;138m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;247;245;246m  \x1B[39m\x1B[48;2;243;239;238m  \x1B[39m\x1B[48;2;240;232;228m  \x1B[39m\x1B[48;2;244;240;241m  \x1B[39m\x1B[48;2;244;242;243m  \x1B[39m\x1B[48;2;244;239;240m  \x1B[39m\x1B[48;2;242;236;233m  \x1B[39m\x1B[48;2;239;233;229m  \x1B[39m\x1B[48;2;214;203;192m  \x1B[39m\x1B[48;2;150;128;110m  \x1B[39m\x1B[48;2;90;59;41m  \x1B[39m\x1B[48;2;130;106;84m  \x1B[39m\x1B[48;2;140;122;100m  \x1B[39m\x1B[48;2;147;129;103m  \x1B[39m\x1B[48;2;167;149;124m  \x1B[39m\x1B[48;2;169;152;127m  \x1B[39m\x1B[48;2;166;150;121m  \x1B[39m\x1B[48;2;166;149;118m  \x1B[39m\x1B[48;2;173;158;135m  \x1B[39m\x1B[48;2;177;161;139m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;243;239;237m  \x1B[39m\x1B[48;2;222;206;192m  \x1B[39m\x1B[48;2;227;214;201m  \x1B[39m\x1B[48;2;238;231;226m  \x1B[39m\x1B[48;2;221;203;187m  \x1B[39m\x1B[48;2;238;230;226m  \x1B[39m\x1B[48;2;236;228;221m  \x1B[39m\x1B[48;2;239;231;226m  \x1B[39m\x1B[48;2;237;230;224m  \x1B[39m\x1B[48;2;208;195;185m  \x1B[39m\x1B[48;2;133;108;90m  \x1B[39m\x1B[48;2;127;99;73m  \x1B[39m\x1B[48;2;142;123;103m  \x1B[39m\x1B[48;2;166;149;127m  \x1B[39m\x1B[48;2;188;173;154m  \x1B[39m\x1B[48;2;185;169;147m  \x1B[39m\x1B[48;2;183;166;142m  \x1B[39m\x1B[48;2;184;167;143m  \x1B[39m\x1B[48;2;172;153;123m  \x1B[39m\x1B[48;2;193;180;161m  \x1B[39m\x1B[49m\r\n\x1B[39m\x1B[48;2;223;217;209m  \x1B[39m\x1B[48;2;222;211;200m  \x1B[39m\x1B[48;2;208;189;166m  \x1B[39m\x1B[48;2;225;215;205m  \x1B[39m\x1B[48;2;200;173;148m  \x1B[39m\x1B[48;2;221;209;195m  \x1B[39m\x1B[48;2;230;221;213m  \x1B[39m\x1B[48;2;238;229;227m  \x1B[39m\x1B[48;2;235;226;221m  \x1B[39m\x1B[48;2;230;221;215m  \x1B[39m\x1B[48;2;215;203;194m  \x1B[39m\x1B[48;2;187;172;160m  \x1B[39m\x1B[48;2;158;141;122m  \x1B[39m\x1B[48;2;195;182;168m  \x1B[39m\x1B[48;2;202;190;174m  \x1B[39m\x1B[48;2;195;182;168m  \x1B[39m\x1B[48;2;195;182;165m  \x1B[39m\x1B[48;2;186;170;144m  \x1B[39m\x1B[48;2;184;167;144m  \x1B[39m\x1B[48;2;193;181;161m  \x1B[39m\x1B[49m\r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        \r\n                                        "
With diff:
@@ -1,42 +1,42 @@
-\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[107m                      \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m                    \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m                  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m              \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                \x1B[39m\x1B[47m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m            \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m        \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                    \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[107m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m                \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m              \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m            \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m          \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m        \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m      \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m    \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[40m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[100m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
-\x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[107m  \x1B[39m\x1B[107m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[47m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;254;255;255m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m                      \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;231;230;230m  \x1B[39m\x1B[48;2;163;158;158m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;243;242;242m  \x1B[39m\x1B[48;2;42;28;26m  \x1B[39m\x1B[48;2;120;113;112m  \x1B[39m\x1B[48;2;248;248;248m  \x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;118;104;100m  \x1B[39m\x1B[48;2;73;46;31m  \x1B[39m\x1B[48;2;92;82;82m  \x1B[39m\x1B[48;2;235;234;234m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;222;219;218m  \x1B[39m\x1B[48;2;82;50;36m  \x1B[39m\x1B[48;2;63;39;31m  \x1B[39m\x1B[48;2;58;45;45m  \x1B[39m\x1B[48;2;185;180;180m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;133;115;109m  \x1B[39m\x1B[48;2;78;48;34m  \x1B[39m\x1B[48;2;40;25;23m  \x1B[39m\x1B[48;2;37;24;24m  \x1B[39m\x1B[48;2;121;114;114m  \x1B[39m\x1B[48;2;243;242;242m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;199;193;191m  \x1B[39m\x1B[48;2;88;64;57m  \x1B[39m\x1B[48;2;44;25;23m  \x1B[39m\x1B[48;2;32;20;21m  \x1B[39m\x1B[48;2;33;21;22m  \x1B[39m\x1B[48;2;76;64;63m  \x1B[39m\x1B[48;2;165;157;155m  \x1B[39m\x1B[48;2;233;231;230m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;247;246;244m  \x1B[39m\x1B[48;2;246;245;244m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;238;238;237m  \x1B[39m\x1B[48;2;80;61;57m  \x1B[39m\x1B[48;2;73;53;47m  \x1B[39m\x1B[48;2;39;24;23m  \x1B[39m\x1B[48;2;36;22;23m  \x1B[39m\x1B[48;2;33;21;21m  \x1B[39m\x1B[48;2;54;38;36m  \x1B[39m\x1B[48;2;86;68;63m  \x1B[39m\x1B[48;2;184;170;157m  \x1B[39m\x1B[48;2;219;206;192m  \x1B[39m\x1B[48;2;243;237;231m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;159;148;145m  \x1B[39m\x1B[48;2;130;113;107m  \x1B[39m\x1B[48;2;83;66;61m  \x1B[39m\x1B[48;2;41;26;25m  \x1B[39m\x1B[48;2;49;33;31m  \x1B[39m\x1B[48;2;39;27;29m  \x1B[39m\x1B[48;2;78;54;43m  \x1B[39m\x1B[48;2;186;162;132m  \x1B[39m\x1B[48;2;213;195;173m  \x1B[39m\x1B[48;2;242;233;222m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;252;252;252m  \x1B[39m\x1B[48;2;168;160;157m  \x1B[39m\x1B[48;2;122;106;101m  \x1B[39m\x1B[48;2;97;81;75m  \x1B[39m\x1B[48;2;57;41;37m  \x1B[39m\x1B[48;2;55;32;28m  \x1B[39m\x1B[48;2;47;29;27m  \x1B[39m\x1B[48;2;60;39;33m  \x1B[39m\x1B[48;2;138;110;85m  \x1B[39m\x1B[48;2;184;158;126m  \x1B[39m\x1B[48;2;228;210;187m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;252;252;252m  \x1B[39m\x1B[48;2;145;140;139m  \x1B[39m\x1B[48;2;60;45;44m  \x1B[39m\x1B[48;2;79;60;54m  \x1B[39m\x1B[48;2;58;43;38m  \x1B[39m\x1B[48;2;41;24;22m  \x1B[39m\x1B[48;2;73;54;44m  \x1B[39m\x1B[48;2;91;74;60m  \x1B[39m\x1B[48;2;141;112;83m  \x1B[39m\x1B[48;2;200;174;141m  \x1B[39m\x1B[48;2;219;197;166m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[48;2;142;138;137m  \x1B[39m\x1B[48;2;46;33;30m  \x1B[39m\x1B[48;2;63;51;46m  \x1B[39m\x1B[48;2;86;75;67m  \x1B[39m\x1B[48;2;104;91;79m  \x1B[39m\x1B[48;2;132;111;92m  \x1B[39m\x1B[48;2;171;147;121m  \x1B[39m\x1B[48;2;192;167;134m  \x1B[39m\x1B[48;2;200;174;138m  \x1B[39m\x1B[48;2;207;180;146m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;127;119;118m  \x1B[39m\x1B[48;2;82;67;60m  \x1B[39m\x1B[48;2;144;130;119m  \x1B[39m\x1B[48;2;181;168;152m  \x1B[39m\x1B[48;2;200;183;161m  \x1B[39m\x1B[48;2;195;175;149m  \x1B[39m\x1B[48;2;196;171;141m  \x1B[39m\x1B[48;2;184;155;121m  \x1B[39m\x1B[48;2;176;145;109m  \x1B[39m\x1B[48;2;171;140;104m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[48;2;169;164;162m  \x1B[39m\x1B[48;2;126;111;100m  \x1B[39m\x1B[48;2;187;172;156m  \x1B[39m\x1B[48;2;198;180;160m  \x1B[39m\x1B[48;2;196;175;148m  \x1B[39m\x1B[48;2;192;168;137m  \x1B[39m\x1B[48;2;171;141;105m  \x1B[39m\x1B[48;2;153;118;82m  \x1B[39m\x1B[48;2;144;110;78m  \x1B[39m\x1B[48;2;134;98;67m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                    \x1B[39m\x1B[48;2;186;183;181m  \x1B[39m\x1B[48;2;130;117;103m  \x1B[39m\x1B[48;2;185;166;143m  \x1B[39m\x1B[48;2;192;172;145m  \x1B[39m\x1B[48;2;180;156;124m  \x1B[39m\x1B[48;2;172;142;107m  \x1B[39m\x1B[48;2;150;117;79m  \x1B[39m\x1B[48;2;131;94;61m  \x1B[39m\x1B[48;2;128;94;69m  \x1B[39m\x1B[48;2;109;77;56m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;250;249;249m  \x1B[39m\x1B[48;2;144;130;121m  \x1B[39m\x1B[48;2;158;136;111m  \x1B[39m\x1B[48;2;183;158;130m  \x1B[39m\x1B[48;2;183;157;124m  \x1B[39m\x1B[48;2;169;140;104m  \x1B[39m\x1B[48;2;158;124;89m  \x1B[39m\x1B[48;2;127;91;60m  \x1B[39m\x1B[48;2;117;79;52m  \x1B[39m\x1B[48;2;114;78;56m  \x1B[39m\x1B[48;2;108;80;65m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                  \x1B[39m\x1B[48;2;227;220;214m  \x1B[39m\x1B[48;2;173;150;125m  \x1B[39m\x1B[48;2;186;161;130m  \x1B[39m\x1B[48;2;174;145;111m  \x1B[39m\x1B[48;2;160;128;90m  \x1B[39m\x1B[48;2;148;113;77m  \x1B[39m\x1B[48;2;137;100;69m  \x1B[39m\x1B[48;2;102;66;43m  \x1B[39m\x1B[48;2;92;56;37m  \x1B[39m\x1B[48;2;100;66;45m  \x1B[39m\x1B[48;2;76;55;48m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;251;249;247m  \x1B[39m\x1B[48;2;208;191;171m  \x1B[39m\x1B[48;2;199;178;150m  \x1B[39m\x1B[48;2;186;162;131m  \x1B[39m\x1B[48;2;155;123;87m  \x1B[39m\x1B[48;2;133;98;67m  \x1B[39m\x1B[48;2;128;93;66m  \x1B[39m\x1B[48;2;123;89;64m  \x1B[39m\x1B[48;2;92;62;45m  \x1B[39m\x1B[48;2;81;52;41m  \x1B[39m\x1B[48;2;72;47;37m  \x1B[39m\x1B[48;2;49;30;27m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;244;239;233m  \x1B[39m\x1B[48;2;209;190;167m  \x1B[39m\x1B[48;2;192;169;141m  \x1B[39m\x1B[48;2;177;149;117m  \x1B[39m\x1B[48;2;118;85;59m  \x1B[39m\x1B[48;2;90;64;49m  \x1B[39m\x1B[48;2;101;73;59m  \x1B[39m\x1B[48;2;99;69;54m  \x1B[39m\x1B[48;2;81;55;43m  \x1B[39m\x1B[48;2;63;40;32m  \x1B[39m\x1B[48;2;47;30;25m  \x1B[39m\x1B[48;2;35;22;22m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m                \x1B[39m\x1B[48;2;234;227;216m  \x1B[39m\x1B[48;2;197;176;150m  \x1B[39m\x1B[48;2;187;161;130m  \x1B[39m\x1B[48;2;154;124;92m  \x1B[39m\x1B[48;2;88;60;47m  \x1B[39m\x1B[48;2;52;35;31m  \x1B[39m\x1B[48;2;80;57;47m  \x1B[39m\x1B[48;2;77;68;65m  \x1B[39m\x1B[48;2;55;43;46m  \x1B[39m\x1B[48;2;77;65;63m  \x1B[39m\x1B[48;2;56;38;34m  \x1B[39m\x1B[48;2;46;28;26m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;254;253;253m  \x1B[39m\x1B[48;2;221;209;191m  \x1B[39m\x1B[48;2;192;170;142m  \x1B[39m\x1B[48;2;170;143;111m  \x1B[39m\x1B[48;2;105;79;63m  \x1B[39m\x1B[48;2;51;34;31m  \x1B[39m\x1B[48;2;63;45;40m  \x1B[39m\x1B[48;2;102;77;64m  \x1B[39m\x1B[48;2;156;153;154m  \x1B[39m\x1B[48;2;110;104;112m  \x1B[39m\x1B[48;2;87;76;79m  \x1B[39m\x1B[48;2;131;126;129m  \x1B[39m\x1B[48;2;68;50;46m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m              \x1B[39m\x1B[48;2;249;247;244m  \x1B[39m\x1B[48;2;214;197;176m  \x1B[39m\x1B[48;2;188;164;137m  \x1B[39m\x1B[48;2;130;100;72m  \x1B[39m\x1B[48;2;68;47;41m  \x1B[39m\x1B[48;2;46;30;27m  \x1B[39m\x1B[48;2;56;39;35m  \x1B[39m\x1B[48;2;70;49;43m  \x1B[39m\x1B[48;2;149;132;124m  \x1B[39m\x1B[48;2;165;166;174m  \x1B[39m\x1B[48;2;168;168;176m  \x1B[39m\x1B[48;2;176;174;177m  \x1B[39m\x1B[48;2;104;83;79m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m            \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;240;233;225m  \x1B[39m\x1B[48;2;212;193;169m  \x1B[39m\x1B[48;2;176;150;119m  \x1B[39m\x1B[48;2;119;88;62m  \x1B[39m\x1B[48;2;70;47;37m  \x1B[39m\x1B[48;2;61;46;43m  \x1B[39m\x1B[48;2;51;35;33m  \x1B[39m\x1B[48;2;66;48;42m  \x1B[39m\x1B[48;2;102;77;66m  \x1B[39m\x1B[48;2;127;97;81m  \x1B[39m\x1B[48;2;136;110;96m  \x1B[39m\x1B[48;2;132;98;79m  \x1B[39m\x1B[48;2;115;82;70m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m          \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;244;240;235m  \x1B[39m\x1B[48;2;229;219;207m  \x1B[39m\x1B[48;2;202;181;153m  \x1B[39m\x1B[48;2;167;141;108m  \x1B[39m\x1B[48;2;119;89;62m  \x1B[39m\x1B[48;2;80;53;38m  \x1B[39m\x1B[48;2;50;31;26m  \x1B[39m\x1B[48;2;68;51;49m  \x1B[39m\x1B[48;2;61;44;40m  \x1B[39m\x1B[48;2;72;53;48m  \x1B[39m\x1B[48;2;90;67;58m  \x1B[39m\x1B[48;2;82;57;48m  \x1B[39m\x1B[48;2;100;70;57m  \x1B[39m\x1B[48;2;98;71;61m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;253;253;253m  \x1B[39m\x1B[48;2;237;233;228m  \x1B[39m\x1B[48;2;231;223;215m  \x1B[39m\x1B[48;2;224;213;200m  \x1B[39m\x1B[48;2;190;167;140m  \x1B[39m\x1B[48;2;169;144;115m  \x1B[39m\x1B[48;2;154;127;99m  \x1B[39m\x1B[48;2;123;95;74m  \x1B[39m\x1B[48;2;86;64;56m  \x1B[39m\x1B[48;2;57;39;36m  \x1B[39m\x1B[48;2;74;54;50m  \x1B[39m\x1B[48;2;76;53;46m  \x1B[39m\x1B[48;2;65;46;41m  \x1B[39m\x1B[48;2;84;58;50m  \x1B[39m\x1B[48;2;114;86;70m  \x1B[39m\x1B[48;2;143;122;113m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;248;247;246m  \x1B[39m\x1B[48;2;231;224;216m  \x1B[39m\x1B[48;2;221;211;199m  \x1B[39m\x1B[48;2;212;201;185m  \x1B[39m\x1B[48;2;190;170;143m  \x1B[39m\x1B[48;2;171;145;114m  \x1B[39m\x1B[48;2;152;122;92m  \x1B[39m\x1B[48;2;129;98;68m  \x1B[39m\x1B[48;2;94;67;47m  \x1B[39m\x1B[48;2;67;48;44m  \x1B[39m\x1B[48;2;67;49;42m  \x1B[39m\x1B[48;2;89;63;48m  \x1B[39m\x1B[48;2;101;74;59m  \x1B[39m\x1B[48;2;140;115;97m  \x1B[39m\x1B[48;2;185;168;159m  \x1B[39m\x1B[48;2;225;219;221m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m        \x1B[39m\x1B[48;2;237;234;231m  \x1B[39m\x1B[48;2;222;212;198m  \x1B[39m\x1B[48;2;211;198;183m  \x1B[39m\x1B[48;2;202;190;174m  \x1B[39m\x1B[48;2;195;179;158m  \x1B[39m\x1B[48;2;196;174;150m  \x1B[39m\x1B[48;2;164;138;108m  \x1B[39m\x1B[48;2;149;119;94m  \x1B[39m\x1B[48;2;140;112;92m  \x1B[39m\x1B[48;2;112;91;81m  \x1B[39m\x1B[48;2;119;99;90m  \x1B[39m\x1B[48;2;143;123;110m  \x1B[39m\x1B[48;2;170;149;131m  \x1B[39m\x1B[48;2;204;189;181m  \x1B[39m\x1B[48;2;232;225;228m  \x1B[39m\x1B[48;2;236;231;234m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;231;226;217m  \x1B[39m\x1B[48;2;216;204;188m  \x1B[39m\x1B[48;2;197;183;163m  \x1B[39m\x1B[48;2;194;181;166m  \x1B[39m\x1B[48;2;196;183;167m  \x1B[39m\x1B[48;2;196;178;158m  \x1B[39m\x1B[48;2;185;163;137m  \x1B[39m\x1B[48;2;142;113;83m  \x1B[39m\x1B[48;2;129;99;68m  \x1B[39m\x1B[48;2;126;99;73m  \x1B[39m\x1B[48;2;121;96;76m  \x1B[39m\x1B[48;2;151;126;107m  \x1B[39m\x1B[48;2;174;152;134m  \x1B[39m\x1B[48;2;220;210;208m  \x1B[39m\x1B[48;2;231;224;228m  \x1B[39m\x1B[48;2;231;222;225m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m      \x1B[39m\x1B[48;2;249;248;246m  \x1B[39m\x1B[48;2;221;210;197m  \x1B[39m\x1B[48;2;197;181;161m  \x1B[39m\x1B[48;2;183;166;146m  \x1B[39m\x1B[48;2;187;173;157m  \x1B[39m\x1B[48;2;186;172;155m  \x1B[39m\x1B[48;2;188;171;149m  \x1B[39m\x1B[48;2;184;161;134m  \x1B[39m\x1B[48;2;165;139;109m  \x1B[39m\x1B[48;2;151;126;100m  \x1B[39m\x1B[48;2;137;112;92m  \x1B[39m\x1B[48;2;133;108;88m  \x1B[39m\x1B[48;2;145;122;106m  \x1B[39m\x1B[48;2;169;150;136m  \x1B[39m\x1B[48;2;216;206;206m  \x1B[39m\x1B[48;2;222;214;215m  \x1B[39m\x1B[48;2;218;208;208m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m    \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;234;229;223m  \x1B[39m\x1B[48;2;217;205;188m  \x1B[39m\x1B[48;2;193;176;155m  \x1B[39m\x1B[48;2;162;138;114m  \x1B[39m\x1B[48;2;165;145;123m  \x1B[39m\x1B[48;2;176;160;143m  \x1B[39m\x1B[48;2;181;165;148m  \x1B[39m\x1B[48;2;197;181;164m  \x1B[39m\x1B[48;2;188;170;150m  \x1B[39m\x1B[48;2;176;153;127m  \x1B[39m\x1B[48;2;161;138;111m  \x1B[39m\x1B[48;2;149;128;108m  \x1B[39m\x1B[48;2;155;134;117m  \x1B[39m\x1B[48;2;132;110;93m  \x1B[39m\x1B[48;2;166;149;139m  \x1B[39m\x1B[48;2;195;185;181m  \x1B[39m\x1B[48;2;189;175;169m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;254;254;254m  \x1B[39m\x1B[48;2;239;237;233m  \x1B[39m\x1B[48;2;231;223;211m  \x1B[39m\x1B[48;2;220;208;192m  \x1B[39m\x1B[48;2;197;181;161m  \x1B[39m\x1B[48;2;182;163;143m  \x1B[39m\x1B[48;2;169;149;127m  \x1B[39m\x1B[48;2;180;163;146m  \x1B[39m\x1B[48;2;179;165;149m  \x1B[39m\x1B[48;2;176;161;144m  \x1B[39m\x1B[48;2;192;177;158m  \x1B[39m\x1B[48;2;190;174;156m  \x1B[39m\x1B[48;2;184;167;147m  \x1B[39m\x1B[48;2;177;158;139m  \x1B[39m\x1B[48;2;147;129;108m  \x1B[39m\x1B[48;2;147;131;112m  \x1B[39m\x1B[48;2;148;135;120m  \x1B[39m\x1B[48;2;173;162;152m  \x1B[39m\x1B[48;2;183;172;165m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;244;242;240m  \x1B[39m\x1B[48;2;233;225;213m  \x1B[39m\x1B[48;2;219;201;179m  \x1B[39m\x1B[48;2;172;146;118m  \x1B[39m\x1B[48;2;139;114;90m  \x1B[39m\x1B[48;2;150;132;114m  \x1B[39m\x1B[48;2;171;156;138m  \x1B[39m\x1B[48;2;166;146;126m  \x1B[39m\x1B[48;2;172;155;135m  \x1B[39m\x1B[48;2;180;164;150m  \x1B[39m\x1B[48;2;188;174;161m  \x1B[39m\x1B[48;2;191;178;164m  \x1B[39m\x1B[48;2;194;182;168m  \x1B[39m\x1B[48;2;190;178;166m  \x1B[39m\x1B[48;2;184;171;160m  \x1B[39m\x1B[48;2;177;167;156m  \x1B[39m\x1B[48;2;172;164;154m  \x1B[39m\x1B[48;2;174;165;156m  \x1B[39m\x1B[48;2;176;168;159m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;238;235;231m  \x1B[39m\x1B[48;2;216;202;184m  \x1B[39m\x1B[48;2;188;164;138m  \x1B[39m\x1B[48;2;142;109;76m  \x1B[39m\x1B[48;2;114;82;54m  \x1B[39m\x1B[48;2;101;78;60m  \x1B[39m\x1B[48;2;108;90;77m  \x1B[39m\x1B[48;2;148;131;118m  \x1B[39m\x1B[48;2;162;144;125m  \x1B[39m\x1B[48;2;183;167;151m  \x1B[39m\x1B[48;2;178;163;147m  \x1B[39m\x1B[48;2;190;178;167m  \x1B[39m\x1B[48;2;189;178;166m  \x1B[39m\x1B[48;2;188;177;165m  \x1B[39m\x1B[48;2;187;176;166m  \x1B[39m\x1B[48;2;193;183;175m  \x1B[39m\x1B[48;2;189;181;173m  \x1B[39m\x1B[48;2;183;174;167m  \x1B[39m\x1B[48;2;176;167;158m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;233;230;225m  \x1B[39m\x1B[48;2;205;188;168m  \x1B[39m\x1B[48;2;181;155;125m  \x1B[39m\x1B[48;2;142;110;73m  \x1B[39m\x1B[48;2;128;94;63m  \x1B[39m\x1B[48;2;109;76;53m  \x1B[39m\x1B[48;2;84;61;48m  \x1B[39m\x1B[48;2;72;58;51m  \x1B[39m\x1B[48;2;109;97;92m  \x1B[39m\x1B[48;2;136;119;104m  \x1B[39m\x1B[48;2;183;169;156m  \x1B[39m\x1B[48;2;184;171;159m  \x1B[39m\x1B[48;2;183;173;159m  \x1B[39m\x1B[48;2;186;175;164m  \x1B[39m\x1B[48;2;185;175;163m  \x1B[39m\x1B[48;2;184;175;164m  \x1B[39m\x1B[48;2;182;173;160m  \x1B[39m\x1B[48;2;183;173;162m  \x1B[39m\x1B[48;2;186;177;166m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;230;225;221m  \x1B[39m\x1B[48;2;198;182;163m  \x1B[39m\x1B[48;2;189;165;140m  \x1B[39m\x1B[48;2;167;139;111m  \x1B[39m\x1B[48;2;141;108;79m  \x1B[39m\x1B[48;2;126;91;62m  \x1B[39m\x1B[48;2;105;71;48m  \x1B[39m\x1B[48;2;79;53;42m  \x1B[39m\x1B[48;2;60;42;35m  \x1B[39m\x1B[48;2;95;80;75m  \x1B[39m\x1B[48;2;127;110;96m  \x1B[39m\x1B[48;2;158;143;128m  \x1B[39m\x1B[48;2;179;168;154m  \x1B[39m\x1B[48;2;186;175;164m  \x1B[39m\x1B[48;2;189;180;168m  \x1B[39m\x1B[48;2;191;182;171m  \x1B[39m\x1B[48;2;191;181;169m  \x1B[39m\x1B[48;2;192;182;172m  \x1B[39m\x1B[48;2;191;181;172m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;255;255;255m  \x1B[39m\x1B[48;2;220;216;210m  \x1B[39m\x1B[48;2;205;192;179m  \x1B[39m\x1B[48;2;217;206;198m  \x1B[39m\x1B[48;2;222;213;207m  \x1B[39m\x1B[48;2;198;181;165m  \x1B[39m\x1B[48;2;148;120;96m  \x1B[39m\x1B[48;2;122;88;60m  \x1B[39m\x1B[48;2;95;63;46m  \x1B[39m\x1B[48;2;75;46;33m  \x1B[39m\x1B[48;2;75;52;41m  \x1B[39m\x1B[48;2;87;67;53m  \x1B[39m\x1B[48;2;136;117;95m  \x1B[39m\x1B[48;2;154;138;119m  \x1B[39m\x1B[48;2;164;149;130m  \x1B[39m\x1B[48;2;174;161;147m  \x1B[39m\x1B[48;2;174;161;144m  \x1B[39m\x1B[48;2;189;178;166m  \x1B[39m\x1B[48;2;193;182;173m  \x1B[39m\x1B[48;2;193;183;174m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;242;241;240m  \x1B[39m\x1B[48;2;232;229;226m  \x1B[39m\x1B[48;2;240;235;235m  \x1B[39m\x1B[48;2;244;240;241m  \x1B[39m\x1B[48;2;245;241;242m  \x1B[39m\x1B[48;2;244;240;239m  \x1B[39m\x1B[48;2;227;216;211m  \x1B[39m\x1B[48;2;188;172;157m  \x1B[39m\x1B[48;2;114;84;63m  \x1B[39m\x1B[48;2;97;67;52m  \x1B[39m\x1B[48;2;78;45;29m  \x1B[39m\x1B[48;2;109;86;69m  \x1B[39m\x1B[48;2;137;118;94m  \x1B[39m\x1B[48;2;142;123;95m  \x1B[39m\x1B[48;2;158;141;118m  \x1B[39m\x1B[48;2;156;140;113m  \x1B[39m\x1B[48;2;164;150;128m  \x1B[39m\x1B[48;2;167;152;131m  \x1B[39m\x1B[48;2;167;152;129m  \x1B[39m\x1B[48;2;172;158;138m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;247;245;246m  \x1B[39m\x1B[48;2;243;239;238m  \x1B[39m\x1B[48;2;240;232;228m  \x1B[39m\x1B[48;2;244;240;241m  \x1B[39m\x1B[48;2;244;242;243m  \x1B[39m\x1B[48;2;244;239;240m  \x1B[39m\x1B[48;2;242;236;233m  \x1B[39m\x1B[48;2;239;233;229m  \x1B[39m\x1B[48;2;214;203;192m  \x1B[39m\x1B[48;2;150;128;110m  \x1B[39m\x1B[48;2;90;59;41m  \x1B[39m\x1B[48;2;130;106;84m  \x1B[39m\x1B[48;2;140;122;100m  \x1B[39m\x1B[48;2;147;129;103m  \x1B[39m\x1B[48;2;167;149;124m  \x1B[39m\x1B[48;2;169;152;127m  \x1B[39m\x1B[48;2;166;150;121m  \x1B[39m\x1B[48;2;166;149;118m  \x1B[39m\x1B[48;2;173;158;135m  \x1B[39m\x1B[48;2;177;161;139m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;243;239;237m  \x1B[39m\x1B[48;2;222;206;192m  \x1B[39m\x1B[48;2;227;214;201m  \x1B[39m\x1B[48;2;238;231;226m  \x1B[39m\x1B[48;2;221;203;187m  \x1B[39m\x1B[48;2;238;230;226m  \x1B[39m\x1B[48;2;236;228;221m  \x1B[39m\x1B[48;2;239;231;226m  \x1B[39m\x1B[48;2;237;230;224m  \x1B[39m\x1B[48;2;208;195;185m  \x1B[39m\x1B[48;2;133;108;90m  \x1B[39m\x1B[48;2;127;99;73m  \x1B[39m\x1B[48;2;142;123;103m  \x1B[39m\x1B[48;2;166;149;127m  \x1B[39m\x1B[48;2;188;173;154m  \x1B[39m\x1B[48;2;185;169;147m  \x1B[39m\x1B[48;2;183;166;142m  \x1B[39m\x1B[48;2;184;167;143m  \x1B[39m\x1B[48;2;172;153;123m  \x1B[39m\x1B[48;2;193;180;161m  \x1B[39m\x1B[49m\r
+\x1B[39m\x1B[48;2;223;217;209m  \x1B[39m\x1B[48;2;222;211;200m  \x1B[39m\x1B[48;2;208;189;166m  \x1B[39m\x1B[48;2;225;215;205m  \x1B[39m\x1B[48;2;200;173;148m  \x1B[39m\x1B[48;2;221;209;195m  \x1B[39m\x1B[48;2;230;221;213m  \x1B[39m\x1B[48;2;238;229;227m  \x1B[39m\x1B[48;2;235;226;221m  \x1B[39m\x1B[48;2;230;221;215m  \x1B[39m\x1B[48;2;215;203;194m  \x1B[39m\x1B[48;2;187;172;160m  \x1B[39m\x1B[48;2;158;141;122m  \x1B[39m\x1B[48;2;195;182;168m  \x1B[39m\x1B[48;2;202;190;174m  \x1B[39m\x1B[48;2;195;182;168m  \x1B[39m\x1B[48;2;195;182;165m  \x1B[39m\x1B[48;2;186;170;144m  \x1B[39m\x1B[48;2;184;167;144m  \x1B[39m\x1B[48;2;193;181;161m  \x1B[39m\x1B[49m\r
                                         \r
                                         \r

Computed results: 
[39m[107m                [39m[107m  [39m[107m                      [39m[49m
[39m[107m              [39m[107m  [39m[100m  [39m[107m  [39m[107m                    [39m[49m
[39m[107m              [39m[107m  [39m[40m  [39m[100m  [39m[107m  [39m[107m                  [39m[49m
[39m[107m              [39m[107m  [39m[100m  [39m[40m  [39m[100m  [39m[107m  [39m[107m  [39m[107m              [39m[49m
[39m[107m                [39m[47m  [39m[40m  [39m[40m  [39m[40m  [39m[47m  [39m[107m  [39m[107m            [39m[49m
[39m[107m                [39m[107m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[107m  [39m[107m  [39m[107m        [39m[49m
[39m[107m                  [39m[47m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[49m
[39m[107m                  [39m[107m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[47m  [39m[47m  [39m[107m  [39m[49m
[39m[107m                  [39m[107m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[47m  [39m[47m  [39m[107m  [39m[49m
[39m[107m                  [39m[107m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[47m  [39m[47m  [39m[49m
[39m[107m                  [39m[107m  [39m[100m  [39m[40m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[49m
[39m[107m                    [39m[100m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m                  [39m[107m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m                    [39m[47m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[49m
[39m[107m                    [39m[47m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[49m
[39m[107m                  [39m[107m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[49m
[39m[107m                  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[100m  [39m[40m  [39m[49m
[39m[107m                [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[49m
[39m[107m                [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[49m
[39m[107m                [39m[107m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[100m  [39m[40m  [39m[100m  [39m[40m  [39m[40m  [39m[49m
[39m[107m              [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[49m
[39m[107m              [39m[107m  [39m[47m  [39m[47m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[49m
[39m[107m            [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[49m
[39m[107m          [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[40m  [39m[100m  [39m[100m  [39m[49m
[39m[107m        [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[100m  [39m[49m
[39m[107m        [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[49m
[39m[107m        [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[107m  [39m[107m  [39m[49m
[39m[107m      [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[107m  [39m[107m  [39m[49m
[39m[107m      [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m    [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[49m
[39m[107m  [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[40m  [39m[40m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[100m  [39m[100m  [39m[40m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[107m  [39m[47m  [39m[47m  [39m[107m  [39m[47m  [39m[107m  [39m[107m  [39m[107m  [39m[107m  [39m[47m  [39m[100m  [39m[100m  [39m[100m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
[39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[107m  [39m[107m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[47m  [39m[49m
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
Test data: 
[39m[48;2;255;255;255m              [39m[48;2;254;255;255m  [39m[48;2;254;254;254m  [39m[48;2;255;255;255m                      [39m[49m
[39m[48;2;255;255;255m              [39m[48;2;231;230;230m  [39m[48;2;163;158;158m  [39m[48;2;254;254;254m  [39m[48;2;255;255;255m                    [39m[49m
[39m[48;2;255;255;255m              [39m[48;2;243;242;242m  [39m[48;2;42;28;26m  [39m[48;2;120;113;112m  [39m[48;2;248;248;248m  [39m[48;2;255;255;255m                  [39m[49m
[39m[48;2;255;255;255m              [39m[48;2;254;254;254m  [39m[48;2;118;104;100m  [39m[48;2;73;46;31m  [39m[48;2;92;82;82m  [39m[48;2;235;234;234m  [39m[48;2;254;254;254m  [39m[48;2;255;255;255m              [39m[49m
[39m[48;2;255;255;255m                [39m[48;2;222;219;218m  [39m[48;2;82;50;36m  [39m[48;2;63;39;31m  [39m[48;2;58;45;45m  [39m[48;2;185;180;180m  [39m[48;2;254;254;254m  [39m[48;2;255;255;255m            [39m[49m
[39m[48;2;255;255;255m                [39m[48;2;254;254;254m  [39m[48;2;133;115;109m  [39m[48;2;78;48;34m  [39m[48;2;40;25;23m  [39m[48;2;37;24;24m  [39m[48;2;121;114;114m  [39m[48;2;243;242;242m  [39m[48;2;254;254;254m  [39m[48;2;255;255;255m        [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;199;193;191m  [39m[48;2;88;64;57m  [39m[48;2;44;25;23m  [39m[48;2;32;20;21m  [39m[48;2;33;21;22m  [39m[48;2;76;64;63m  [39m[48;2;165;157;155m  [39m[48;2;233;231;230m  [39m[48;2;254;254;254m  [39m[48;2;247;246;244m  [39m[48;2;246;245;244m  [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;238;238;237m  [39m[48;2;80;61;57m  [39m[48;2;73;53;47m  [39m[48;2;39;24;23m  [39m[48;2;36;22;23m  [39m[48;2;33;21;21m  [39m[48;2;54;38;36m  [39m[48;2;86;68;63m  [39m[48;2;184;170;157m  [39m[48;2;219;206;192m  [39m[48;2;243;237;231m  [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;254;254;254m  [39m[48;2;159;148;145m  [39m[48;2;130;113;107m  [39m[48;2;83;66;61m  [39m[48;2;41;26;25m  [39m[48;2;49;33;31m  [39m[48;2;39;27;29m  [39m[48;2;78;54;43m  [39m[48;2;186;162;132m  [39m[48;2;213;195;173m  [39m[48;2;242;233;222m  [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;252;252;252m  [39m[48;2;168;160;157m  [39m[48;2;122;106;101m  [39m[48;2;97;81;75m  [39m[48;2;57;41;37m  [39m[48;2;55;32;28m  [39m[48;2;47;29;27m  [39m[48;2;60;39;33m  [39m[48;2;138;110;85m  [39m[48;2;184;158;126m  [39m[48;2;228;210;187m  [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;252;252;252m  [39m[48;2;145;140;139m  [39m[48;2;60;45;44m  [39m[48;2;79;60;54m  [39m[48;2;58;43;38m  [39m[48;2;41;24;22m  [39m[48;2;73;54;44m  [39m[48;2;91;74;60m  [39m[48;2;141;112;83m  [39m[48;2;200;174;141m  [39m[48;2;219;197;166m  [39m[49m
[39m[48;2;255;255;255m                    [39m[48;2;142;138;137m  [39m[48;2;46;33;30m  [39m[48;2;63;51;46m  [39m[48;2;86;75;67m  [39m[48;2;104;91;79m  [39m[48;2;132;111;92m  [39m[48;2;171;147;121m  [39m[48;2;192;167;134m  [39m[48;2;200;174;138m  [39m[48;2;207;180;146m  [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;254;254;254m  [39m[48;2;127;119;118m  [39m[48;2;82;67;60m  [39m[48;2;144;130;119m  [39m[48;2;181;168;152m  [39m[48;2;200;183;161m  [39m[48;2;195;175;149m  [39m[48;2;196;171;141m  [39m[48;2;184;155;121m  [39m[48;2;176;145;109m  [39m[48;2;171;140;104m  [39m[49m
[39m[48;2;255;255;255m                    [39m[48;2;169;164;162m  [39m[48;2;126;111;100m  [39m[48;2;187;172;156m  [39m[48;2;198;180;160m  [39m[48;2;196;175;148m  [39m[48;2;192;168;137m  [39m[48;2;171;141;105m  [39m[48;2;153;118;82m  [39m[48;2;144;110;78m  [39m[48;2;134;98;67m  [39m[49m
[39m[48;2;255;255;255m                    [39m[48;2;186;183;181m  [39m[48;2;130;117;103m  [39m[48;2;185;166;143m  [39m[48;2;192;172;145m  [39m[48;2;180;156;124m  [39m[48;2;172;142;107m  [39m[48;2;150;117;79m  [39m[48;2;131;94;61m  [39m[48;2;128;94;69m  [39m[48;2;109;77;56m  [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;250;249;249m  [39m[48;2;144;130;121m  [39m[48;2;158;136;111m  [39m[48;2;183;158;130m  [39m[48;2;183;157;124m  [39m[48;2;169;140;104m  [39m[48;2;158;124;89m  [39m[48;2;127;91;60m  [39m[48;2;117;79;52m  [39m[48;2;114;78;56m  [39m[48;2;108;80;65m  [39m[49m
[39m[48;2;255;255;255m                  [39m[48;2;227;220;214m  [39m[48;2;173;150;125m  [39m[48;2;186;161;130m  [39m[48;2;174;145;111m  [39m[48;2;160;128;90m  [39m[48;2;148;113;77m  [39m[48;2;137;100;69m  [39m[48;2;102;66;43m  [39m[48;2;92;56;37m  [39m[48;2;100;66;45m  [39m[48;2;76;55;48m  [39m[49m
[39m[48;2;255;255;255m                [39m[48;2;251;249;247m  [39m[48;2;208;191;171m  [39m[48;2;199;178;150m  [39m[48;2;186;162;131m  [39m[48;2;155;123;87m  [39m[48;2;133;98;67m  [39m[48;2;128;93;66m  [39m[48;2;123;89;64m  [39m[48;2;92;62;45m  [39m[48;2;81;52;41m  [39m[48;2;72;47;37m  [39m[48;2;49;30;27m  [39m[49m
[39m[48;2;255;255;255m                [39m[48;2;244;239;233m  [39m[48;2;209;190;167m  [39m[48;2;192;169;141m  [39m[48;2;177;149;117m  [39m[48;2;118;85;59m  [39m[48;2;90;64;49m  [39m[48;2;101;73;59m  [39m[48;2;99;69;54m  [39m[48;2;81;55;43m  [39m[48;2;63;40;32m  [39m[48;2;47;30;25m  [39m[48;2;35;22;22m  [39m[49m
[39m[48;2;255;255;255m                [39m[48;2;234;227;216m  [39m[48;2;197;176;150m  [39m[48;2;187;161;130m  [39m[48;2;154;124;92m  [39m[48;2;88;60;47m  [39m[48;2;52;35;31m  [39m[48;2;80;57;47m  [39m[48;2;77;68;65m  [39m[48;2;55;43;46m  [39m[48;2;77;65;63m  [39m[48;2;56;38;34m  [39m[48;2;46;28;26m  [39m[49m
[39m[48;2;255;255;255m              [39m[48;2;254;253;253m  [39m[48;2;221;209;191m  [39m[48;2;192;170;142m  [39m[48;2;170;143;111m  [39m[48;2;105;79;63m  [39m[48;2;51;34;31m  [39m[48;2;63;45;40m  [39m[48;2;102;77;64m  [39m[48;2;156;153;154m  [39m[48;2;110;104;112m  [39m[48;2;87;76;79m  [39m[48;2;131;126;129m  [39m[48;2;68;50;46m  [39m[49m
[39m[48;2;255;255;255m              [39m[48;2;249;247;244m  [39m[48;2;214;197;176m  [39m[48;2;188;164;137m  [39m[48;2;130;100;72m  [39m[48;2;68;47;41m  [39m[48;2;46;30;27m  [39m[48;2;56;39;35m  [39m[48;2;70;49;43m  [39m[48;2;149;132;124m  [39m[48;2;165;166;174m  [39m[48;2;168;168;176m  [39m[48;2;176;174;177m  [39m[48;2;104;83;79m  [39m[49m
[39m[48;2;255;255;255m            [39m[48;2;254;254;254m  [39m[48;2;240;233;225m  [39m[48;2;212;193;169m  [39m[48;2;176;150;119m  [39m[48;2;119;88;62m  [39m[48;2;70;47;37m  [39m[48;2;61;46;43m  [39m[48;2;51;35;33m  [39m[48;2;66;48;42m  [39m[48;2;102;77;66m  [39m[48;2;127;97;81m  [39m[48;2;136;110;96m  [39m[48;2;132;98;79m  [39m[48;2;115;82;70m  [39m[49m
[39m[48;2;255;255;255m          [39m[48;2;254;254;254m  [39m[48;2;244;240;235m  [39m[48;2;229;219;207m  [39m[48;2;202;181;153m  [39m[48;2;167;141;108m  [39m[48;2;119;89;62m  [39m[48;2;80;53;38m  [39m[48;2;50;31;26m  [39m[48;2;68;51;49m  [39m[48;2;61;44;40m  [39m[48;2;72;53;48m  [39m[48;2;90;67;58m  [39m[48;2;82;57;48m  [39m[48;2;100;70;57m  [39m[48;2;98;71;61m  [39m[49m
[39m[48;2;255;255;255m        [39m[48;2;253;253;253m  [39m[48;2;237;233;228m  [39m[48;2;231;223;215m  [39m[48;2;224;213;200m  [39m[48;2;190;167;140m  [39m[48;2;169;144;115m  [39m[48;2;154;127;99m  [39m[48;2;123;95;74m  [39m[48;2;86;64;56m  [39m[48;2;57;39;36m  [39m[48;2;74;54;50m  [39m[48;2;76;53;46m  [39m[48;2;65;46;41m  [39m[48;2;84;58;50m  [39m[48;2;114;86;70m  [39m[48;2;143;122;113m  [39m[49m
[39m[48;2;255;255;255m        [39m[48;2;248;247;246m  [39m[48;2;231;224;216m  [39m[48;2;221;211;199m  [39m[48;2;212;201;185m  [39m[48;2;190;170;143m  [39m[48;2;171;145;114m  [39m[48;2;152;122;92m  [39m[48;2;129;98;68m  [39m[48;2;94;67;47m  [39m[48;2;67;48;44m  [39m[48;2;67;49;42m  [39m[48;2;89;63;48m  [39m[48;2;101;74;59m  [39m[48;2;140;115;97m  [39m[48;2;185;168;159m  [39m[48;2;225;219;221m  [39m[49m
[39m[48;2;255;255;255m        [39m[48;2;237;234;231m  [39m[48;2;222;212;198m  [39m[48;2;211;198;183m  [39m[48;2;202;190;174m  [39m[48;2;195;179;158m  [39m[48;2;196;174;150m  [39m[48;2;164;138;108m  [39m[48;2;149;119;94m  [39m[48;2;140;112;92m  [39m[48;2;112;91;81m  [39m[48;2;119;99;90m  [39m[48;2;143;123;110m  [39m[48;2;170;149;131m  [39m[48;2;204;189;181m  [39m[48;2;232;225;228m  [39m[48;2;236;231;234m  [39m[49m
[39m[48;2;255;255;255m      [39m[48;2;254;254;254m  [39m[48;2;231;226;217m  [39m[48;2;216;204;188m  [39m[48;2;197;183;163m  [39m[48;2;194;181;166m  [39m[48;2;196;183;167m  [39m[48;2;196;178;158m  [39m[48;2;185;163;137m  [39m[48;2;142;113;83m  [39m[48;2;129;99;68m  [39m[48;2;126;99;73m  [39m[48;2;121;96;76m  [39m[48;2;151;126;107m  [39m[48;2;174;152;134m  [39m[48;2;220;210;208m  [39m[48;2;231;224;228m  [39m[48;2;231;222;225m  [39m[49m
[39m[48;2;255;255;255m      [39m[48;2;249;248;246m  [39m[48;2;221;210;197m  [39m[48;2;197;181;161m  [39m[48;2;183;166;146m  [39m[48;2;187;173;157m  [39m[48;2;186;172;155m  [39m[48;2;188;171;149m  [39m[48;2;184;161;134m  [39m[48;2;165;139;109m  [39m[48;2;151;126;100m  [39m[48;2;137;112;92m  [39m[48;2;133;108;88m  [39m[48;2;145;122;106m  [39m[48;2;169;150;136m  [39m[48;2;216;206;206m  [39m[48;2;222;214;215m  [39m[48;2;218;208;208m  [39m[49m
[39m[48;2;255;255;255m    [39m[48;2;254;254;254m  [39m[48;2;234;229;223m  [39m[48;2;217;205;188m  [39m[48;2;193;176;155m  [39m[48;2;162;138;114m  [39m[48;2;165;145;123m  [39m[48;2;176;160;143m  [39m[48;2;181;165;148m  [39m[48;2;197;181;164m  [39m[48;2;188;170;150m  [39m[48;2;176;153;127m  [39m[48;2;161;138;111m  [39m[48;2;149;128;108m  [39m[48;2;155;134;117m  [39m[48;2;132;110;93m  [39m[48;2;166;149;139m  [39m[48;2;195;185;181m  [39m[48;2;189;175;169m  [39m[49m
[39m[48;2;255;255;255m  [39m[48;2;254;254;254m  [39m[48;2;239;237;233m  [39m[48;2;231;223;211m  [39m[48;2;220;208;192m  [39m[48;2;197;181;161m  [39m[48;2;182;163;143m  [39m[48;2;169;149;127m  [39m[48;2;180;163;146m  [39m[48;2;179;165;149m  [39m[48;2;176;161;144m  [39m[48;2;192;177;158m  [39m[48;2;190;174;156m  [39m[48;2;184;167;147m  [39m[48;2;177;158;139m  [39m[48;2;147;129;108m  [39m[48;2;147;131;112m  [39m[48;2;148;135;120m  [39m[48;2;173;162;152m  [39m[48;2;183;172;165m  [39m[49m
[39m[48;2;255;255;255m  [39m[48;2;244;242;240m  [39m[48;2;233;225;213m  [39m[48;2;219;201;179m  [39m[48;2;172;146;118m  [39m[48;2;139;114;90m  [39m[48;2;150;132;114m  [39m[48;2;171;156;138m  [39m[48;2;166;146;126m  [39m[48;2;172;155;135m  [39m[48;2;180;164;150m  [39m[48;2;188;174;161m  [39m[48;2;191;178;164m  [39m[48;2;194;182;168m  [39m[48;2;190;178;166m  [39m[48;2;184;171;160m  [39m[48;2;177;167;156m  [39m[48;2;172;164;154m  [39m[48;2;174;165;156m  [39m[48;2;176;168;159m  [39m[49m
[39m[48;2;255;255;255m  [39m[48;2;238;235;231m  [39m[48;2;216;202;184m  [39m[48;2;188;164;138m  [39m[48;2;142;109;76m  [39m[48;2;114;82;54m  [39m[48;2;101;78;60m  [39m[48;2;108;90;77m  [39m[48;2;148;131;118m  [39m[48;2;162;144;125m  [39m[48;2;183;167;151m  [39m[48;2;178;163;147m  [39m[48;2;190;178;167m  [39m[48;2;189;178;166m  [39m[48;2;188;177;165m  [39m[48;2;187;176;166m  [39m[48;2;193;183;175m  [39m[48;2;189;181;173m  [39m[48;2;183;174;167m  [39m[48;2;176;167;158m  [39m[49m
[39m[48;2;255;255;255m  [39m[48;2;233;230;225m  [39m[48;2;205;188;168m  [39m[48;2;181;155;125m  [39m[48;2;142;110;73m  [39m[48;2;128;94;63m  [39m[48;2;109;76;53m  [39m[48;2;84;61;48m  [39m[48;2;72;58;51m  [39m[48;2;109;97;92m  [39m[48;2;136;119;104m  [39m[48;2;183;169;156m  [39m[48;2;184;171;159m  [39m[48;2;183;173;159m  [39m[48;2;186;175;164m  [39m[48;2;185;175;163m  [39m[48;2;184;175;164m  [39m[48;2;182;173;160m  [39m[48;2;183;173;162m  [39m[48;2;186;177;166m  [39m[49m
[39m[48;2;255;255;255m  [39m[48;2;230;225;221m  [39m[48;2;198;182;163m  [39m[48;2;189;165;140m  [39m[48;2;167;139;111m  [39m[48;2;141;108;79m  [39m[48;2;126;91;62m  [39m[48;2;105;71;48m  [39m[48;2;79;53;42m  [39m[48;2;60;42;35m  [39m[48;2;95;80;75m  [39m[48;2;127;110;96m  [39m[48;2;158;143;128m  [39m[48;2;179;168;154m  [39m[48;2;186;175;164m  [39m[48;2;189;180;168m  [39m[48;2;191;182;171m  [39m[48;2;191;181;169m  [39m[48;2;192;182;172m  [39m[48;2;191;181;172m  [39m[49m
[39m[48;2;255;255;255m  [39m[48;2;220;216;210m  [39m[48;2;205;192;179m  [39m[48;2;217;206;198m  [39m[48;2;222;213;207m  [39m[48;2;198;181;165m  [39m[48;2;148;120;96m  [39m[48;2;122;88;60m  [39m[48;2;95;63;46m  [39m[48;2;75;46;33m  [39m[48;2;75;52;41m  [39m[48;2;87;67;53m  [39m[48;2;136;117;95m  [39m[48;2;154;138;119m  [39m[48;2;164;149;130m  [39m[48;2;174;161;147m  [39m[48;2;174;161;144m  [39m[48;2;189;178;166m  [39m[48;2;193;182;173m  [39m[48;2;193;183;174m  [39m[49m
[39m[48;2;242;241;240m  [39m[48;2;232;229;226m  [39m[48;2;240;235;235m  [39m[48;2;244;240;241m  [39m[48;2;245;241;242m  [39m[48;2;244;240;239m  [39m[48;2;227;216;211m  [39m[48;2;188;172;157m  [39m[48;2;114;84;63m  [39m[48;2;97;67;52m  [39m[48;2;78;45;29m  [39m[48;2;109;86;69m  [39m[48;2;137;118;94m  [39m[48;2;142;123;95m  [39m[48;2;158;141;118m  [39m[48;2;156;140;113m  [39m[48;2;164;150;128m  [39m[48;2;167;152;131m  [39m[48;2;167;152;129m  [39m[48;2;172;158;138m  [39m[49m
[39m[48;2;247;245;246m  [39m[48;2;243;239;238m  [39m[48;2;240;232;228m  [39m[48;2;244;240;241m  [39m[48;2;244;242;243m  [39m[48;2;244;239;240m  [39m[48;2;242;236;233m  [39m[48;2;239;233;229m  [39m[48;2;214;203;192m  [39m[48;2;150;128;110m  [39m[48;2;90;59;41m  [39m[48;2;130;106;84m  [39m[48;2;140;122;100m  [39m[48;2;147;129;103m  [39m[48;2;167;149;124m  [39m[48;2;169;152;127m  [39m[48;2;166;150;121m  [39m[48;2;166;149;118m  [39m[48;2;173;158;135m  [39m[48;2;177;161;139m  [39m[49m
[39m[48;2;243;239;237m  [39m[48;2;222;206;192m  [39m[48;2;227;214;201m  [39m[48;2;238;231;226m  [39m[48;2;221;203;187m  [39m[48;2;238;230;226m  [39m[48;2;236;228;221m  [39m[48;2;239;231;226m  [39m[48;2;237;230;224m  [39m[48;2;208;195;185m  [39m[48;2;133;108;90m  [39m[48;2;127;99;73m  [39m[48;2;142;123;103m  [39m[48;2;166;149;127m  [39m[48;2;188;173;154m  [39m[48;2;185;169;147m  [39m[48;2;183;166;142m  [39m[48;2;184;167;143m  [39m[48;2;172;153;123m  [39m[48;2;193;180;161m  [39m[49m
[39m[48;2;223;217;209m  [39m[48;2;222;211;200m  [39m[48;2;208;189;166m  [39m[48;2;225;215;205m  [39m[48;2;200;173;148m  [39m[48;2;221;209;195m  [39m[48;2;230;221;213m  [39m[48;2;238;229;227m  [39m[48;2;235;226;221m  [39m[48;2;230;221;215m  [39m[48;2;215;203;194m  [39m[48;2;187;172;160m  [39m[48;2;158;141;122m  [39m[48;2;195;182;168m  [39m[48;2;202;190;174m  [39m[48;2;195;182;168m  [39m[48;2;195;182;165m  [39m[48;2;186;170;144m  [39m[48;2;184;167;144m  [39m[48;2;193;181;161m  [39m[49m
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        
                                        


[  FAILED  ] pixelator_tests.test1 (14 ms)
[----------] 1 test from pixelator_tests (14 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (14 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] pixelator_tests.test1

 1 FAILED TEST

7/7 Test #7: stb_image_data_view_tests.test2 ...   Passed    0.01 sec

86% tests passed, 1 tests failed out of 7

Total Test time (real) =   0.02 sec

The following tests FAILED:
	  1 - pixelator_tests.test1 (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
