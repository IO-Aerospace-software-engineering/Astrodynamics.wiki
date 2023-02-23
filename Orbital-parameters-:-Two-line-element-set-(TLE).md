## Initialization and get informations
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create TLE
std::string lines[3]{"ISS", "1 25544U 98067A   21020.53488036  .00016717  00000-0  10270-3 0  9054", "2 25544  51.6423 353.0312 0000493 320.8755  39.2360 15.49309423 25703"};
IO::SDK::OrbitalParameters::TLE tle(earth, lines);

auto tleSatelliteName = tle.GetSatelliteName().data();
auto period = tle.GetPeriod().GetSeconds().count();
IO::SDK::Time::TDB tle.Epoch = tle.GetEpoch();

double tleBalisticCoefficient = tle.GetBalisticCoefficient();
double tleSecondDerivativeOfMeanMotion = tle.GetSecondDerivativeOfMeanMotion();
double tleDragTerm = tle.GetDragTerm();
auto tleCenterOfMotion = tle.GetCenterOfMotion(); // earth.get()
double tleEccentricity = tle.GetEccentricity();

double tleInclination = tle.GetInclination();
double tleMeanMotion = tle.GetMeanMotion();
double tlePeriapsisArgument = tle.GetPeriapsisArgument();
double tleRightAscendingNodeLongitude = tle.GetRightAscendingNodeLongitude();
double tleSemiMajorAxis = tle.GetSemiMajorAxis();

IO::SDK::Time::TDB tleTimeToMeanAnomaly = tle.GetTimeToMeanAnomaly(IO::SDK::Constants::PI2);
IO::SDK::Time::TDB tleTimeToTrueAnomaly = tle.GetTimeToTrueAnomaly(IO::SDK::Constants::PI2);

double tleTrueAnomaly = tle.GetTrueAnomaly();
double tleTrueAnomalyAtEpoch = tle.GetTrueAnomaly(IO::SDK::Time::TDB(664419869.13365996s));

double tleMeanAnomaly = tle.GetMeanAnomaly();
double tleMeanAnomalyAtEpoch = tle.GetMeanAnomaly(IO::SDK::Time::TDB(664419869.22117305s));

bool tleIsElliptical = tle.IsElliptical();
bool tleIsParabolic = tle.IsParabolic();
bool tleIsHyperbolic = tle.IsHyperbolic();

// Get state vector
IO::SDK::Time::TDB epoch("2021-01-20T18:50:13.663106");
auto tleStateVector = tle.GetStateVector(epoch);
```