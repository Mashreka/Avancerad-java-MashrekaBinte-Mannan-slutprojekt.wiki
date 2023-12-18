# Map & Weather Application

## Overview

This project is a Java-based application that combines mapping and weather functionalities using JavaFX. It leverages OpenWeatherMap's API to fetch real-time weather data based on user-provided locations.

## Setup & Run

### Prerequisites

- Java Development Kit (JDK)
- Git

### Steps to Run

1. Clone this repository to your local machine using `git clone`.
2. Open the project in your preferred IDE.
3. Configure the project SDK and dependencies.
4. Run the `MapWeatherApp.java` file to launch the application.

## Project Structure

The project consists of the following main components:

- **MapWeatherApp.java**: JavaFX application entry point.
- **WeatherController.java**: Controller handling weather-related functionalities.
- **WeatherUpdateListener.java**:Interface for receiving weather updates.
- **weather_app.fxml**: FXML file defining the application layout.
- **styles.css**: Cascading Style Sheets for UI design.

## Features

- **Search by Location**: Users can input a location to retrieve weather information.
- **Map Display**: Displays the entered location using Google Maps in a WebView.
- **Real-time Weather Updates**: Fetches current weather data from OpenWeatherMap's API.

## Contributions

Welcome contributions! Here's how you can contribute:

1. Fork the repository.
2. Create a new branch.
3. Implement changes or fixes.
4. Push your changes to your fork.
5. Open a pull request.

## Issues and Enhancements

### Known Issues

- Delay in weather data retrieval due to API response times.

### Future Improvements

- Implement caching for quicker weather data retrieval.
- Enhance UI for better user experience.

