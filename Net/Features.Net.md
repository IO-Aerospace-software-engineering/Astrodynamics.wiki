
This framework provides the following features :

* Work with [JPL Spice kernels](https://naif.jpl.nasa.gov/naif/data.html) and stars
* Export simulation to [Cosmographia](https://naif.jpl.nasa.gov/naif/cosmographia.html)
* PDS Archive management
  * Generate archive from object
  * Generate object from archive
  * Validate archive from Xml schemas
* Spacecraft propagator
  * Geopotentials model (Earth built-in)
  * Simplified atmospheric model (Earth and Mars built-in)
  * Solar radiation pressure
  * N-body perturbation
  * Impulsive maneuvers
  * Fuel balance
* Small body propagator
  * Geopotentials model (Earth only)
  * Simplified atmospheric model (Earth and Mars only)
  * Solar radiation pressure
  * N-body perturbation
* Compute and convert orbital parameters
  * Find orbital parameters from observations 
  * State vector
  * Two lines elements
  * Equinoctial
  * Keplerian elements
* Compute and convert coordinates system
  * Equatorial
  * Horizontal
  * Planetodetic
  * Planetographic
* Frame transformation
  * ICRF / J2000
  * Ecliptic J2000
  * Ecliptic B1950
  * True equator mean equinox
  * Galactic
  * B1950
  * FK4
  * Body fixed frames and ITRF93 (High accuracy earth fixed frame)
* Configure spacecraft
  * Clock
  * Fuel tank
  * Engines
  * Instrument
* Impulse maneuvers :
  * Apogee height
  * Perigee height
  * Plane alignment
  * Combined maneuver
  * Apsidal alignment
  * Phasing
* Attitudes
  * Instrument pointing toward an object
  * Nadir
  * Zenith
  * Prograde
  * Retrograde
  * Zenith
* Surface site on any celestial body
* Evaluate launch opportunities
* Use or convert different time referential (Calendar, Julian, seconds from J2000, TDB, UTC, GPS, TDT, Local)
* Get celestial body information based on Naif kernels
* Find time windows based on distance constraints from spacecraft, celestial body or ground site
* Find time windows based on occultation constraints from spacecraft, celestial body or ground site
* Find time windows based on coordinate constraints from spacecraft, celestial body or ground site
* Find time windows based on illumination constraints from ground site.
* Find time windows when an object is in instrument field of view.
* Manipulate kernel files
* Math tools
  * Vector
  * Matrix
  * Plane
  * Quaternion
  * Lagrange interpolation
  * Legendre polynomials
  * Jacobian
  * SLERP & LERP
* Use the Framework through CLI (Command line interface)
  * Propagate small body and visualize it with Cosmographia
  * Sub observer point
  * Angular separation
  * Orientation
  * Orbital parameters converter
  * Frame converter
  * Time converter
  * Celestial body information
  * Find time windows from coordinate constraint
  * Find time windows from distance constraint
  * Find time windows from occultation constraint
  * Find time windows from field of view constraint
  * Find time windows from illumination constraint
