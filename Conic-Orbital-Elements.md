## Initialization and get informations
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create ConicOrbitalElements
IO::SDK::OrbitalParameters::ConicOrbitalElements conic(earth, 7000000.0, 0.5, 2.0, 3.0, 1.0, 1.57, IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Get informations
auto conicCenterOfMotion = conic.GetCenterOfMotion().get(); // earth.get()
auto conicPerifocalDistance = conic.GetPerifocalDistance();
auto conicEccentricity = conic.GetEccentricity();
auto conicInclination = conic.GetInclination();
auto conicRightAscendingNodeLongitude = conic.GetRightAscendingNodeLongitude());
auto conicPeriapsisArgument = conic.GetPeriapsisArgument());
auto conicMeanAnomaly = conic.GetMeanAnomaly());
auto conicEccentricAnomaly = conic.GetEccentricAnomaly(IO::SDK::Time::TDB(100.0s)));
auto conicTrueAnomal = conic.GetTrueAnomaly());
auto conicSemiMajorAxis = conic.GetSemiMajorAxis());
auto conicEpoch = conic.GetEpoch().GetSecondsFromJ2000().count());
auto conicPeriod = conic.GetPeriod().GetSeconds().count());

// Create ConicOrbitalElements from array
double elts[11]{6794349.7510811854, 1.353139738203394E-03, 5.171921958517460E+01, 3.257605322534260E+01, 1.062574316262159E+02, 4.541224977546975E+01, 663724800.00001490, 3.986004418e14, 4.552280986634524E+01, 6.800803544958167E+06, 5581.5051305524184};
IO::SDK::OrbitalParameters::ConicOrbitalElements conicFromArray(earth, elts, IO::SDK::Frames::InertialFrames::GetICRF());
```

## Get mean anomaly
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create ConicOrbitalElements
IO::SDK::OrbitalParameters::ConicOrbitalElements conic(earth, 7136635.417, 0.0, 0.0, 0.0, 0.0, 0.0, IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto conicMeanAnomaly = conic.GetMeanAnomaly(IO::SDK::Time::TDB(3100.0s));
auto conicMeanMotion = conic.GetMeanMotion();
```


