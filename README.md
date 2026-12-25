# Your Place · Data

**Open data about your city on a 3D model**: how steep its streets are, how busy, how its trams and buses
run, what homes cost, what people earn, how many live there, how loud it is, how clean the air and which planes fly over it. Search any place, pick a layer. Free, no account, works on
your phone.

**Open it:** https://yourplace3d.github.io/3dcitydata/

- **Steepness:** roads and paths coloured by how steep they are, anywhere.
- **Traffic (Hamburg):** cars and bikes counted every hour, as red streets that rise with the traffic, live
  from the city's open data.
- **Public transport:** trams, buses, trains and ferries moving through the square as your city's timetable
  (GTFS) has them; find it in the panel or load the file.
- **Homes and Income:** the buildings coloured by rents, home values or incomes per area, from open data
  (Germany's census, CBS for the Netherlands, the US census via Census Reporter) or a file of your own.
- **People:** the buildings coloured by how many people live in their 100 m square: the JRC's estimate
  (GHS-POP) anywhere in one tap, counted by the census in the Netherlands (CBS, one tap) and Germany
  (Zensus 2022, a file you load).
- **Noise:** road traffic noise in five purples from 55 to 75+ dB, with the share of the square at each
  level and the level at the pin: Hamburg's and Berlin's 2022 maps by themselves, anywhere else your
  city's noise map as a file (Shapefile, GeoJSON or CSV).
- **Air:** fine dust (PM2.5) right now from Sensor.Community's citizen sensors, anywhere people run them,
  as clouds drifting with the wind (the German weather service's open data, via Bright Sky); the nearest
  sensors outside a square at its edge, and more further out to go to. In Berlin also NO₂ per street, the
  city's model for 2020 and 2025, against the EU limit. Anywhere, a file of readings: an archive's fine
  dust, or NO₂ per street or at measuring points.
- **Flights:** the planes over the square right now, at any airport, at their real height, from the
  positions they broadcast (adsb.fi, volunteers' receivers); tap one, or one in the panel's list, for its
  airline, type and route. Where no airport
  is in the square, the nearest ones to go to. Type an airport's code (ZRH) in the search box and it opens
  with its planes.
- **Your route:** a GPX or TCX file of a run, ride or race over any layer, with its climbs, height profile
  and replay.

Where a layer knows no data for the place, its panel says where such files come from; other cities'
data is offered only as "Try it elsewhere". Files you load are read in your browser and never uploaded.

Built files only. The source is in [yourplace3d/3d-city](https://github.com/yourplace3d/3d-city/tree/v2)
(branch `v2`), under the MIT licence.

Map data © OpenStreetMap contributors (ODbL), © OpenMapTiles, OpenFreeMap; terrain: Mapzen, AWS
Terrain Tiles; traffic counts: Freie und Hansestadt Hamburg, Behörde für Verkehr und
Mobilitätswende (dl-de/by-2-0); timetable example: Freiburger Verkehrs AG (dl-de/by-2-0); rents:
Zensus 2022 (dl-de/by-2-0); home values and incomes: CBS (CC BY 4.0), U.S. Census Bureau via Census
Reporter; people: GHS-POP R2023A, European Commission, Joint Research Centre (CC BY 4.0), CBS 100 m
squares via PDOK (CC BY 4.0), Zensus 2022 (dl-de/by-2-0); noise in Hamburg: Freie und Hansestadt
Hamburg, Behörde für Umwelt, Klima, Energie und Agrarwirtschaft (dl-de/zero-2-0); noise and NO₂ in
Berlin: Senatsverwaltung für Mobilität, Verkehr, Klimaschutz und Umwelt Berlin, Umweltatlas
(dl-de/zero-2-0); fine dust: Sensor.Community (ODbL 1.0); wind and humidity: Deutscher Wetterdienst, via
Bright Sky; flights: adsb.fi; airports: OurAirports (public domain); routes and
airlines: Virtual Radar Server's standing data (CC0).
