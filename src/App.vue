<template>
  <div id="app" :class="typeof weather.main != 'undefined' && weather.main.temp > 16 ? 'warm' : ''">
    <main>
      <!-- Search Box -->
      <div class="search-box">
        <input 
          type="text" 
          class="search-bar" 
          placeholder="Enter city name..." 
          v-model="query"
        />
     <button class="search-btn" v-on:click="fetchWeather">Search</button>

      </div>

      
      <div v-if="error" class="error-msg">{{ error }}</div>

      <div class="weather-wrap" v-if="typeof weather.main != 'undefined' && !error">
        <div class="location-box">
          <div class="location">{{ weather.name }}, {{ weather.sys.country }}</div>
          <div class="date">{{ dateBuilder() }}</div>
        </div>

        <div class="weather-box">
          <div class="temp">{{ Math.round(weather.main.temp) }}°C</div>
          <div class="weather">{{ weather.weather[0].main }}</div>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      apiKey: "e936f580bf9ad1ef29de944259619cef",
      url_base: "https://api.openweathermap.org/data/2.5/",
      query: "",
      weather: {},
      error: "" // new error state
    };
  },
  methods: {
    fetchWeather() {
      if (this.query.trim() !== "") {
        fetch(`${this.url_base}weather?q=${this.query}&units=metric&APPID=${this.apiKey}`)
          .then(res => res.json())
          .then(this.setResults)
          .catch(() => {
            this.error = "Something went wrong. Try again!";
          });
      }
    },
    setResults(results) {
      if (results.cod === "404") {
        this.error = "City not found. Please try again!";
        this.weather = {};
      } else {
        this.weather = results;
        this.error = "";
      }
      this.query = ""; // clear input
    },
    dateBuilder() {
      let d = new Date();
      let months = [
        "January", "February", "March", "April", "May", "June",
        "July", "August", "September", "October", "November", "December"
      ];
      let days = [
        "Sunday", "Monday", "Tuesday", "Wednesday",
        "Thursday", "Friday", "Saturday"
      ];
      let day = days[d.getDay()];
      let date = d.getDate();
      let month = months[d.getMonth()];
      let year = d.getFullYear();
      return `${day} ${date} ${month} ${year}`;
    }
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Montserrat", sans-serif;
}

#app {
  background-image: url("@/assets/cold.jpeg"); 
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  image-rendering: crisp-edges;
  image-rendering: -webkit-optimize-contrast;
  transition: 0.4s;
}

#app.warm {
  background-image: url("@/assets/warm.webp"); 
}

main {
  min-height: 100vh;
  padding: 25px;
  background-color: rgba(0, 0, 0, 0.3);
}

/* Search Box */
.search-box {
  width: 100%;
  margin-bottom: 30px;
  display: flex;
  gap: 10px;
}

.search-box .search-bar {
  flex: 1;
  padding: 15px;

  color: #313131;
  font-size: 20px;

  appearance: none;
  border: none;
  outline: none;
  background: none;

  box-shadow: 0px 0px 8px rgba(0, 0, 0, 0.25);
  background-color: rgba(255, 255, 255, 0.5);

  border-radius: 0px 16px 0px 16px;
  transition: 0.4s;
}

.search-box .search-bar:focus {
  box-shadow: 0px 0px 16px rgba(0, 0, 0, 0.25);
  background-color: rgba(255, 255, 255, 0.25);
  border-radius: 16px 0px 16px 0px;
}

/* Search Button */
.search-btn {
  padding: 15px 20px;
  font-size: 18px;
  border: none;
  border-radius: 8px;
  background: white;
  color: black;
  cursor: pointer;
  transition: 0.3s;
}

.search-btn:hover {
  background: #0056b3;
}

/* Error Message */
.error-msg {
  color: #ff4d4d;
  font-size: 20px;
  text-align: center;
  margin-bottom: 20px;
  font-weight: bold;
}

/* Location + Date */
.location-box {
  text-align: center;
  margin-bottom: 20px;
}

.location-box .location {
  color: #fff;
  font-size: 36px;
  font-weight: 700;
  text-shadow: 2px 4px rgba(0, 0, 0, 0.25);
}

.location-box .date {
  color: #fff;
  font-size: 32px;
  font-weight: 500;
  text-shadow: 1px 3px rgba(0, 0, 0, 0.25);
}

.location-box .date-small {
  color: #fff;
  font-size: 20px;
  font-weight: 300;
  font-style: italic;
  text-shadow: 1px 2px rgba(0, 0, 0, 0.25);
}

/* Weather */
.weather-box {
  text-align: center;
}

.weather-box .temp {
  display: inline-block;
  padding: 10px 25px;
  color: #fff;
  font-size: 102px;
  font-weight: 900;

  text-shadow: 3px 6px rgba(0, 0, 0, 0.25);
  background-color: rgba(255, 255, 255, 0.25);
  border-radius: 16px;
  margin: 30px 0px;
  box-shadow: 3px 6px rgba(0, 0, 0, 0.25);
}

.weather-box .weather {
  color: #fff;
  font-size: 48px;
  font-weight: 700;
  text-shadow: 2px 4px rgba(0, 0, 0, 0.25);
}
</style>
