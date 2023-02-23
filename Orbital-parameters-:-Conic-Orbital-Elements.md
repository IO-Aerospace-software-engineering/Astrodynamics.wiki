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
auto conicTrueAnomaly = conic.GetTrueAnomaly());
auto conicSemiMajorAxis = conic.GetSemiMajorAxis());
auto conicEpoch = conic.GetEpoch().GetSecondsFromJ2000().count());
auto conicPeriod = conic.GetPeriod().GetSeconds().count());

bool isElliptical = conic.IsElliptical();
bool isHyperbolic = conic.IsHyperbolic();
bool isParabolic = conic.IsParabolic();

// Create ConicOrbitalElements from array
double elts[11]{6794349.7510811854, 1.353139738203394E-03, 5.171921958517460E+01, 3.257605322534260E+01, 1.062574316262159E+02, 4.541224977546975E+01, 663724800.00001490, 3.986004418e14, 4.552280986634524E+01, 6.800803544958167E+06, 5581.5051305524184};
IO::SDK::OrbitalParameters::ConicOrbitalElements conicFromArray(earth, elts, IO::SDK::Frames::InertialFrames::GetICRF());
```
## Get time to mean anomaly
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create ConicOrbitalElements
IO::SDK::OrbitalParameters::ConicOrbitalElements conic(earth, 7000000.0, 0.5, 2.0, 3.0, 4.0, 0.0, IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Get time to mean anomaly
IO::SDK::Time::TDB epoch = conic.GetTimeToMeanAnomaly(IO::SDK::Constants::PI2); // to 90
```

## Get time to true anomaly
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create ConicOrbitalElements
IO::SDK::OrbitalParameters::ConicOrbitalElements conic(earth, 7000000.0, 0.5, 2.0, 3.0, 4.0, 0.0, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Get time to true anomaly
IO::SDK::Time::TDB epoch = conic.GetTimeToTrueAnomaly(IO::SDK::Constants::PI); // to 180
```

## Get state vector
```C++
// ISS
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

double a = 6.800803544958167E+06;
IO::SDK::Time::TimeSpan ts(std::chrono::duration<double>(IO::SDK::Constants::_2PI * std::sqrt((a * a * a) / earth->GetMu())));

double perifocDist = std::sqrt(std::pow(-6.116559469556896E+06, 2) + std::pow(-1.546174698676721E+06, 2) + std::pow(2.521950157430313E+06, 2));

IO::SDK::OrbitalParameters::ConicOrbitalElements conic(
	earth,
	perifocDist, //6794349.7510811854,
	1.353139738203394E-03,
	5.171921958517460E+01 * IO::SDK::Constants::DEG_RAD,
	3.257605322534260E+01 * IO::SDK::Constants::DEG_RAD,
	1.062574316262159E+02 * IO::SDK::Constants::DEG_RAD,
	4.541224977546975E+01 * IO::SDK::Constants::DEG_RAD,
	IO::SDK::Time::TDB(663724800.00001490s), IO::SDK::Frames::InertialFrames::GetICRF()); //"2021-01-12T11:58:50.816" UTC

// Get state vector
IO::SDK::OrbitalParameters::StateVector sv = conic.GetStateVector(IO::SDK::Time::TDB(663724800.00001490s));
```

## Get mean motion
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create ConicOrbitalElements from array
double elts[11]{6794349.7510811854, 1.353139738203394E-03, 5.171921958517460E+01, 3.257605322534260E+01, 1.062574316262159E+02, 4.541224977546975E+01, 663724800.00001490, 3.986004418e14, 4.552280986634524E+01, 6.800803544958167E+06, 5581.5051305524184};
IO::SDK::OrbitalParameters::ConicOrbitalElements conicFromArray(earth, elts, IO::SDK::Frames::InertialFrames::GetICRF());

auto conicMeanMotion = conicFromArray.GetMeanMotion();
```

## Get specific orbital energy
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create ConicOrbitalElements from array
double elts[11]{6794349.7510811854, 1.353139738203394E-03, 5.171921958517460E+01, 3.257605322534260E+01, 1.062574316262159E+02, 4.541224977546975E+01, 663724800.00001490, 3.986004418e14, 4.552280986634524E+01, 6.800803544958167E+06, 5581.5051305524184};
IO::SDK::OrbitalParameters::ConicOrbitalElements conicFromArray(earth, elts, IO::SDK::Frames::InertialFrames::GetICRF());

auto conicSpecificOrbitalEnergy = conicFromArray.GetSpecificOrbitalEnergy(); // ISS energy
```

## Get specific angular momentum
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create ConicOrbitalElements from array
double elts[11]{6794349.7510811854, 1.353139738203394E-03, 5.171921958517460E+01, 3.257605322534260E+01, 1.062574316262159E+02, 4.541224977546975E+01, 663724800.00001490, 3.986004418e14, 4.552280986634524E+01, 6.800803544958167E+06, 5581.5051305524184};
IO::SDK::OrbitalParameters::ConicOrbitalElements conicFromArray(earth, elts, IO::SDK::Frames::InertialFrames::GetICRF());

auto conicSpecificAngularMomentum = conicFromArray.GetSpecificAngularMomentum();
auto conicSpecificAngularMomentumMagnitude = conicSpecificAngularMomentum.Magnitude();
```