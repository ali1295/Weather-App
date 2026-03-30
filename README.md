# 🌦️ Weather App

A simple and modern **Weather App** built using **HTML, CSS, and JavaScript** that fetches real-time weather data using the OpenWeather API.

---

## 📌 Features

- 🔍 Search weather by city name  
- 🌡️ Displays temperature in Celsius  
- ☁️ Shows weather condition (Clouds, Rain, Clear, etc.)  
- 💧 Displays humidity percentage  
- 🌬️ Shows wind speed  
- ❌ Error handling for invalid locations  
- 🎨 Smooth animations and modern UI  

---

## 🛠️ Technologies Used

- HTML5  
- CSS3 (Animations & Glassmorphism UI)  
- JavaScript (Vanilla JS)  
- OpenWeather API  
- Boxicons  

---

## 📂 Project Structure
WeatherApp/
│── index.html
│── style.css
│── script.js
│── images/
│ ├── background.jpg
│ ├── clear.png
│ ├── cloud.png
│ ├── rain.png
│ ├── snow.png
│ ├── mist.png
│ └── 404.png

---

## ⚙️ How It Works

1. User enters a city name  
2. App sends request to OpenWeather API  
3. Receives weather data in JSON format  
4. Displays:
   - Temperature  
   - Weather condition  
   - Humidity  
   - Wind speed  

---

## 🔑 API Integration

This app uses the following API endpoint:
https://api.openweathermap.org/data/2.5/weather?q={city}&units=metric&appid={API_KEY}

> ⚠️ Replace the API key with your own for production use.

---

## 🚀 How to Run

1. Download or clone the repository  
2. Open the project folder  
3. Open `index.html` in your browser  

---

## ⚠️ Known Issues / Fixes

- ❗ Typo in JavaScript:

```js
json.weather[0].descrition

🎨 UI Highlights
Glassmorphism design
Smooth animations
Dynamic weather icons
Clean and modern interface
📌 Future Improvements
📍 Add current location (GPS support)
🌙 Dark/Light mode toggle
📱 Improve mobile responsiveness
⏱️ Add hourly/weekly forecast
🌎 Add multiple city comparison

👨‍💻 Author

Ali

📄 License

This project is free to use for learning purposes.


---

If you want next step, I can help you:
- Make this look 🔥 on GitHub (badges + screenshots)
- Add a live demo (Netlify / GitHub Pages)
- Turn this into a **client-winning portfolio project** 🚀
