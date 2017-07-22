<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <meta charset="utf-8">
    <title>Temperature/Humidity measurement</title>
    <style>
      /* Always set the map height explicitly to define the size of the div
       * element that contains the map. */
      #map {
        height: 100%;
      }
      /* Optional: Makes the sample page fill the window. */
      html, body {
        height: 100%;
        margin: 0;
        padding: 0;
      }
    </style>
    <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBeX4OMruGPYSDn94L7G8y7zORvZ6xr30U"></script>
	<script src="http://dweet.io/client/dweet.io.min.js"></script>
    <script>
		function initialize() {
			var stuttgart = { lat: 48.775351, lng: 9.178089 }; //48.775351, 9.178089 Stuttgart
			var home = { lat: 48.747955, lng: 9.118836 }; //48.747955, 9.118836
			var burgenland = { lat: 48.812469, lng: 9.164989 }; //48.812469, 9.164989
			var map = new google.maps.Map(document.getElementById('map'), {
				zoom: 13,
				center: stuttgart
			});
			dweetio.get_latest_dweet_for("1907ac6b-6a37-40b3-afa8-e6bcf12348c0", function(err, dweet){
			var dweet = dweet[0]; // Dweet is always an array of 1
			// Add a marker at the center of the map.
			addMarker(home, map, dweet.content.temperature, dweet.content.humidity);
			});
			
			dweetio.get_latest_dweet_for("6f6ce443-341d-473a-b75f-eca547f87728", function(err, dweet){
			var dweet = dweet[0]; // Dweet is always an array of 1
			// Add a marker at the center of the map.
			addMarker(burgenland, map, dweet.content.temperature, dweet.content.humidity);
			});
		}

      // Adds a marker to the map.
      function addMarker(location, map, temp, humidity) {
        // Add the marker at the clicked location, and add the next-available label
        // from the array of alphabetical characters.
        var marker = new google.maps.Marker({
          position: location,
          label: temp.toString() + " C / " + humidity.toString() + "%" ,
          map: map
        });
      }
	  google.maps.event.addDomListener(window, 'load', initialize);
    </script>
  </head>
  <body>
    <div id="map"></div>
  </body>
</html>