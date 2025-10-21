# План переделки reVC под Android NDK

## Задачи:
- [x] Переместить src/ в jni/
- [x] Удалить ненужные папки для ПК: cmake/, codewarrior/, utils/, .clang-format, .gitattributes, .gitignore, .gitmodules, CMakeLists.txt, CODING_STYLE.md, conanfile.py, logo.png, logo.svg, premake-vs2015.cmd, premake-vs2017.cmd, premake-vs2019.cmd, premake5.exe, premake5.lua, premake5Linux, printHash.bat, printHash.sh, README.md
- [x] Создать Android.mk в jni/
- [x] Создать Application.mk в jni/
- [x] Изменить main() на android_main в src/skel/glfw/glfw.cpp
- [x] Удалить зависимости GLFW и заменить на Android API
- [x] Проверить и заменить функции C++11 на C++03
- [x] Добавить необходимые файлы инициализации для Android
- [x] Добавить библиотеку librw в Android.mk
- Исправь все ошибки при сборке [armeabi-v7a] Compile++ thumb: reVC <= Frontend.cpp
jni/core/Frontend.cpp:614:3: error: use of undeclared identifier 'glfwSetCursorPos'
                glfwSetCursorPos(PSGLOBAL(window), SCREEN_WIDTH / 2, SCREEN_HEIGHT / 2);
                ^
jni/core/Frontend.cpp:1587:23: warning: conversion from string literal to 'char *' is deprecated [-Wc++11-compat-deprecated-writable-strings]
                                DisplayHelperText("FEA_NAH");
                                                  ^
jni/core/Frontend.cpp:1941:25: warning: conversion from string literal to 'char *' is deprecated [-Wc++11-compat-deprecated-writable-strings]
                                                DisplayHelperText("FET_CIG");
                                                                  ^
jni/core/Frontend.cpp:1943:25: warning: conversion from string literal to 'char *' is deprecated [-Wc++11-compat-deprecated-writable-strings]
                                                DisplayHelperText("FET_RIG");
                                                                  ^
jni/core/Frontend.cpp:1949:24: warning: conversion from string literal to 'char *' is deprecated [-Wc++11-compat-deprecated-writable-strings]
                                        DisplayHelperText("FET_CIG");
                                                          ^
jni/core/Frontend.cpp:1956:23: warning: conversion from string literal to 'char *' is deprecated [-Wc++11-compat-deprecated-writable-strings]
                                DisplayHelperText("FET_EIG");
                                                  ^
jni/core/Frontend.cpp:2446:5: warning: add explicit braces to avoid dangling else [-Wdangling-else]
                } else {
                  ^
jni/core/Frontend.cpp:4549:36: error: use of undeclared identifier 'GLFW_KEY_R'
                if (glfwGetKey(PSGLOBAL(window), GLFW_KEY_R) == GLFW_PRESS) {
                                                 ^
jni/core/Frontend.cpp:4549:51: error: use of undeclared identifier 'GLFW_PRESS'
                if (glfwGetKey(PSGLOBAL(window), GLFW_KEY_R) == GLFW_PRESS) {
                                                                ^
jni/core/Frontend.cpp:4852:36: error: use of undeclared identifier 'glfwJoystickPresent'
                                        if (PSGLOBAL(joy1id) != -1 && glfwJoystickPresent(PSGLOBAL(joy1id))) {
                                                                      ^
jni/core/Frontend.cpp:4854:7: error: use of undeclared identifier 'glfwGetJoystickButtons'
                                                glfwGetJoystickButtons(PSGLOBAL(joy1id), &count);
                                                ^
jni/core/Frontend.cpp:5815:20: warning: conversion from string literal to 'char *' is deprecated [-Wc++11-compat-deprecated-writable-strings]
        DisplayHelperText("FEH_MPH");
                          ^
7 warnings and 5 errors generated.
make: *** [C:/ndk/n25/build/../build/core/build-binary.mk:424: obj/local/armeabi-v7a/objs/reVC/core/Frontend.o] Error 1
PS C:\CRMP\gtaVCre3> cd /d c:\CRMP\gtaVCre3 && ndk-build
строка:1 знак:24
+ cd /d c:\CRMP\gtaVCre3 && ndk-build
+                        ~~
Лексема "&&" не является допустимым разделителем операторов в этой версии.
    + CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : InvalidEndOfLine
 
PS C:\CRMP\gtaVCre3> 
- [ ] Протестировать сборку "C:\ndk\n25\ndk-build.cmd"
