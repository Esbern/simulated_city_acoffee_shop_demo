# simulated-city-template

This is a template repository.

Get started by reading [docs/setup.md](docs/setup.md).
See [docs/overview.md](docs/overview.md) for an overview of the base module content.

## Weather-Aware Multi-Agent System

This repository demonstrates a **smart city simulation** with weather-responsive agents, real-time visualization, and MQTT-based coordination. Get started by reading [docs/weather_demo.md](docs/weather_demo.md).

### The Simulation: Copenhagen Weather & Pedestrians

The demo simulates a series of people walking randomly around Copenhagen City Hall. When a weather controller publishes rain events, all pedestrians immediately find the nearest coffee shop and run for shelter. When the rain clears, they resume their walk. The map visualizer reflects the environment in real-time (light/dark theme).

#### 1. The Trigger (Who/What is moving?)
**Agents:** Multiple pedestrians walking randomly around City Hall  
**Surroundings:** Weather system that cycles between sunny (20s) and rain (10s)  
*Example: Alice walks randomly. A rain event is published. Alice immediately stops and seeks shelter.*

#### 2. The Observer (What does the city see?)
**Sensors:** MQTT message topics capturing:
- Location updates from each pedestrian (published 1/sec)
- Weather state changes (broadcast by weather controller)
- Available cafes and shelters (published by map viewer)

*Example: The system observes "persons/alice/location", "weather/status", and "cafes/locations"*

#### 3. The Control Center (The Logic)
**Decision engine:** Each pedestrian subscribes to weather and cafe locations, then:
- If sunny: execute random walk algorithm
- If rain detected: state machine triggers, calculates distance to nearest cafe, generates waypoints
- Destination reached: resume random walk on sunny transition

*Example: Alice receives rain message → finds nearest cafe at 320m away → plans 10 waypoints → navigates autonomously*

#### 4. The Response (What happens next?)
**Controllers:**
- Pedestrians publish position updates (persons/{name}/location)
- Map viewer receives all location updates and weather changes
- Map visualizer updates markers and toggles basemap (light ↔ dark) based on weather
- Visual feedback: sky color and theme change in real-time

*Example: Sky turns dark, basemap switches to CartoDB DarkMatter, all person markers move toward nearest cafe.*