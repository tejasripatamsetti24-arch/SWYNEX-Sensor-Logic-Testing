# SWYNEX-Sensor-Logic-Testing
Python-based sensor logic testing for missing samples and out-of-range values as part of SWYNEX Embedded Systems Internship Task 3.
# SWYNEX Embedded Systems Internship – Task 3

## Project: Test Sensor Logic

### Objective
To test sensor logic by identifying missing sensor samples and out-of-range values using Python.

### Tools Used
- Python
- Google Colab
- Pandas
- NumPy

### Input Dataset
- practice-data.csv
- 24 synthetic sensor records
- Voltage, Current and Temperature sensors

### Testing Performed
1. Missing sensor sample detection.
2. Out-of-range value detection.
3. Normal sensor value verification.

### Validation Results

| Test Case | Expected | Observed | Status |
|---|---|---|---|
| Missing Sensor Sample | Missing detected | Missing detected | PASS |
| Out-of-Range Value | OUT OF RANGE | OUT OF RANGE | PASS |
| Normal Sensor Value | NORMAL | NORMAL | PASS |

### Output
- task3-test-results.csv

### Assumptions
Sensor values greater than their configured threshold are classified as OUT OF RANGE. Missing values are treated as invalid samples.

### Limitations
This project uses simulated sensor data and does not involve physical hardware.

### Conclusion
The sensor logic was tested using missing-value and threshold validation cases.
