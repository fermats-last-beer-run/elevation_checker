<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Device Geolocation Data</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f4f4f9;
            color: #333;
        }
        .container {
            max-width: 600px;
            margin: 0 auto;
            background: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        h1 {
            font-size: 1.5rem;
            text-align: center;
        }
        button {
            display: block;
            width: 100%;
            padding: 15px;
            font-size: 1.1rem;
            color: #fff;
            background-color: #007bff;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-bottom: 20px;
        }
        button:active {
            background-color: #0056b3;
        }
        .data-group {
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 1px solid #eee;
        }
        .data-group:last-child {
            border-bottom: none;
        }
        .label {
            font-weight: bold;
            color: #555;
            display: block;
            margin-bottom: 5px;
        }
        .value {
            font-size: 1.2rem;
            color: #000;
        }
        .error {
            color: #dc3545;
            font-weight: bold;
            text-align: center;
            margin-bottom: 15px;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Location & Elevation Data</h1>
    <button id="startBtn">Start Tracking</button>
    <div id="errorMsg" class="error"></div>
    
    <div class="data-group">
        <span class="label">Latitude & Longitude</span>
        <span class="value" id="latlon">Waiting...</span>
    </div>
    <div class="data-group">
        <span class="label">Elevation (Altitude)</span>
        <span class="value" id="altitude">Waiting...</span>
    </div>
    <div class="data-group">
        <span class="label">Position Accuracy</span>
        <span class="value" id="accuracy">Waiting...</span>
    </div>
    <div class="data-group">
        <span class="label">Altitude Accuracy</span>
        <span class="value" id="altAccuracy">Waiting...</span>
    </div>
    <div class="data-group">
        <span class="label">Heading</span>
        <span class="value" id="heading">Waiting...</span>
    </div>
    <div class="data-group">
        <span class="label">Speed</span>
        <span class="value" id="speed">Waiting...</span>
    </div>
</div>

<script>
    const startBtn = document.getElementById('startBtn');
    const errorMsg = document.getElementById('errorMsg');
    
    let watchId = null;

    // Helper function to handle null values gracefully
    function formatValue(value, unit) {
        return value !== null && value !== undefined ? `${value.toFixed(2)} ${unit}` : "Not Available";
    }

    startBtn.addEventListener('click', () => {
        // Check if the browser supports geolocation
        if (!("geolocation" in navigator)) {
            errorMsg.textContent = "Geolocation is not supported by your browser.";
            return;
        }

        // Toggle tracking on and off
        if (watchId !== null) {
            navigator.geolocation.clearWatch(watchId);
            startBtn.textContent = "Start Tracking";
            watchId = null;
            return;
        }

        startBtn.textContent = "Stop Tracking";
        errorMsg.textContent = "";

        // Request high accuracy to force GPS usage, which is required for altitude
        const options = {
            enableHighAccuracy: true, 
            timeout: 15000,
            maximumAge: 0
        };

        watchId = navigator.geolocation.watchPosition(
            (position) => {
                const coords = position.coords;

                document.getElementById('latlon').textContent = `${coords.latitude.toFixed(6)}°, ${coords.longitude.toFixed(6)}°`;
                document.getElementById('altitude').textContent = formatValue(coords.altitude, "meters");
                document.getElementById('accuracy').textContent = formatValue(coords.accuracy, "meters");
                document.getElementById('altAccuracy').textContent = formatValue(coords.altitudeAccuracy, "meters");
                document.getElementById('heading').textContent = formatValue(coords.heading, "degrees");
                document.getElementById('speed').textContent = formatValue(coords.speed, "m/s");
            },
            (error) => {
                console.warn(`ERROR(${error.code}): ${error.message}`);
                switch(error.code) {
                    case error.PERMISSION_DENIED:
                        errorMsg.textContent = "User denied the request for Geolocation.";
                        break;
                    case error.POSITION_UNAVAILABLE:
                        errorMsg.textContent = "Location information is unavailable.";
                        break;
                    case error.TIMEOUT:
                        errorMsg.textContent = "The request to get user location timed out.";
                        break;
                    default:
                        errorMsg.textContent = "An unknown error occurred.";
                        break;
                }
                
                // Stop tracking automatically on error
                navigator.geolocation.clearWatch(watchId);
                startBtn.textContent = "Start Tracking";
                watchId = null;
            },
            options
        );
    });
</script>

</body>
</html>
