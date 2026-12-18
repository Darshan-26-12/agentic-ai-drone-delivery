
# 🚁 Medicine Delivery by Drone using Agentic AI

An intelligent medicine delivery planning system built using n8n and Google Gemini. The system evaluates delivery requests, monitors live weather conditions, selects suitable drones, validates delivery plans and obtains human approval for high-risk deliveries.

## 🎯 Project Objective

To demonstrate how Agentic AI can automate medicine delivery planning while considering environmental conditions, drone availability and operational safety.

## ✨ Key Features

- Automated medicine delivery request ingestion
- Location validation using guardrails
- Real-time weather monitoring
- Weather-based delivery rejection
- Intelligent drone selection
- ReAct reasoning and tool usage
- Critic-based safety validation
- Reflection and plan correction
- Short-term memory
- Human-in-the-loop approval through Telegram

## 🛠️ Technologies Used

- n8n
- Google Gemini
- WeatherAPI
- Telegram Bot API
- JavaScript
- JSON
- Hoppscotch
- Webhooks

## 🧠 Agentic AI Architecture

| Component | Responsibility |
|---|---|
| Webhook | Receives medicine delivery requests |
| Location Guardrail | Validates delivery locations |
| Weather API | Fetches current weather conditions |
| Weather Safety Check | Evaluates weather suitability |
| ReAct Planner | Selects a suitable drone |
| Safety Critic | Reviews the delivery plan |
| Reflection Agent | Corrects rejected plans |
| Simple Memory | Maintains previous interaction context |
| Human Approval | Requests approval for high-risk deliveries |

## 🌦️ Weather Safety Rules

The prototype evaluates the following conditions:

- Wind speed: Maximum 20 km/h
- Wind gust: Maximum 25 km/h
- Rainfall: 0 mm
- Visibility: Minimum 5 km
- Weather data freshness: Maximum 30 minutes
- Weather condition: Clear, sunny or permitted cloudy conditions

If any condition fails, the delivery is postponed.

## ⚙️ Workflow

Webhook → Location Guardrail → Live Weather → Weather Safety Check → Drone Selection → Safety Critic → Reflection (if required) → Human Approval (if required) → Final Delivery Decision

## 📍 Demonstration Locations

- Village A: Tiruchirappalli
- Village B: Thanjavur

## 📊 Observed Test Result

The system successfully retrieved live weather information for Tiruchirappalli.

- Temperature: 30.9°C
- Wind speed: 13 km/h
- Wind gust: 22.5 km/h
- Weather condition: Patchy rain nearby
- Final decision: Delivery Postponed

The weather guardrail prevented further delivery planning because the reported weather condition was unsuitable.

## 🚀 Installation and Setup

1. Download the `DroneDelivery_GitHub.json` file.
2. Import the workflow into n8n.
3. Configure Google Gemini credentials.
4. Configure WeatherAPI credentials.
5. Configure Telegram bot credentials and approval Chat ID.
6. Execute the workflow.
7. Send a POST request using Hoppscotch.
8. Review the final delivery decision.

## 🔮 Future Enhancements

- Real-time GPS tracking
- Integration with physical drones
- Route optimization
- Weather forecasting along flight routes
- Persistent delivery history
- Emergency medicine prioritization
- Automated alternative delivery planning

## ⚠️ Disclaimer

This project is an educational simulation. Drone specifications and weather safety thresholds are demonstration values. The workflow does not control or dispatch physical drones.

## 👨‍💻 Developer

**Darshan R**
Computer Science and Business Systems
Saranathan College of Engineering

## 💡 Project Purpose

Developed to demonstrate practical applications of Agentic AI, workflow automation, real-time API integration and human-in-the-loop decision-making.

## 📸 Project Screenshots

### 1. 🚁 Complete n8n Workflow

![Workflow](screenshots/workflow.png)

### 2. 🌤️ Live Weather API Integration

![Live Weather](screenshots/live-weather.png)

### 3. 🛑 Weather Safety Rejection

![Weather Rejection](screenshots/weather-rejection.png)
