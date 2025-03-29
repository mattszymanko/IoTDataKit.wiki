# Welcome to IoTDataKit!

IoTDataKit is a modern C++17 header-only library designed for handling and analyzing time-series data, commonly encountered in IoT applications. It provides flexible data structures and a range of functionalities for data manipulation, filtering, statistical analysis, and serialization.

*   **Flexible:** Handle single or multiple related time series with templated data types (`IoTData<T>`, `DataSet<T>`).
*   **Modern:** Utilizes C++17 features and `std::chrono` for accurate time representation.
*   **Easy-to-Integrate:** As a header-only library with CMake support (including automatic dependency fetching), adding IoTDataKit to your project is straightforward.
*   **Extensible:** Provides core functionalities for time-series processing, forming a base for more complex IoT applications.

# Prerequisites

> [!IMPORTANT]
> IoTDataKit requires a **C++17 compliant compiler** (e.g., GCC 7+, Clang 5+, MSVC 19.14+/Visual Studio 2017+, Apple Clang 10+).

To **build the examples or tests**, or to integrate IoTDataKit using CMake's `FetchContent` or `add_subdirectory`:
*   **CMake version 3.14 or higher** is required.

The library itself depends on:
*   **nlohmann/json library (v3.11.3+):** Required for `DataSet` JSON serialization. Included automatically if using CMake's `FetchContent`.

# Installation / Integration

Being a header-only library, you don't strictly *install* IoTDataKit in the traditional sense (like a DLL). You integrate its headers into your project.

### Recommended: Using CMake

This is the easiest way, especially if your project already uses CMake. It handles dependencies automatically.

1.  **Using `FetchContent` (CMake 3.11+):** Add this to your `CMakeLists.txt`:

    ```cmake
    include(FetchContent)

    # Declare IoTDataKit dependency
    FetchContent_Declare(
        iotdatakit_dep # Arbitrary name for the dependency
        GIT_REPOSITORY https://github.com/mattszymanko/IoTDataKit.git
        GIT_TAG main # Or specific tag like v0.9.0-alpha
        # Consider adding GIT_SHALLOW TRUE for faster clones
    )

    # Make IoTDataKit (and its dependencies like nlohmann_json) available
    FetchContent_MakeAvailable(iotdatakit_dep)

    # Link your target against the INTERFACE library
    target_link_libraries(your_target_name PRIVATE iot_data_kit)
    ```

2.  **Using `add_subdirectory`:** Clone IoTDataKit into a subdirectory (e.g., `external/`) of your project, then add:

    ```cmake
    # Add the subdirectory where you cloned IoTDataKit
    add_subdirectory(external/IoTDataKit)

    # Link your target against the INTERFACE library
    target_link_libraries(your_target_name PRIVATE iot_data_kit)
    ```

### Manual Integration (Not Recommended for complex projects)

1.  Copy the `include/` directory from IoTDataKit into your project.
2.  Manually add the `nlohmann/json` library headers (download separately) to your include paths.
3.  Ensure your compiler is set to C++17 standard.

> [!WARNING]
> Manual integration requires you to manage dependencies yourself and is more error-prone. CMake is highly recommended.

# Usage Overview

### Include Headers

```cpp
#include "IoTData.h" // For single time series
#include "DataSet.h" // For collections of series
#include <vector>
#include <chrono>  // For creating Timestamps

using namespace std::chrono; // Optional for brevity
```

### Creating `IoTData<T>` (Single Series)

```cpp
// Data points (using double here)
std::vector<double> tempData = {20.5, 21.0, 21.5};

// Corresponding timestamps
std::vector<Timestamp> tempTimestamps = {
    system_clock::now() - seconds(10),
    system_clock::now() - seconds(5),
    system_clock::now()
};

// Create the series object
IoTData<double> temperatureSeries(tempData, tempTimestamps);

// Access data
size_t size = temperatureSeries.getDataSize();
const auto& values = temperatureSeries.getData();
const auto& times = temperatureSeries.getTimestamps();
```

### Appending Data

```cpp
temperatureSeries.appendData(21.8, system_clock::now() + seconds(5));
```

### Basic Analysis (`IoTData`)

```cpp
double meanTemp = temperatureSeries.calculateMean();
double stdDevTemp = temperatureSeries.calculateStandardDeviation();
double minTemp = temperatureSeries.min();
double maxTemp = temperatureSeries.max();
double medianTemp = temperatureSeries.median();

// Calculate moving average (window size 2)
// Result size is data.size() - windowSize + 1
std::vector<double> movingAvg = temperatureSeries.calculateMovingAverage(2);

// Calculate windowed mean (window size 2)
// Result size is same as data.size()
std::vector<double> windowedMean = temperatureSeries.calculateWindowedMean(2);
```

### Filtering & Transformation (`IoTData`)

```cpp
// Filter values outside 15-25 range
temperatureSeries.filterOutliers([](double val){ return val < 15.0 || val > 25.0; });

// Scale data
temperatureSeries.scaleData(1.1);

// Normalize data (Z-score)
temperatureSeries.normalizeData();
```

### Creating `DataSet<T>` (Multiple Series)

```cpp
// Assume temperatureSeries is already created
// Create another series
std::vector<double> humidData = {60.1, 62.3};
std::vector<Timestamp> humidTimestamps = {
    system_clock::now() - seconds(8), // Note: Timestamps can differ from temp series
    system_clock::now() - seconds(3)
};
IoTData<double> humiditySeries(humidData, humidTimestamps);

// Create a DataSet
DataSet<double> sensorReadings;

// Add series (copies the data)
sensorReadings.addSeries("temperature", temperatureSeries);
sensorReadings.addSeries("humidity", humiditySeries);

// Check contents
if (sensorReadings.hasSeries("temperature")) {
    const auto& temp = sensorReadings.getSeries("temperature");
    std::cout << "Temperature points: " << temp.getDataSize() << std::endl;
}

// List all series names
std::vector<std::string> names = sensorReadings.getSeriesNames();
```

### JSON Serialization (`DataSet`)

> [!NOTE]
> JSON export/import is the recommended way to save and load `DataSet` objects containing multiple series.

```cpp
// Export the entire DataSet to JSON
try {
    sensorReadings.exportToJson("sensor_data.json");
} catch(const IoTDataFileException& e) {
    std::cerr << "Failed to export JSON: " << e.what() << std::endl;
}

// Import data from JSON into a new DataSet (clears existing data)
DataSet<double> loadedReadings;
try {
    loadedReadings.importFromJson("sensor_data.json");
    std::cout << "Loaded series: " << loadedReadings.size() << std::endl;
} catch(const IoTDataFileException& e) {
    std::cerr << "Failed to import JSON: " << e.what() << std::endl;
} catch(const IoTDataException& e) {
    std::cerr << "JSON data format error: " << e.what() << std::endl;
}
```

### Single Series I/O (`IoTData` - CSV like)

> [!TIP]
> These functions exist on `IoTData<T>` for simple, single-series CSV-like export/import (TimestampEpochSeconds,Value). Use `DataSet` and JSON for multiple series.

```cpp
// Export only the temperature series
try {
    temperatureSeries.exportDataToFile("temperature_only.csv");
} catch (const IoTDataFileException& e) {
    std::cerr << "Failed to export CSV: " << e.what() << std::endl;
}

// Import into a single series object (clears existing data)
IoTData<double> importedTemp;
try {
    importedTemp.importDataFromFile("temperature_only.csv");
} catch (const IoTDataFileException& e) {
    std::cerr << "Failed to import CSV: " << e.what() << std::endl;
}
```

### Exception Handling

> [!IMPORTANT]
> The library uses exceptions derived from `IoTDataException` to report errors (e.g., file not found, insufficient data, invalid format). Wrap calls in `try...catch` blocks.

```cpp
try {
    double mean = temperatureSeries.calculateMean(); // Can throw if empty
    DataSet<double> ds;
    ds.importFromJson("possibly_bad_data.json"); // Can throw various exceptions
} catch (const IoTDataEmptyException& e) {
    std::cerr << "Data Error: " << e.what() << std::endl;
} catch (const IoTDataFileException& e) {
    std::cerr << "File Error: " << e.what() << std::endl;
} catch (const IoTDataException& e) { // Catch other library errors
    std::cerr << "Library Error: " << e.what() << std::endl;
} catch (const std::exception& e) { // Catch potential std:: exceptions (e.g., from JSON library)
    std::cerr << "Standard Error: " << e.what() << std::endl;
}
```

### Data Visualization

> [!NOTE]
> The `plotData()` method is currently a placeholder that prints coordinates to the console. Proper graphical plotting is not implemented within the library itself. You would typically use the `getData()` and `getTimestamps()` methods to extract data for use with external plotting libraries.

---