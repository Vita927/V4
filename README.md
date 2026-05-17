### Лабораторная работа4

### Tutorial
### 1. Создали папку для CI

```
mkdir -p .github/workflows
```
### 2. Создаем файл CI
```
cat > .github/workflows/ci.yml <<'EOF'
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Install CMake
      run: sudo apt install cmake
    - name: Build
      run: |
        cmake -H. -B_build
        cmake --build _build
EOF
```

### 3. Добавляем файлы в Git
```
git add .github/
```
### 4. Сохраняем изменения локально
```
git commit -m "add GitHub Actions CI"
```
### 5. Отправляем на GitHub
```
git push origin master
```
### 6. Добавляем значок в README
```
nano README.md
```
### 7. Редактируем nano(добавляем ссылку)
```
[![CI](https://github.com/Vita927/lab04/actions/workflows/ci.yml/badge.svg)](https://github.com/Vita927/lab04/actions)
```
### 8. Обновляем README на GitHub
```
git add README.md
git commit -m "add build badge"
git push origin master
```

### Homework
### 1. Для formatter_lib
Создаём Git-репозиторий, подключаем к GitHub, добавляем CI для автоматической сборки.
```
cd ~/Vita927/workspace/homework/formatter_lib
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/Vita927/formatter_lib.git
git branch -M master
git push -u origin master

mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<'EOF'
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Install CMake
      run: sudo apt install cmake
    - name: Build
      run: |
        cmake -H. -B_build
        cmake --build _build
EOF

git add .github/
git commit -m "add CI"
git push origin master
```
Результат: Код на GitHub, Actions показывает зелёную галочку 
### 2. Для formatter_ex_lib
Создаём Git-репозиторий, подключаем к GitHub, добавляем CI для автоматической сборки.Добавляем недостающий formatter.h, упрощаем CMakeLists.txt, отправляем на GitHub с CI.
```
cd ~/Vita927/workspace/homework/formatter_ex_lib

cat > formatter.h <<'EOF'
#ifndef FORMATTER_H
#define FORMATTER_H

#include <string>

inline std::string format(const std::string& message) {
    return "Formatted: " + message;
}

#endif
EOF

cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(formatter_ex)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(formatter_ex STATIC formatter_ex.cpp)

target_include_directories(formatter_ex PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
EOF

git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/Vita927/formatter_ex_lib.git
git branch -M master
git push -u origin master

mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<'EOF'
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Install CMake
      run: sudo apt install cmake
    - name: Build
      run: |
        cmake -H. -B_build
        cmake --build _build
EOF

git add .github/
git commit -m "add CI"
git push origin master
```
Результат: Зелёная галочка 
### 3. Для hello_world
Создаём Git-репозиторий, подключаем к GitHub, добавляем CI для автоматической сборки.Упрощаем CMakeLists.txt (убираем зависимости от formatter_ex_lib), добавляем CI.
```
cd ~/Vita927/workspace/homework/formatter_ex_lib

cat > formatter.h <<'EOF'
#ifndef FORMATTER_H
#define FORMATTER_H

#include <string>

inline std::string format(const std::string& message) {
    return "Formatted: " + message;
}

#endif
EOF

cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(formatter_ex)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(formatter_ex STATIC formatter_ex.cpp)

target_include_directories(formatter_ex PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
EOF

git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/Vita927/formatter_ex_lib.git
git branch -M master
git push -u origin master

mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<'EOF'
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Install CMake
      run: sudo apt install cmake
    - name: Build
      run: |
        cmake -H. -B_build
        cmake --build _build
EOF

git add .github/
git commit -m "add CI"
git push origin master
```
Результат: Сборка без лишних зависимостей, зелёная галочка
### 4. Для solver_lib
Создаём Git-репозиторий, подключаем к GitHub, добавляем CI для автоматической сборки.Упрощаем CMakeLists.txt (убираем зависимости от formatter_ex_lib), добавляем CI.
```
cd ~/Vita927/workspace/homework/hello_world

cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(hello_world)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(hello_world hello_world.cpp)
EOF

git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/Vita927/hello_world.git
git branch -M master
git push -u origin master

mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<'EOF'
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Install CMake
      run: sudo apt install cmake
    - name: Build
      run: |
        cmake -H. -B_build
        cmake --build _build
EOF

git add .github/
git commit -m "add CI"
git push origin master
```
Результат: Сборка без лишних зависимостей, зелёная галочка
### 5. Для solver
Упрощаем CMakeLists.txt, создаём простой solver.cpp, добавляем CI.
```
cd ~/Vita927/workspace/homework/solver

cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(solver)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(solver solver.cpp)
EOF

git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/Vita927/solver.git
git branch -M master
git push -u origin master

mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<'EOF'
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Install CMake
      run: sudo apt install cmake
    - name: Build
      run: |
        cmake -H. -B_build
        cmake --build _build
EOF

git add .github/
git commit -m "add CI"
git push origin master
```
Результат: Сборка без лишних зависимостей, зелёная галочка
