
---

# CLI Weather App 🌤️

A simple **Command-Line Interface (CLI) Python app** that fetches and displays current weather conditions for a user-specified city using the **OpenWeather API**.

---

## Features

- Prompts the user to enter a city name
- Fetches real-time weather data from OpenWeather
- Displays:
  - Temperature in Celsius (°C)
  - "Feels like" temperature
  - Weather description (e.g., clear sky, rain)

---

## Prerequisites

- Python 3.7+
- pip

### Python Packages

The project uses the following packages:

- `requests` – to make API calls
- `python-dotenv` – to load API key from `.env` file

You can install dependencies via:

```bash
pip install -r requirements.txt
````

---

## Setup

1. **Clone the repository**:

```bash
git clone https://github.com/your-username/weather-app.git
cd weather-app
```

2. **Create a virtual environment** (optional but recommended):

```bash
python -m venv .venv
# Activate venv
# Windows (PowerShell)
.\.venv\Scripts\Activate
# macOS/Linux
source .venv/bin/activate
```

3. **Install dependencies**:

```bash
pip install -r requirements.txt
```

4. **Create a `.env` file** in the project root and add your OpenWeather API key:

```env
API_KEY=your_openweathermap_api_key
```

---

## Usage

Run the script:

```bash
python weather.py
```

* Enter the name of a city when prompted.
* The app will display the current temperature, "feels like" temperature, and weather description.

Example:

```
Please enter a city name:
Lagos

Current weather for Lagos
The temp is 28.5°C.
Feels like 30.1°C and clear sky.
```

---

## Notes

* The temperature is fetched in **Celsius** (`units=metric`).
* Make sure you have a valid **OpenWeather API key**.

---

## License

This project is open-source under the MIT License.

```


