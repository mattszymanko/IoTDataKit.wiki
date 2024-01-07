# What is IoTDataKit
The IoTDataKit is a C++ framework designed to handle and analyze data from IoT devices. It provides various features, including data manipulation, filtering, statistical analysis, and more.

# Prerequisites
The following prerequisites are required for IoTDataKit to function properly:
* [Microsoft Visual C++ 2015-2019 Redistributable 64 Bit](https://aka.ms/vs/16/release/vc_redist.x64.exe)
> [!NOTE]  
> **CMake (version 3.15 or higher)** and a **C++ Compiler with C++11 support (e.g., GCC, Clang, MSVC)** are required for compiling the library locally.

# Installation
### DLL Installation
1. Download the latest [**IoTDataKit.dll**](https://github.com/mattszymanko/IoTDataKit/releases).
2. Place the `IoTDataKit.dll` file in your project's directory or in a directory included in your project's search path.
> [!IMPORTANT]  
> Ensure that the `include` folder, containing `IoTData.h` and `IoTDataException.h`, is in your project's include path.


> [!WARNING]  
> Please ensure that you're using the latest currently available version of **IoTDataKit**, as we do not provide support for older, legacy versions. Furthermore, they may be outdated and negatively affect your experience.

### Local Library Compilation
1. Clone the repository:

    ```bash
    git clone https://github.com/mattszymanko/IoTDataKit.git
    cd iot-data-kit
    ```

2. Create a build directory and navigate into it:

    ```bash
    mkdir build
    cd build
    ```

3. Run CMake to configure the build:

    ```bash
    cmake ..
    ```

4. Build the library:

    ```bash
    cmake --build .
    ```

> [!IMPORTANT]  
> Ensure that you have the necessary dependencies installed before running the build commands.
# Usage Overview
### Creating IoTData Objects
To start using the IoTDataKit, include the `IoTData.h` header file in your project:

```cpp
#include "IoTData.h"
```

Create an `IoTData` object by passing an initial set of data:

```cpp
std::vector<double> initialData = {1.0, 2.0, 3.0, 4.0, 5.0};
IoTData iotData(initialData);
```

### Basic Data Manipulation

Append new data to the IoTData object:

```cpp
iotData.appendData(6.0);
```

Clear the existing data:

```cpp
iotData.clearData();
```

Get the size of the data:

```cpp
size_t dataSize = iotData.getDataSize();
```

### Data Filtering

Filter out outliers from the data:

```cpp
iotData.filterOutliers(10.0);
```

### Statistical Analysis

Calculate the mean and standard deviation of the data:

```cpp
double mean = iotData.calculateMean();
double stdev = iotData.calculateStandardDeviation();
```

### Data Transformation

Scale the data by a factor:

```cpp
iotData.scaleData(2.0);
```

Normalize the data:

```cpp
iotData.normalizeData();
```

### Exporting and Importing Data

Export data to a file:

```cpp
iotData.exportDataToFile("output.txt");
```

Import data from a file:

```cpp
iotData.importDataFromFile("input.txt");
```
> [!Caution]  
> When importing data from a file, ensure the file format and structure match the expected format to prevent data corruption.

### Data Visualization

Plot the data (hypothetical):

```cpp
iotData.plotData();
```
> [!WARNING]  
> Data visualization is not implemented at this time. We plan to introduce this feature in future updates.

## Advanced Features

### Exception Handling

> [!IMPORTANT]  
> The library uses exception handling to report errors. Ensure to handle exceptions appropriately in your code.

```cpp
try {
    double mean = iotData.calculateMean();
} catch (const IoTDataException& e) {
    std::cerr << "Error: " << e.what() << std::endl;
}
```