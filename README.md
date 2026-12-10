[模板(1).md](https://github.com/user-attachments/files/36188035/1.md)
# biji-# C++ 开卷考试通用代码模板

本资料包含常用头文件、文件读取、文件输出、命令行参数处理和主函数框架。代码中 `TODO` 表示需要根据考试题目补充或修改的部分。

## 1. 常用头文件（Header Files）

```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <map>
#include <cmath>
#include <algorithm>
#include <numeric>
#include <iomanip>
#include <stdexcept>

using namespace std;
```

| 头文件 | 用途 |
| --- | --- |
| `<iostream>` | `cin`、`cout`、`cerr` |
| `<fstream>` | `ifstream`、`ofstream`，文件读写 |
| `<sstream>` | `istringstream`，解析一行字符串 |
| `<string>` | 字符串、`getline`、`stoi`、`stod` |
| `<vector>` | 动态数组 |
| `<map>` | 键值对、数据库查询 |
| `<cmath>` | `sqrt`、`pow` 等数学函数 |
| `<algorithm>` | `min`、`max`、`sort` 等 |
| `<numeric>` | `accumulate` 等数值运算 |
| `<iomanip>` | `setprecision`、`setw` 等输出格式 |
| `<stdexcept>` | `runtime_error` 等异常 |

## 2. 文件读取（Read File）

### 2.1 通用逐行读取模板

适用于固定列数、可变列数以及含空行或 `#` 注释行的文本文件。使用 `getline` 读取整行，再通过 `istringstream` 解析其中的数据。

```cpp
void readFile(const string& filename) {
    // 1. Open the input file
    ifstream file(filename);

    // 2. Check whether the file is opened
    if (!file.is_open()) {
        throw runtime_error("Cannot open file: " + filename);
    }

    // 3. Define data containers
    // TODO: Define containers to store data

    // TODO: Read header information if needed

    // 4. Read the file line by line
    string line;

    while (getline(file, line)) {
        istringstream ss(line);
        ss >> ws;

        // Skip empty lines and comments
        if (ss.eof() || ss.peek() == '#') {
            continue;
        }

        // TODO: Define variables
        // TODO: Read data using ss >>
        // TODO: Validate the data
        // TODO: Store the data in containers
    }

    // 5. Check for file reading errors
    if (file.bad() || !file.eof()) {
        throw runtime_error("Failed to read file: " + filename);
    }

    // 6. Close the file
    file.close();

    // 7. Return the stored data if needed
    // TODO: Return data
}
```

**考试时需要修改的部分：**

- 根据题目定义变量和数据容器（如 `vector`、`map` 或自定义类型）。
- 根据文件格式填写 `ss >>` 后面的变量，并检查读取是否成功。
- 如果文件有表头，在循环前读取；如果注释规则不同，修改跳过注释的判断。
- 将读取的数据存入容器。
- 如果需要返回数据，将 `void` 改为相应的返回类型，并添加 `return data;`；也可以通过引用参数保存数据。

### 2.2 常用读取及存储语句

以下为独立的参考语句，按题目选择使用，变量应事先定义。

| 操作 | 参考代码 |
| --- | --- |
| 从文件中读取一整行 | `getline(file, line);` |
| 将字符串转换为输入流 | `istringstream ss(line);` |
| 跳过前导空白字符 | `ss >> ws;` |
| 查看下一个字符 | `ss.peek()` |
| 从当前行读取多个数据 | `ss >> a >> b >> c;` |
| 读取当前行剩余的字符串 | `getline(ss >> ws, text);` |
| 判断是否读取成功 | `if (!(ss >> value))` |
| 定义动态数组 | `vector<double> data;` |
| 向动态数组中添加数据 | `data.push_back(value);` |
| 定义键值对容器 | `map<string, double> data;` |
| 存储键值对 | `data[key] = value;` |
| 返回数据 | `return data;` |

如果一行中剩余的数据数量未知，可以使用：

```cpp
double value;
while (ss >> value) {
    // TODO: Store value
}
```

`getline(file, line)` 每次读取一整行，而 `file >> line` 在 `line` 为字符串时每次读取一个以空白字符分隔的单词。此处统一采用逐行读取模板，以便保留行的边界。

## 3. 文件输出（Write File）

### 3.1 通用输出模板

```cpp
void writeFile(const string& filename) {
    // TODO: Add parameters for the data to be written

    // 1. Open the output file
    ofstream file(filename);

    // 2. Check whether the file is opened
    if (!file.is_open()) {
        throw runtime_error("Cannot open file: " + filename);
    }

    // 3. Set the output format if needed
    // file << fixed << setprecision(3);

    // 4. Write data to the file
    // TODO: Write report title
    // TODO: Write results
    // TODO: Write data using loops if needed

    // 5. Close the file
    file.close();

    // 6. Check whether writing is successful
    if (!file) {
        throw runtime_error("Failed to write file: " + filename);
    }
}
```

**考试时需要修改的部分：** 在函数参数列表中添加待输出的数据，根据题目给定的输出格式编写 `file << ...` 语句；如需输出多个对象或矩阵，添加相应循环。

例如函数参数可以写为 `const vector<double>& data`，使用常量引用避免复制整个容器。

### 3.2 常用输出语句

| 操作 | 参考代码 |
| --- | --- |
| 输出字符串 | `file << "Result:";` |
| 输出变量 | `file << value;` |
| 输出空格 | `file << " ";` |
| 输出换行 | `file << endl;` |
| 输出标题及结果 | `file << "Mean: " << mean << endl;` |
| 保留三位小数 | `file << fixed << setprecision(3);` |
| 设置下一项输出的最小宽度 | `file << setw(20);` |
| 左对齐 | `file << left;` |
| 右对齐 | `file << right;` |

循环输出容器中的数据：

```cpp
for (const auto& value : data) {
    // TODO: Modify the output format
    file << value << endl;
}
```

注意：普通 `ofstream` 打开文件时会覆盖原有内容；如确实需要追加内容，可使用 `ofstream file(filename, ios::app);`。

## 4. 主函数（Main Function）

### 4.1 通用主函数模板

以下以一个输入文件和一个输出文件为例，文件数量和参数顺序根据考试题目修改。

```cpp
int main(int argc, char* argv[]) {
    // 1. Check command-line arguments
    // TODO: Modify the required number of arguments
    if (argc < 3) {
        cerr << "Usage: " << argv[0]
             << " <input_file> <output_file>" << endl;
        return 1;
    }

    // 2. Get command-line arguments
    string inputFile = argv[1];
    string outputFile = argv[2];
    // TODO: Add more arguments if needed

    try {
        // 3. Read input data
        // TODO: Call the file reading functions

        // 4. Validate input data
        // TODO: Check the validity of data

        // 5. Process data
        // TODO: Call the calculation functions

        // 6. Write results
        // TODO: Call the file writing functions

    }
    catch (const exception& e) {
        cerr << "Error: " << e.what() << endl;
        return 1;
    }

    return 0;
}
```

### 4.2 命令行参数（Command-line Arguments）

| 参数 | 含义 |
| --- | --- |
| `argc` | 命令行参数总数（包含程序名称） |
| `argv[0]` | 程序名称 |
| `argv[1]` | 第一个参数 |
| `argv[2]` | 第二个参数 |
| `argv[3]` | 第三个参数 |
| `argv[4]` | 第四个参数 |

#### 情况一：一个输入文件、一个输出文件

运行方式：

```bash
./program input.txt output.txt
```

```cpp
if (argc < 3) {
    cerr << "Not enough arguments" << endl;
    return 1;
}

string inputFile = argv[1];
string outputFile = argv[2];
```

#### 情况二：两个输入文件、一个输出文件

运行方式：

```bash
./program input1.txt input2.txt output.txt
```

```cpp
if (argc < 4) {
    cerr << "Not enough arguments" << endl;
    return 1;
}

string inputFile1 = argv[1];
string inputFile2 = argv[2];
string outputFile = argv[3];
```

#### 情况三：存在可选参数

例如在情况二的基础上，增加一个可选数值参数（示例默认值为 `5.0`）。

```bash
./program input1.txt input2.txt output.txt 3.0
```

在 `try` 内加入：

```cpp
double parameter = 5.0;  // TODO: Modify the default value

if (argc >= 5) {
    parameter = stod(argv[4]);
}

// TODO: Validate the parameter
```

- `stoi()`：将字符串转换为整数。
- `stod()`：将字符串转换为浮点数。
- 转换可能抛出异常，建议放在 `try` 内。
- 如果题目要求参数数量必须完全一致，可使用 `argc != 3` 等判断。

### 4.3 异常处理（Exception Handling）

在普通函数中发现错误时：

```cpp
throw runtime_error("Error message");
```

在 `main` 中统一捕获错误：

```cpp
try {
    // TODO: Call functions
}
catch (const exception& e) {
    cerr << "Error: " << e.what() << endl;
    return 1;
}
```

`return 0` 表示程序正常结束，`return 1` 表示程序执行失败。局部文件流在异常退出函数时会自动关闭。

## 5. 整体程序组织（Program Structure）

建议按照下面的顺序组织程序，将 `main` 调用的函数定义放在 `main` 前面（也可以提前声明）。

```cpp
// 1. Header Files
// TODO: Include header files

// 2. Data Structures
// TODO: Define structures or classes

// 3. Input Functions
// TODO: Define file reading functions

// 4. Validation Functions
// TODO: Define data validation functions

// 5. Processing Functions
// TODO: Define calculation functions

// 6. Output Functions
// TODO: Define file writing functions

// 7. Main Function
// TODO: Use the main function template
```

程序的基本执行顺序：

```text
Check arguments
      |
      v
Read input files
      |
      v
Validate data
      |
      v
Process data
      |
      v
Write output files
```

## 6. 考试时的使用方法

1. 复制常用头文件和 `main` 函数模板，修改命令行参数。
2. 根据题目定义变量、数据结构和容器。
3. 复制逐行读取模板，填写读取、检查、存储和返回数据的代码。
4. 根据题目实现具体的计算函数。
5. 复制文件输出模板，填写函数参数和报告格式。
6. 在 `main` 中依次调用各个函数，编译并检查运行结果。

单文件程序的参考编译命令：

```bash
g++ -std=c++11 main.cpp -o program
./program input.txt output.txt
```

如果考试指定了其他 C++ 标准或编译方式，以考试要求为准。本资料仅提供通用代码骨架，未预设具体数据格式、计算算法或题目专属验证规则；需要完成 `TODO` 并修改函数签名后才能实现实际任务。
