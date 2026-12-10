# <!DOCTYPE html>
<html lang="si">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Delivery Route Planner</title>

    <link
        rel="stylesheet"
        href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
    >

    <style>
        html, body {
            height: 100%;
            margin: 0;
        }

        #map {
            height: 100%;
            width: 100%;
        }

        #status {
            position: fixed;
            top: 10px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 1000;
            background: white;
            padding: 10px 15px;
            border-radius: 6px;
            box-shadow: 0 2px 10px rgba(0,0,0,.25);
        }
    </style>
</head>
<body>
    <div id="status">GPS පරීක්ෂා කරමින්...</div>
    <div id="map"></div>

    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <script>
        const map = L.map("map").setView([7.8731, 80.7718], 8);

        L.tileLayer(
            "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
            {
                maxZoom: 19,
                attribution: "&copy; OpenStreetMap contributors"
            }
        ).addTo(map);

        let start = null;
        let routeLayer = null;

        const status = document.getElementById("status");

        map.locate({
            setView: true,
            maxZoom: 14,
            watch: false,
            enableHighAccuracy: true
        });

        map.on("locationfound", function (event) {
            start = event.latlng;

            L.circleMarker(start, {
                radius: 8,
                color: "#ffffff",
                fillColor: "#007bff",
                fillOpacity: 1,
                weight: 2
            }).addTo(map).bindPopup("ඔබගේ Location");

            status.textContent =
                "සිතියම මත ගමනාන්තයක් Click කරන්න";
        });

        map.on("locationerror", function () {
            status.textContent =
                "GPS Location ලබාගත නොහැකි විය";
        });

        map.on("click", async function (event) {
            if (!start) {
                alert("GPS Location තවම ලබාගත නොහැක");
                return;
            }

            const destination = event.latlng;

            if (routeLayer) {
                map.removeLayer(routeLayer);
            }

            status.textContent = "මාර්ගය සොයමින්...";

            try {
                const response = await fetch("/.netlify/functions/route", {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify({
                        start: [start.lng, start.lat],
                        end: [destination.lng, destination.lat]
                    })
                });

                if (!response.ok) {
                    throw new Error("Route request failed");
                }

                const data = await response.json();

                const coordinates =
                    data.features[0].geometry.coordinates;

                const leafletCoordinates = coordinates.map(
                    point => [point[1], point[0]]
                );

                routeLayer = L.polyline(
                    leafletCoordinates,
                    {
                        color: "#28a745",
                        weight: 7,
                        opacity: 0.9
                    }
                ).addTo(map);

                map.fitBounds(routeLayer.getBounds());

                const summary =
                    data.features[0].properties.summary;

                const distanceKm =
                    (summary.distance / 1000).toFixed(2);

                const timeMinutes =
                    Math.round(summary.duration / 60);

                status.textContent =
                    `දුර: ${distanceKm} km | කාලය: විනාඩි ${timeMinutes}`;

            } catch (error) {
                console.error(error);
                status.textContent =
                    "මාර්ගය සොයාගත නොහැකි විය";
            }
        });
    </script>
</body>
</html>.html
