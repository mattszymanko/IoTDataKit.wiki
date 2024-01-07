# IoTDataKit Troubleshooting
This section provides guidance for addressing common issues that users may encounter while working with IoTDataKit.

## Table of Contents

1. [Library Compilation Errors](#library-compilation-errors)
2. [Runtime Errors](#runtime-errors)
3. [File I/O Issues](#file-io-issues)
4. [Data Calculation Errors](#data-calculation-errors)
5. [File-related Issues](#file-related-issues)
6. [General Troubleshooting Steps](#general-troubleshooting-steps)

---

## 1. Library Compilation Errors

### 1.1 Error: `Undefined reference to IoTData::IoTData(std::vector<double, std::allocator<double> > const&)`

#### Possible Causes:
- The `IoTData.cpp` file might not be included in the compilation process.
- Issues with the CMake configuration or build system.

#### Solutions:
- Ensure that `IoTData.cpp` is included in your build system or CMake configuration.
- Double-check your CMakeLists.txt file for proper inclusion of source files.

---

## 2. Runtime Errors

### 2.1 Error: `Error: No data available for mean calculation.`

#### Possible Causes:
- Attempting to calculate the mean on an empty dataset.

#### Solutions:
- Verify that the dataset contains valid data before invoking statistical analysis functions.
- Check if the data has been successfully imported from a file or initialized.

### 2.2 Error: `Error: Insufficient data for standard deviation calculation.`

#### Possible Causes:
- Attempting to calculate the standard deviation with less than two data points.

#### Solutions:
- Ensure that the dataset has at least two data points before invoking statistical analysis functions.
- Check if the data has been successfully imported from a file or initialized.

---

## 3. File I/O Issues

### 3.1 Error: `Error: Unable to open the file for data export/import.`

#### Possible Causes:
- Incorrect file path or filename.
- Insufficient permissions to read or write to the specified file.

#### Solutions:
- Double-check the file path and filename for correctness.
- Ensure that the program has the necessary permissions to access the specified file.

---

## 4. Data Calculation Errors

### 4.1 Error: `Error: Unable to calculate mean/standard deviation.`

#### Possible Causes:
- Issues with the underlying data calculation algorithms.

#### Solutions:
- Validate that the data is of the correct type and within the expected range.
- Review the code for possible logical errors in the data calculation functions.

---

## 5. File-related Issues

### 5.1 Error: `Error: File format not supported.`

#### Possible Causes:
- Attempting to import a file with an unsupported format.

#### Solutions:
- Ensure that the file being imported follows the expected format (e.g., plain text with one value per line).
- Check the documentation for the supported file formats.

---

## 6. General Troubleshooting Steps

1. **Check Documentation:** Review the documentation to ensure proper usage of library functions.
2. **Update Dependencies:** Ensure that your build environment and dependencies are up-to-date.
3. **Debugging Output:** Add debugging statements or use debugging tools to trace the source of issues.
4. **Community Support:** If the issue persists, seek help from the community through GitHub issues.

If your issue is not covered here or you need additional assistance, please [open a new issue](https://github.com/mattszymanko/IoTDataKit/issues/new/choose) on GitHub, providing detailed information about the problem and steps to reproduce it.

---