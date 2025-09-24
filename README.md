<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Station Navigation</title>
  <script src="https://cdn.jsdelivr.net/npm/qrcode@1.4.4/build/qrcode.min.js"></script>
  <style>
    body { font-family: Arial, sans-serif; background: linear-gradient(120deg,#e0f7fa,#fff); display:flex; justify-content:center; padding:50px; }
    .container { background:white; padding:30px; border-radius:15px; box-shadow:0 0 20px rgba(0,0,0,0.15); width:400px; text-align:center; }
    input { width:80%; padding:10px; margin-bottom:15px; border-radius:5px; border:1px solid #ccc; }
    button { padding:10px 20px; border:none; border-radius:5px; background:#007bff; color:white; cursor:pointer; transition:0.3s; }
    button:hover { background:#0056b3; }
    .card { background:#f8f8f8; padding:15px; margin-top:15px; border-radius:10px; text-align:left; }
    .qr-container { margin-top:15px; display:flex; justify-content:center; }
    h2 { margin-bottom:10px; color:#007bff; }
    ul { margin-left:20px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>🚉 Smart Station Navigation</h1>
    <input type="text" id="destination" placeholder="Enter Destination (e.g., Platform 3)">
    <br>
    <button onclick="showRoute()">Show Route</button>
    
    <div class="card" id="routeCard" style="display:none;">
      <h2>Route Directions:</h2>
      <ul id="routeList"></ul>
      <div class="qr-container" id="qrCode"></div>
      <p style="text-align:center; color:gray; font-size:0.9em;">Scan QR to open Google Maps on your phone</p>
    </div>

    <div class="card">
      <h2>Live Notifications:</h2>
      <ul>
        <li>Train to City Center arriving in 5 minutes</li>
        <li>Platform 2 temporarily closed for cleaning</li>
        <li>Next express service at 10:15 AM</li>
      </ul>
    </div>
  </div>

  <script>
    function showRoute() {
      const destination = document.getElementById('destination').value.trim();
      if(destination === "") {
        alert("Please enter a destination!");
        return;
      }

      const routeCard = document.getElementById('routeCard');
      const routeList = document.getElementById('routeList');
      const qrContainer = document.getElementById('qrCode');

      // Clear previous data
      routeList.innerHTML = "";
      qrContainer.innerHTML = "";

      // Example route steps (can be customized per station)
      const steps = [
        Start from Entrance A,
        Walk straight for 50 meters,
        Turn right towards escalator,
        Go up to the first floor,
        Follow signs to ${destination}
      ];

      steps.forEach(step => {
        const li = document.createElement('li');
        li.textContent = step;
        routeList.appendChild(li);
      });

      // Generate Google Maps link (you can adjust coordinates dynamically if needed)
      const googleMapsURL = https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(destination)};

      QRCode.toCanvas(qrContainer, googleMapsURL, function (error) {
        if (error) console.error(error);
      });

      routeCard.style.display = "block";
    }
  </script>
</body>
</html>
