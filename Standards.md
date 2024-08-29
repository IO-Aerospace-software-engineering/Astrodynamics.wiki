# Standards
## System of units
All inputs and outputs values are expressed in [international system of units](https://en.wikipedia.org/wiki/International_System_of_Units)

## Identifying object

Identifying rules are based on [NAIF ID codes](https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/C/req/naif_ids.html#NAIF%20Object%20ID%20numbers)

### Solar system objects
To simplify usage of the Framework the majority of known solar system objects have been embedded in the software here:
* [Barycenters](https://github.com/IO-Aerospace-software-engineering/Astrodynamics/blob/main/IO.Astrodynamics.Net/IO.Astrodynamics/SolarSystemObjects/Barycenters.cs)
* [Stars](https://github.com/IO-Aerospace-software-engineering/Astrodynamics/blob/main/IO.Astrodynamics.Net/IO.Astrodynamics/SolarSystemObjects/Stars.cs)
* [Planet and moons](https://github.com/IO-Aerospace-software-engineering/Astrodynamics/blob/main/IO.Astrodynamics.Net/IO.Astrodynamics/SolarSystemObjects/PlanetsAndMoons.cs)
* [Comets](https://github.com/IO-Aerospace-software-engineering/Astrodynamics/blob/main/IO.Astrodynamics.Net/IO.Astrodynamics/SolarSystemObjects/Comets.cs)
* [Asteroids](https://github.com/IO-Aerospace-software-engineering/Astrodynamics/blob/main/IO.Astrodynamics.Net/IO.Astrodynamics/SolarSystemObjects/Asteroids.cs)
* [Ground stations](https://github.com/IO-Aerospace-software-engineering/Astrodynamics/blob/main/IO.Astrodynamics.Net/IO.Astrodynamics/SolarSystemObjects/GroundStations.cs)

### Spacecrafts
Spacecraft id must be a **negative number**.  
Don't use spacecraft id already used : https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/C/req/naif_ids.html#Spacecraft