# WeatherApp

WeatherApp is a Spring Boot application that fetches real-time weather data from third-party APIs and displays it in a user-friendly interface.

## Features
- Get real-time weather information for any city.
- Displays temperature, humidity, wind speed, and weather conditions.
- Built with a responsive and clean UI.
- Handles errors gracefully (e.g., invalid city input or API issues).

## Technologies Used
- Java 8
- Spring Boot 2.x
- REST API integration
- JSON parsing
- HTML, CSS, and Thymeleaf (for frontend)
- Maven for dependency management

## Project Structure
- `Controller` – Handles API requests and routing.
- `Service` – Integrates with third-party weather API.
- `Model` – Stores API response objects.
- `Templates` – Frontend HTML pages.
- `application.properties` – Configuration including API keys.

## Getting Started

### Prerequisites
- Java 8
- Maven
- API key from the weather API provider (e.g., OpenWeatherMap)

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/WeatherApp.git
