Some examples of main features based on unit tests

## Time
* [Convert to TDB from UTC](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L10)

* [Convert to TDB from local](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L23)

* [Convert to UTC from local](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L28)

* [Convert to UTC from TDB](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L35)

* [Seconds elapsed from J2000](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L46)

* [Create datetime from seconds elapsed from J2000](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L54)

* [Display formatted datetime](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L62)


* [Convert from Julian date](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L106)

* [Convert to Julian date](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Time/DateTimeTest.cs#L92)

## Orbital parameters
### State vector
* [Create](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/StateVectorTests.cs#L20)

* [To Keplerian](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/StateVectorTests.cs#L349)

* [To equatorial](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/StateVectorTests.cs#L359)

* [To equinoctial](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/EquinoctialElementsTests.cs#L34)

* [Convert to given frame](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/StateVectorTests.cs#L272)

### Keplerian elements
* [Create](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/KeplerianElementsTests.cs#L19)

* [To state vector](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/KeplerianElementsTests.cs#L84)

* [To equatorial](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/StateVectorTests.cs#L359)

* [To equinoctial](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/EquinoctialElementsTests.cs#L34)


### Equinoctial elements
* [Create](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/EquinoctialElementsTests.cs#L19)

* [To state vector](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/KeplerianElementsTests.cs#L84)

* [To equatorial](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/StateVectorTests.cs#L359)

* [To equinoctial](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/OrbitalParameters/EquinoctialElementsTests.cs#L34)

## Coordinates
### Equatorial

* [Create](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/EquatorialTests.cs#L21)

* [Create from state vector](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/EquatorialTests.cs#L30)

### Planetodetic

* [Create](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/PlanetodeticTests.cs#L16)


* [Convert to planetocentric](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/PlanetodeticTests.cs#L25)

### Planetocentric
* [Create](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/PlanetocentricTests.cs#L17)

* [Convert to cartesian](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/PlanetocentricTests.cs#L26)

* [Convert to planetodetic](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/PlanetocentricTests.cs#L234)

* [Get radius](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Coordinates/PlanetocentricTests.cs#L43)

## Surface site
* [Create site](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L87)

* [Horizontal coordinate to given body](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L39)

* [Get ephemeris to given body](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L107)

* [Angular separation to given bodies](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L147)

* [Find time windows on distance constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L159)

* [Find time windows on occultation constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L159)

* [Find time windows on coordinate constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L189)

* [Find time windows on illumination constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/SiteTests.cs#L206)

## Launch site
* [Create launch site](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/LaunchSiteTests.cs#L15)

* [Allowed azimuth](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Surface/LaunchSiteTests.cs#L27)

* [Finds launch windows](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/LaunchTests.cs#L49)

* [Finds launch windows by day](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/LaunchTests.cs#L108)

## Celestial body (Sun, planets, satellites, asteroids)
* [Create celestial body with default orbital parameters (Epoch J2000, Ecliptic frame)](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L54)

* [Create celestial body with given frame and epoch](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L38)

* [Find time windows on occultation constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L77)

* [Find time windows on distance constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L92)

* [Find time windows on coordinate constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L106)

* [Find angular size from distance](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L121)

* [Get ephemeris](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L163)

* [Get Angular separation](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L183)

## Star
* **Same celestial bodies functionalities**
* [Get equatorial coordinates at given epoch](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/StarTests.cs#L42)

* [Get declination sigma](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/StarTests.cs#L59)

* [Get right ascension sigma](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/StarTests.cs#L68)

## Spacecraft
### Configure
* [Create and configure spacecraft](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/SpacecraftTests.cs#L22)

* [Add and configure fuel tank](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/SpacecraftTests.cs#L129)

* [Add and configure engine](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/SpacecraftTests.cs#L111)

* [Add and configure payload](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/SpacecraftTests.cs#L157)

* [Add and configure instrument](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/SpacecraftTests.cs#L172)

* [Link spacecrafts](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/SpacecraftTests.cs#L236)

* [Update initial orbital paramters](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/SpacecraftTests.cs#L284)

### Evaluate constraints
* [Find time windows on occultation constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L77)

* [Find time windows on distance constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L92)

* [Find time windows on coordinate constraint](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Body/CelestialBodyTests.cs#L106)

### Maneuvers
* [Apogee height changing maneuver from given radius](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/ApogeeHeightManeuverTests.cs#L21)

* [Apogee height changing maneuver from given orbit](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/ApogeeHeightManeuverTests.cs#L35)

* [Apsidal alignment maneuver](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/ApsidalAlignmentManeuevrTests.cs#L19)

* [Combined maneuver from given perigee radius and inclination](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/CombinedManeuverTest.cs#L21)

* [Combined maneuver from given orbit](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/CombinedManeuverTest.cs#L36)

* [Perigee height changing maneuver from given perigee radius](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/PerigeeHeightManeuverTests.cs#L20)

* [Perigee height changing maneuver from given orbit](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/PerigeeHeightManeuverTests.cs#L34)

* [Phasing maneuver](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/PhasingManeuverTests.cs#L19)

* [Plane alignment](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/PlaneAlignmentManeuverTests.cs#L19)

### Attitudes
* [Instrument pointing toward object](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/InstrumentPointingAttitudeTests.cs#L23)

* [Prograde attitude](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/ProgradeAttitudeTests.cs#L22)

* [Retrograde attitude](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/RetorgradeAttitudeTests.cs#L22)

* [Zenithattitude](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Maneuvers/ZenithAttitudeTests.cs#L21)

* [Nadir](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/APITest.cs#L555)

## Scenario and simulation
* [Create and propagate scenario](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Mission/ScenarioTests.cs#L58)

* [Export to Cosmographia](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/Cosmographia/ExporterTests.cs#L46)

## PDS Archive
* [Generate PDS archive from object](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/PDS/MissionInformation/MissionInformationTests.cs#L41)

* [Generate object from PDS archive](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/PDS/MissionInformation/MissionInformationTests.cs#L41)

* [Validate PDS archive](https://github.com/IO-Aerospace-software-engineering/Astrodynamics.Net/blob/main/IO.Astrodynamics.Tests/PDS/MissionInformation/MissionInformationTests.cs#L19)

