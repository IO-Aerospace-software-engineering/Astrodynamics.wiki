## Initialization and get informations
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

// Get informations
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
auto eqCenterOfMotion = eq.GetCenterOfMotion().get(); // earth.get()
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

// Get informations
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
auto eqCenterOfMotion = eq.GetCenterOfMotion().get()); // earth.get()
double eqEccentricity = eq.GetEccentricity();
double eqInclination = eq.GetInclination();
double eqPeriapsisArgument = eq.GetPeriapsisArgument();
double eqMeanAnomaly = eq.GetMeanAnomaly();
```

