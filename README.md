# Predicting Air Quality Index (AQI Checker)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/API-OpenWeatherMap-orange" />
  <img src="https://img.shields.io/badge/HTTP-Requests-green" />
  <img src="https://img.shields.io/badge/Data-JSON-lightgrey" />
  <img src="https://img.shields.io/badge/DateTime-Python-blue" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Environmental_Data_Analysis-2E8B57" />
  <img src="https://img.shields.io/badge/Technique-API_Integration-purple" />
  <img src="https://img.shields.io/badge/Method-Real--Time_Data_Retrieval-blue" />
  <img src="https://img.shields.io/badge/Processing-JSON_Parsing-orange" />
  <img src="https://img.shields.io/badge/Interface-Command_Line-lightgrey" />
</p>

<p align="center">
  <strong>Programming Language:</strong> Python
  <br/>
  <strong>Libraries:</strong> Requests, Datetime
  <br/>
  <strong>API:</strong> OpenWeatherMap Air Pollution API
  <br/>
  <strong>Techniques:</strong> API Integration, HTTP Requests, JSON Parsing, Data Extraction, Coordinate-Based Data Retrieval
  <br/>
  <strong>Methods:</strong> GET Request, Response Handling, Dictionary Mapping, Data Formatting, Exception Handling
  <br/>
  <strong>Domain:</strong> Environmental Monitoring | Air Quality Analysis
</p>

---

## 1. Project Overview

The **Predicting Air Quality Index (AQI Checker)** is a Python-based application that retrieves air pollution information for a geographical location using the OpenWeatherMap Air Pollution API.

The application uses latitude and longitude coordinates to fetch air quality information, extracts pollutant concentrations, and displays the Air Quality Index (AQI) on a scale of 1 to 5.

It also interprets the AQI value into understandable categories such as Good, Fair, Moderate, Poor, and Very Poor.

The main objective is to make air pollution information easier to access and understand through a simple Python command-line application.

**Important:** Despite the repository name, the current implementation retrieves AQI data from an external API. It does not train a machine learning model or forecast future air quality.

## 2. Project Highlights

- Developed a Python-based Air Quality Index checker.
- Integrated the OpenWeatherMap Air Pollution API.
- Retrieved air quality information using geographical coordinates.
- Extracted eight pollutant measurements from API responses.
- Displayed pollutant concentrations in the terminal.
- Retrieved AQI values using the API response.
- Interpreted AQI values using a five-level classification system.
- Displayed the current execution date and time.
- Used Python dictionaries for AQI category mapping.
- Implemented basic API response validation.
- Created a simple command-line interface for displaying environmental information.

## 3. Project Objectives

- Retrieve air pollution information for a geographical location.
- Understand how external APIs provide environmental data.
- Learn how to send HTTP requests using Python.
- Extract useful information from JSON responses.
- Display pollutant concentrations in a readable format.
- Interpret AQI values using understandable categories.
- Practice Python functions, dictionaries, loops, and conditional validation.
- Understand the fundamentals of environmental data monitoring.

## 4. Features and Functionality

### 4.1 Air Quality Data Retrieval

Fetches air pollution information from the OpenWeatherMap API using latitude and longitude.

### 4.2 Geographical Coordinate-Based Lookup

Uses geographical coordinates to identify the location for which air quality information is requested.

The current script contains a fixed example location:

- Latitude: 16.9947
- Longitude: 79.9750
- Example location: Miryalaguda, Telangana

### 4.3 Pollutant Concentration Display

Retrieves and displays the following eight pollutants:

| Pollutant | Description |
|---|---|
| CO | Carbon Monoxide |
| NO | Nitric Oxide |
| NO2 | Nitrogen Dioxide |
| O3 | Ozone |
| SO2 | Sulfur Dioxide |
| PM2.5 | Fine Particulate Matter |
| PM10 | Coarse Particulate Matter |
| NH3 | Ammonia |

### 4.4 Air Quality Index Classification

Retrieves the AQI value provided by the API and interprets it using five categories.

| AQI Value | Category | Interpretation |
|---|---|---|
| 1 | Good | 😀 |
| 2 | Fair | 🙂 |
| 3 | Moderate | 😐 |
| 4 | Poor | 😷 |
| 5 | Very Poor | ☠️ |

### 4.5 Date and Time Display

Uses Python's datetime module to display the date and time when the application executes.

### 4.6 Error Validation

Checks whether the API response contains the expected `list` field. If the expected data is missing, the application raises a `ValueError`.

### 4.7 Command-Line Output

Displays the location coordinates, execution timestamp, pollutant concentrations, and AQI category directly in the terminal.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| Requests | Sending HTTP requests to the API |
| Datetime | Retrieving and formatting execution date and time |
| OpenWeatherMap API | Providing air pollution information |
| JSON | Representing and transferring API response data |
| Dictionaries | Mapping AQI values to descriptions |
| Command Line | Displaying application results |

## 6. Programming Language and Libraries

### 6.1 Python

Python is a high-level programming language used for scripting, automation, data processing, and application development.

**Why it is used:**
- Simple and readable syntax.
- Supports external API integration.
- Provides built-in data structures.
- Offers libraries for HTTP communication and data processing.

**Application:** The complete AQI checker is implemented in Python.

### 6.2 Requests Library

Requests is a Python library used to send HTTP requests and communicate with web services.

**Why it is used:** It simplifies communication with external APIs.

**Example:**

```python
import requests

response = requests.get(api_url)
data = response.json()
```

**Application:** The project uses `requests.get()` to retrieve air pollution information from OpenWeatherMap.

### 6.3 Datetime Module

The datetime module is part of Python's standard library and provides date and time functionality.

**Example:**

```python
from datetime import datetime

current_time = datetime.now()

print(current_time.strftime("%Y-%m-%d %H:%M:%S"))
```

**Application:** The project displays the date and time when the AQI information is retrieved.

### 6.4 JSON

JSON (JavaScript Object Notation) is a lightweight data format used for exchanging information between applications.

**Why it is used:** APIs commonly return structured JSON responses.

**Application:** The project converts the HTTP response into Python data using `response.json()` and extracts pollutant and AQI information.

## 7. Techniques Used

### 7.1 API Integration

**Definition:** API integration is the process of connecting an application to an external service to retrieve or exchange information.

**Why it is used:** It allows an application to access information without independently collecting and maintaining the entire dataset.

**Implementation:** The project connects to the OpenWeatherMap Air Pollution API to retrieve air quality information.

### 7.2 HTTP Request Handling

**Definition:** HTTP request handling involves sending requests to a server and processing the server's response.

**Why it is used:** It enables communication between the Python application and the external API.

**Implementation:** The project uses the HTTP GET method through `requests.get()`.

### 7.3 Coordinate-Based Data Retrieval

**Definition:** This technique uses latitude and longitude to identify a geographical location.

**Why it is used:** Air pollution information can be retrieved for a specific geographical area.

**Implementation:** The application passes latitude and longitude as query parameters in the API URL.

### 7.4 JSON Parsing

**Definition:** JSON parsing is the process of converting JSON-formatted data into a structure that a programming language can process.

**Why it is used:** It allows the application to access individual values from the API response.

**Implementation:** The project uses `response.json()` to convert the API response into Python dictionaries and lists.

### 7.5 Data Extraction

**Definition:** Data extraction involves retrieving specific information from a larger dataset or structured response.

**Why it is used:** The API returns multiple fields, but the application needs only pollutant concentrations and AQI information.

**Implementation:** The project extracts:
- Pollutant information from `entry["components"]`.
- AQI information from `entry["main"]["aqi"]`.

### 7.6 Dictionary-Based Classification

**Definition:** Dictionary-based classification maps specific keys to corresponding values.

**Why it is used:** It provides a simple way to translate numerical AQI values into readable categories.

**Implementation:** A Python dictionary maps AQI values from 1 to 5 to their respective descriptions.

### 7.7 Data Formatting

**Definition:** Data formatting organizes raw values into a readable output format.

**Why it is used:** It makes the retrieved information easier to understand.

**Implementation:** The application uses formatted strings, uppercase pollutant labels, and emoji-based AQI descriptions.

## 8. Methods Used

### 8.1 HTTP GET Method

The GET method is an HTTP method used to request information from a server.

**Example:**

```python
response = requests.get(url)
```

**Purpose:** To retrieve air pollution information from the OpenWeatherMap API.

### 8.2 JSON Response Conversion

The `json()` method converts a JSON HTTP response into Python data structures.

**Example:**

```python
data = response.json()
```

**Purpose:** To make the API response accessible for further processing.

### 8.3 Dictionary Access Method

Python dictionaries allow values to be accessed using their keys.

**Example:**

```python
pollution = entry["components"]
aqi_level = entry["main"]["aqi"]
```

**Purpose:** To extract pollutant measurements and the AQI value.

### 8.4 Dictionary Mapping Method

A dictionary stores AQI levels and their corresponding descriptions.

**Example:**

```python
categories = {
    1: "Good",
    2: "Fair",
    3: "Moderate",
    4: "Poor",
    5: "Very Poor"
}
```

**Purpose:** To convert numerical AQI values into understandable categories.

### 8.5 Dictionary get() Method

The `get()` method retrieves a dictionary value using a key and can return a default value when the key is missing.

**Example:**

```python
category = categories.get(aqi_level, "Unknown")
```

**Purpose:** To return the appropriate AQI description or `"Unknown"` for an unsupported value.

### 8.6 Dictionary items() Method

The `items()` method returns key-value pairs from a dictionary.

**Example:**

```python
for pollutant, value in pollution.items():
    print(pollutant.upper(), value)
```

**Purpose:** To iterate through and display all pollutant measurements.

### 8.7 String Formatting

Python f-strings allow variables and expressions to be inserted into strings.

**Example:**

```python
print(f"Latitude: {lat}, Longitude: {lon}")
```

**Purpose:** To present coordinates and pollutant values in a readable format.

### 8.8 Date Formatting Method

The `strftime()` method converts date and time values into a specified string format.

**Example:**

```python
datetime.now().strftime("%Y-%m-%d %H:%M:%S")
```

**Purpose:** To display the application's execution timestamp.

### 8.9 Main Function Execution

The `main()` function organizes the primary execution steps of the application.

**Example:**

```python
if __name__ == "__main__":
    main()
```

**Purpose:** To ensure that the main application workflow runs when the Python file is executed directly.

## 9. Algorithms Used

This project does not implement a machine learning algorithm or a statistical forecasting algorithm.

It uses straightforward programming logic for retrieving and interpreting AQI information.

### 9.1 Rule-Based AQI Category Mapping

**Definition:** Rule-based mapping assigns a predefined category to a value based on an established mapping.

**Implementation:**

| AQI Value | Output |
|---|---|
| 1 | Good |
| 2 | Fair |
| 3 | Moderate |
| 4 | Poor |
| 5 | Very Poor |

**Purpose:** To convert the AQI value received from the API into a human-readable category.

**Important:** The application does not calculate AQI from pollutant concentrations. It uses the AQI value already supplied by OpenWeatherMap.

## 10. Key Concepts Explained

### 10.1 Air Quality Index (AQI)

The Air Quality Index is an indicator used to communicate the quality of air and associated pollution levels.

**Application:** The project displays the AQI value returned by OpenWeatherMap on its 1–5 scale.

### 10.2 Air Pollutants

Air pollutants are substances present in the atmosphere that can affect environmental and human health.

**Application:** The application displays concentrations of CO, NO, NO2, O3, SO2, PM2.5, PM10, and NH3.

### 10.3 API (Application Programming Interface)

An API allows different software applications to communicate and exchange information.

**Application:** OpenWeatherMap provides the air pollution data consumed by the Python application.

### 10.4 HTTP Protocol

HTTP is a communication protocol used to transfer information between clients and servers.

**Application:** The Python application sends an HTTP GET request to the OpenWeatherMap endpoint.

### 10.5 Latitude and Longitude

Latitude and longitude are geographical coordinates used to identify positions on Earth.

- Latitude identifies a position north or south of the Equator.
- Longitude identifies a position east or west of the Prime Meridian.

**Application:** Both values are supplied to the API to retrieve location-specific air pollution information.

### 10.6 JSON Data Structure

JSON represents structured information using objects, arrays, and key-value pairs.

**Application:** The API response is converted into Python dictionaries and lists for data extraction.

### 10.7 Python Dictionaries

A dictionary stores data in key-value pairs.

**Application:** Dictionaries are used to access pollutant measurements and map AQI levels to descriptions.

### 10.8 Exception Handling and Validation

Validation checks whether required information exists before processing it.

**Application:** The project checks whether the API response contains the `list` field and raises a `ValueError` if it is missing.

**Limitation:** The current implementation does not include comprehensive handling for network errors, HTTP status errors, timeouts, or malformed JSON.

### 10.9 Command-Line Interface (CLI)

A CLI is a text-based interface through which users interact with an application.

**Application:** The project displays the AQI information directly in the terminal.

## 11. Implementation Workflow

```text
Start Application
       |
       v
Define Latitude and Longitude
       |
       v
Construct API URL
       |
       v
Send HTTP GET Request
       |
       v
Receive API Response
       |
       v
Convert Response into JSON
       |
       v
Validate Response
       |
       v
Extract Pollutant Data
       |
       v
Extract AQI Value
       |
       v
Interpret AQI Category
       |
       v
Get Current Date and Time
       |
       v
Display Results
       |
       v
End Application
```

### Step-by-Step Explanation

1. **Application Initialization:** Import the required Python libraries.
2. **Location Definition:** Define latitude and longitude coordinates.
3. **API URL Construction:** Build the OpenWeatherMap API request URL.
4. **HTTP Request:** Send a GET request using the Requests library.
5. **Response Retrieval:** Receive the API response from the server.
6. **JSON Conversion:** Convert the response into Python data structures.
7. **Response Validation:** Check whether the expected response data is available.
8. **Data Extraction:** Extract pollutant concentrations and AQI values.
9. **AQI Interpretation:** Map the numerical AQI value to its category.
10. **Timestamp Generation:** Retrieve the current date and time.
11. **Output Display:** Print location, pollutants, and AQI information.

## 12. Project Architecture and Structure

The repository contains an `AQI` folder with the Python implementation and a root README file.

```text
Predicting-air-quality-index/
│
├── AQI/
│   └── air.py
│
└── README.md
```

### Main Python File

**`air.py`**

Contains:
- Required library imports.
- API key configuration.
- `get_air_quality()` function.
- `interpret_aqi()` function.
- `main()` function.
- Application execution entry point.

### Function Descriptions

| Function | Responsibility |
|---|---|
| `get_air_quality(lat, lon)` | Fetches pollutant and AQI data from the API |
| `interpret_aqi(aqi_level)` | Maps the AQI value to a readable category |
| `main()` | Runs the application workflow and displays results |

## 13. Installation and Execution

### Prerequisites

- Python 3.x
- pip
- Visual Studio Code or another Python editor
- Internet connection
- OpenWeatherMap API account and API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/Predicting-air-quality-index.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Predicting-air-quality-index
```

### Step 3: Navigate to the AQI Directory

```bash
cd AQI
```

### Step 4: Install Required Library

```bash
pip install requests
```

### Step 5: Configure the API Key

Create an OpenWeatherMap API key and configure it securely using an environment variable rather than hardcoding it in the source file.

For Windows PowerShell:

```powershell
$env:OPENWEATHER_API_KEY="your_api_key"
```

For macOS/Linux:

```bash
export OPENWEATHER_API_KEY="your_api_key"
```

Update the Python code to read the environment variable:

```python
import os

API_KEY = os.getenv("OPENWEATHER_API_KEY")

if not API_KEY:
    raise ValueError("OpenWeatherMap API key is not configured.")
```

### Step 6: Run the Application

```bash
python air.py
```

The application retrieves information for the coordinates defined in the script and displays the results in the terminal.

## 14. Sample Output

The following is an illustrative output format based on the repository documentation:

```text
Location: Lat 16.9947, Lon 79.975
Time: 2025-09-29 15:42:43

Pollutant Concentrations:

CO      : 99.5
NO      : 0.18
NO2     : 2.49
O3      : 35.74
SO2     : 1.24
PM2_5   : 1.61
PM10    : 1.85
NH3     : 0.37

Air Quality Index (1–5): 1 - Good
```

*Values and timestamp are illustrative repository examples, not current live readings.*

## 15. Learning Outcomes

Through this project, the following skills and concepts can be developed:

- Understanding Python programming fundamentals.
- Working with external APIs.
- Sending HTTP GET requests.
- Using the Requests library.
- Parsing JSON responses.
- Extracting structured data.
- Working with Python dictionaries.
- Applying dictionary mapping techniques.
- Understanding latitude and longitude.
- Retrieving environmental data.
- Formatting dates and timestamps.
- Implementing basic response validation.
- Organizing Python applications using functions.
- Displaying data through a command-line interface.

## 16. Future Enhancements

The following improvements could make the application more useful:

- Allow users to enter latitude and longitude dynamically.
- Add city-name-based location search.
- Add comprehensive API error handling.
- Implement request timeouts and HTTP status validation.
- Store historical air quality readings.
- Display pollutant trends over time.
- Add charts using Matplotlib or Plotly.
- Develop a Streamlit or Flask-based user interface.
- Add location-based AQI comparisons.
- Use secure environment variables for API credentials.
- Use HTTPS for API communication.
- Add automated testing for data retrieval and AQI interpretation.
- Extend the application to support multiple data sources.

## 17. Conclusion

The Predicting Air Quality Index project demonstrates how Python can be used to retrieve and interpret environmental information through an external API.

By combining API integration, HTTP request handling, JSON parsing, data extraction, dictionary mapping, and date-time formatting, the application provides a simple way to access pollutant concentrations and understand AQI categories.

The project provides practical experience in Python scripting, external API communication, structured data processing, and environmental monitoring.

---

**Repository:** https://github.com/Bhuvaneshwari244/Predicting-air-quality-index

**Programming Language:** Python

**Libraries:** Requests | Datetime

**API:** OpenWeatherMap Air Pollution API

**Techniques:** API Integration | HTTP Requests | JSON Parsing | Data Extraction | Coordinate-Based Retrieval

**Methods:** GET Request | Response Handling | Dictionary Mapping | Data Formatting | Validation

**Domain:** Environmental Data Analysis | Air Quality Monitoring
