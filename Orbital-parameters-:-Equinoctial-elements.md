## Initialization
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Keplerian elements
double p = 1.0e7;
double gm = earth->GetMu();
double ecc = 0.1;
double a = p / (1. - ecc);
double n = sqrt(gm / a) / a;
double argp = 30. * rpd_c();
double node = 15. * rpd_c();
double inc = 10. * rpd_c();
double m0 = 45. * rpd_c();

// Equinoctial elements
double h = ecc * sin(argp + node);
double k = ecc * cos(argp + node);
double p2 = tan(inc / 2.) * sin(node);
double q = tan(inc / 2.) * cos(node);
double L = m0 + argp + node;

// Create EquinoctialElements 
IO::SDK::OrbitalParameters::EquinoctialElements eq(earth, IO::SDK::Time::TDB(120.0s), a, h, k, p2, q, L, 2.0, 3.0, -IO::SDK::Constants::PI2, IO::SDK::Constants::PI2, IO::SDK::Frames::InertialFrames::GetICRF());
```

## Initialization from Keplerian and get informations
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Keplerian elements
double p = 6.780E+06;
double gm = earth->GetMu();
double ecc = 0.5;
double a = p / (1. - ecc);
double n = sqrt(gm / a) / a;
double argp = 30. * rpd_c();
double node = 15. * rpd_c();
double inc = 10. * rpd_c();
double m0 = 45. * rpd_c();

// Equinoctial elements
double h = ecc * sin(argp + node);
double k = ecc * cos(argp + node);
double p2 = tan(inc / 2.) * sin(node);
double q = tan(inc / 2.) * cos(node);
double L = m0 + argp + node;

// Create EquinoctialElements from Keplerian
IO::SDK::OrbitalParameters::EquinoctialElements eq(earth, a, ecc, inc, argp, node, m0, 2.0, 3.0, -IO::SDK::Constants::PI2, IO::SDK::Constants::PI2, IO::SDK::Time::TDB(120.0s), IO::SDK::Frames::InertialFrames::GetICRF());
```

## Get informations (from examples above)
```C++
double eqAscendingNodeLongitudeRate = eq.GetAscendingNodeLongitudeRate();
double eqDeclinationOfPole = eq.GetDeclinationOfPole();
double eqEpoch = eq.GetEpoch().GetSecondsFromJ2000().count();
double eqH = eq.GetH();
double eqK = eq.GetK();
double eqP = eq.GetP();
double eqQ = eq.GetQ();
double eqL = eq.GetL();
double eqMeanAnomalyRate = eq.GetMeanAnomalyRate();
double eqPeriapsisLongitudeRate = eq.GetPeriapsisLongitudeRate();
double eqRightAscensionOfPole = eq.GetRightAscensionOfPole();
double eqSemiMajorAxis = eq.GetSemiMajorAxis();
auto eqCenterOfMotion = eq.GetCenterOfMotion().get();
double eqPeriod = eq.GetPeriod().GetSeconds().count();
auto eqPeriapsisArgument = eq.GetPeriapsisArgument();
double eqEccentricity = eq.GetEccentricity();
double eqInclination = eq.GetInclination();
double eqMeanAnomaly = eq.GetMeanAnomaly();
```

## Get ISS mean anomaly
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Keplerian elements
double ecc = 8.258860265483704E-04;
double a = 6.797371275322830E+06;
double argp = 9.311325640521339E+01 * rpd_c();
double node = 9.542543898089574E+00 * rpd_c();
double inc = 5.167235936552875E+01 * IO::SDK::Constants::DEG_RAD;
double m0 = 2.989409852022806E+02 * rpd_c();
IO::SDK::Time::TDB t0{626417577.764200s};

// Equinoctial elements
double h = ecc * sin(argp + node); // g
double k = ecc * cos(argp + node); // f
double p2 = tan(inc / 2.0) * sin(node); // k
double q = tan(inc / 2.0) * cos(node);	// h
double L = m0 + argp + node;

// Create EquinoctialElements
IO::SDK::OrbitalParameters::EquinoctialElements eq(earth, t0, a, h, k, p2, q, L, 0.0, 0.0, -IO::SDK::Constants::PI2, IO::SDK::Constants::PI2, IO::SDK::Frames::InertialFrames::GetICRF());

auto m0Res = eq.GetMeanAnomaly();
```

## Trajectory type
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Keplerian elements
double ecc = 0.5;
double a = 7136635.456;
double argp = 20.0 * rpd_c();
double node = 45.0 * rpd_c();
double inc = 60.0 * IO::SDK::Constants::DEG_RAD;
double m0 = 10.0 * rpd_c();
IO::SDK::Time::TDB t0{60000000.0s};

// Equinoctial elements
double h = ecc * sin(argp + node); // g
double k = ecc * cos(argp + node); // f
double p2 = tan(inc / 2.0) * sin(node); // k
double q = tan(inc / 2.0) * cos(node); // h
double L = m0 + argp + node;

// Create EquinoctialElements
IO::SDK::OrbitalParameters::EquinoctialElements eq(earth, t0, a, h, k, p2, q, L, 0.0, 0.0, -IO::SDK::Constants::PI2, IO::SDK::Constants::PI2, IO::SDK::Frames::InertialFrames::GetICRF());

bool eqIsElliptical = eq.IsElliptical();
bool eqIsParabolic = eq.IsParabolic();
bool eqIsHyperbolic = eq.IsHyperbolic();
```