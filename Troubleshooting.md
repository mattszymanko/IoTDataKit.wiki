# IoTDataKit Troubleshooting
This guide helps address common issues encountered while using IoTDataKit `v0.9.0-alpha` and later.

## Table of Contents

1.  [Compilation Errors](#1-compilation-errors)
2.  [Runtime Errors](#2-runtime-errors)
3.  [JSON File Issues](#3-json-file-issues)
4.  [CSV File Issues (`IoTData`)](#4-csv-file-issues-iotdata)
5.  [Data Calculation Errors](#5-data-calculation-errors)
6.  [General Troubleshooting Steps](#6-general-troubleshooting-steps)

---

## 1. Compilation Errors

### 1.1 Error: Compiler cannot find headers (`IoTData.h`, `DataSet.h`, `nlohmann/json.hpp`)

#### Possible Causes:
*   Include paths are not configured correctly in your build system (CMake or manual).
*   If using CMake `FetchContent` or `add_subdirectory`, the `target_link_libraries(your_target PRIVATE iot_data_kit)` command is missing or incorrect for your target.
*   If using manual integration, the `nlohmann/json` headers were not downloaded or added to include paths.
*   The IoTDataKit headers themselves were not copied correctly (manual integration).

#### Solutions:
*   **CMake:** Ensure `target_link_libraries` links your executable/library target against `iot_data_kit`. Verify `FetchContent` or `add_subdirectory` is working correctly (check CMake output).
*   **Manual:** Double-check your compiler's include path settings (`-I` flag for GCC/Clang, Include Directories in MSVC). Ensure `nlohmann/json.hpp` is accessible.

### 1.2 Error: Compiler errors related to C++17 features (`static_assert`, `if constexpr`, `std::filesystem`, etc.)

#### Possible Causes:
*   Your compiler does not fully support C++17.
*   The C++17 standard was not enabled for your project (`-std=c++17` or `/std:c++17`).

#### Solutions:
*   Ensure you are using a C++17 compliant compiler (see Prerequisites).
*   Set the C++ standard correctly in your build system (CMake automatically sets it based on the project definition; check your manual build flags if not using CMake).

### 1.3 Error: Template-related errors (e.g., `undefined reference` for template methods, ambiguous calls)

#### Possible Causes:
*   Forgetting to specify template arguments (e.g., using `IoTData` instead of `IoTData<double>`).
*   Issues specific to your compiler's template instantiation (less common with header-only).

#### Solutions:
*   Ensure you provide the correct data type when using `IoTData<T>` and `DataSet<T>` (e.g., `IoTData<float>`, `DataSet<int>`).

### 1.4 Error: `nlohmann/json.hpp` related compilation errors.

#### Possible Causes:
*   The version of `nlohmann/json` fetched or included is incompatible or corrupted.
*   Compiler issues specific to the JSON library.

#### Solutions:
*   **CMake:** Delete your build directory and rerun CMake to fetch a clean copy. Ensure you're using a compatible tag (v3.11.3 recommended).
*   **Manual:** Re-download `nlohmann/json.hpp`. Check the `nlohmann/json` GitHub page for known compiler compatibility issues.

---

## 2. Runtime Errors

### 2.1 Error: `IoTDataEmptyException: Error: No data available for [mean/median/min/max/etc.] calculation.`

#### Possible Causes:
*   Calling a statistical function on an `IoTData` object that contains no data points.
*   Could occur after `clearData()` or if data import failed silently (unlikely with current checks).

#### Solutions:
*   Check `getDataSize()` or `empty()` before calling statistical methods.
*   Ensure data was properly initialized or imported.

### 2.2 Error: `IoTDataInsufficientException: Error: Insufficient data (...) for [standard deviation/normalization/resampling/moving average] calculation.`

#### Possible Causes:
*   Calling a function that requires a minimum number of data points (e.g., 2 for `normalizeData`, `resampleData`; `windowSize` for `calculateMovingAverage`).

#### Solutions:
*   Check `getDataSize()` against the requirements of the function before calling it.

### 2.3 Error: `IoTDataException: Error: Data contains invalid values (NaN or infinity) during calculation.` or `Sum resulted in an invalid value (NaN or infinity).`

#### Possible Causes:
*   Input data contains `NaN` (Not a Number) or `Infinity` floating-point values.
*   Intermediate calculations resulted in `NaN` or `Infinity` (e.g., division by zero, operations on very large numbers).

#### Solutions:
*   Cleanse input data before adding it to `IoTData` or `DataSet`.
*   Use `filterOutliers` with a predicate checking for `std::isnan` or `std::isinf` *before* performing calculations.
*   Check scaling factors or other parameters used in transformations.

### 2.4 Error: `IoTDataException: Error: Series with name '...' already exists / not found in the DataSet.`

#### Possible Causes:
*   `DataSet::addSeries`: Trying to add a series with a name that's already used.
*   `DataSet::getSeries` / `removeSeries`: Trying to access or remove a series using a name that doesn't exist.

#### Solutions:
*   Use `DataSet::hasSeries(name)` to check existence before getting or removing.
*   Use `DataSet::getSeriesNames()` to see available names.
*   Ensure unique names when adding series.

### 2.5 Error: `IoTDataException: Error: newTimestamps vector must be sorted for interpolation.`

#### Possible Causes:
*   The `std::vector<Timestamp>` passed to `IoTData::interpolateData` was not sorted chronologically.

#### Solutions:
*   Sort the vector of target timestamps before calling `interpolateData`.

### 2.6 Error: `std::out_of_range` (potentially from `trimData`)

#### Possible Causes:
*   Calling `IoTData::trimData` with a percentage less than 0 or greater than or equal to 100.

#### Solutions:
*   Ensure the trim percentage is within the valid range `[0, 100)`.

---

## 3. JSON File Issues (`DataSet`)

### 3.1 Error: `IoTDataFileException: Error: Unable to open file '...' for DataSet JSON import/export.`

#### Possible Causes:
*   Incorrect file path or filename.
*   Insufficient file system permissions (read permission for import, write permission for export).
*   File is locked by another process.

#### Solutions:
*   Verify the file path and name are correct relative to the running executable.
*   Check file/directory permissions.
*   Ensure the file is not open elsewhere.

### 3.2 Error: `IoTDataFileException: Error parsing JSON file '...': [json.exception.parse_error] ...`

#### Possible Causes:
*   The JSON file has syntax errors (missing commas, brackets, quotes, etc.).
*   The file is not a valid JSON file.

#### Solutions:
*   Validate the JSON file using an external validator (e.g., online JSON lint tools).
*   Carefully check the structure generated by `exportToJson` if comparing against manually created files.

### 3.3 Error: `IoTDataException: Error: Root element in JSON file '...' is not an object.`

#### Possible Causes:
*   The JSON file's top-level structure is an array (`[]`) or a primitive value, not an object (`{}`). `DataSet` expects an object where keys are series names.

#### Solutions:
*   Ensure the JSON file starts with `{` and ends with `}` and contains key-value pairs representing series.

### 3.4 Error: `IoTDataException: Error: Series '...' is missing 'timestamps_epoch_s' or 'values' key.` or `... are not arrays.` or `Mismatch between number of timestamps and values...`

#### Possible Causes:
*   The structure within a series object in the JSON is incorrect (missing keys, keys mapping to non-arrays, or arrays having different lengths).

#### Solutions:
*   Verify each series object in the JSON follows the format: `"series_name": {"timestamps_epoch_s": [...], "values": [...]}` where both arrays have the same length.

### 3.5 Error: `IoTDataException: Error processing data for series '...': Type mismatch - ...` or `Non-integer timestamp found...`

#### Possible Causes:
*   The data types within the JSON arrays do not match the expected type `T` for the `DataSet<T>` being imported into (e.g., trying to load `"abc"` into a `DataSet<double>`).
*   Timestamps are not integer epoch second values.

#### Solutions:
*   Ensure values in the `values` array can be correctly parsed as type `T`.
*   Ensure values in the `timestamps_epoch_s` array are integers.

---

## 4. CSV File Issues (`IoTData`)

> [!NOTE]
> These relate to the `exportDataToFile` and `importDataFromFile` methods on the `IoTData<T>` class, not the `DataSet` JSON functions.

### 4.1 Error: `IoTDataFileException: Error: Unable to open file '...' for data export/import.`

#### Possible Causes:
*   See Section 3.1.

#### Solutions:
*   See Section 3.1.

### 4.2 Error: `IoTDataFileException: Error: Input file '...' is empty.` or `No valid data found...`

#### Possible Causes:
*   The specified CSV file exists but contains no content or only an invalid header/whitespace.

#### Solutions:
*   Ensure the input file contains data in the expected format.

### 4.3 Error: `IoTDataFileException: Error in file '...' line X: Invalid format. Expected 'TimestampEpochSeconds,Value'.` or `Unexpected characters after value.`

#### Possible Causes:
*   A line in the CSV file does not conform to the `integer_timestamp,numeric_value` format.
*   Extra characters exist on a line after the value.
*   Incorrect delimiter (should be a comma).

#### Solutions:
*   Manually inspect the specified line in the CSV file.
*   Ensure timestamps are integers and values match the expected type `T`.
*   Ensure commas are used as delimiters and there's no trailing data on lines.

---

## 5. Data Calculation Errors

### 5.1 Error: `IoTDataInsufficientException: Error: Cannot normalize data with zero standard deviation (constant data).`

#### Possible Causes:
*   Calling `normalizeData()` on an `IoTData` series where all values are identical. Division by zero (standard deviation) is mathematically undefined.

#### Solutions:
*   Check if data is constant before calling `normalizeData()`. Decide on desired behavior (skip normalization, treat result as zero, etc.). The library currently throws.

### 5.2 Unexpected numerical results (precision issues, slight deviations)

#### Possible Causes:
*   Floating-point arithmetic limitations inherent in computers.
*   Order of operations affecting precision.
*   Using `float` vs `double` template arguments.

#### Solutions:
*   Use `double` for `IoTData<T>` / `DataSet<T>` when higher precision is needed.
*   Be aware of floating-point limitations; compare results using tolerances rather than exact equality (e.g., `EXPECT_NEAR` in GoogleTest).
*   Review the specific algorithms used if high numerical stability is critical.

---

## 6. General Troubleshooting Steps

1.  **Check Prerequisites:** Ensure you are using a C++17 compiler and CMake 3.14+.
2.  **Clean Build:** Delete your build directory (`build/` or similar) and rerun CMake configuration and build steps. This resolves issues with cached configurations or old object files.
3.  **Check Dependencies:** Verify that `nlohmann/json` is being correctly fetched and included if using `DataSet` JSON features.
4.  **Isolate the Problem:** Create a minimal reproducible example demonstrating the issue. This helps pinpoint whether the problem is in library usage, input data, or the library itself.
5.  **Add Debug Output:** Print values, sizes, timestamps before and after problematic function calls to understand the state.
6.  **Review Documentation & Examples:** Ensure your usage matches the intended API as shown in examples and documentation (once updated).
7.  **Check Library Version:** Ensure you are using the version of IoTDataKit you intend to use (e.g., `v0.9.0-alpha`).
8.  **Community Support:** If the issue persists after trying these steps, please [open a new issue](https://github.com/mattszymanko/IoTDataKit/issues/new/choose) on GitHub. Provide:
    *   The version of IoTDataKit you are using.
    *   Your operating system and compiler version.
    *   A clear description of the problem and what you expected to happen.
    *   Steps to reproduce the issue, ideally with a minimal code example.
    *   Any error messages encountered.
---