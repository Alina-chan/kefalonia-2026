# Kefalonia, September 2026

A small single-file trip planner for six nights on Kefalonia (villa in Mazarakata, Sep 6-12).

Open `index.html`, pick a day, set the wind, and the map colours the beaches from calm to choppy.
The wind logic uses each bay's orientation against the wind direction (the NW Maestro is the typical
September wind). Coordinates and drive times are real (OpenStreetMap + road routing from the house).

No build step, no dependencies. Live wind loads from Open-Meteo once the trip is inside the 16-day
forecast window.
