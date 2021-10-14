# Engine

## Build engine and get its informations
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");

std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

auto eng = s.GetEngine("sn1");

std::string engineName = eng->GetName().c_str();
std::string engineSerialNumber = eng->GetSerialNumber().c_str();
double engineISP = eng->GetISP();
double engineFuelFlow = eng->GetFuelFlow();
double engineThrust =  eng->GetThrust();
double engineRemainingDeltaV = eng->GetRemainingDeltaV();
IO::SDK::Math::Vector3D enginePosition = eng->GetPosition();
IO::SDK::OrbitalParameters::StateOrientation engineOrientation = eng->GetOrientation();
double engineOrientationX = engineOrientation.GetX();
```

## Compute delta V
```C++
double isp = 300.0;
double initialMass = 3000.0;
double finalMass = 2000.0;

double deltaV = IO::SDK::Body::Spacecraft::Engine::ComputeDeltaV(isp, initialMass, finalMass);
```

## Compute delta T
```C++
double isp = 300.0;
double initialMass = 3000.0;
double fuelFlow = 100;
double deltaV = 1192.876320728679;

IO::SDK::Time::TimeSpan deltaT = IO::SDK::Body::Spacecraft::Engine::ComputeDeltaT(isp, initialMass, fuelFlow, deltaV);
```

## Compute delta M
```C++
double isp = 300.0;
double initialMass = 3000.0;
double deltaV = 1192.876320728679;

double deltaM = IO::SDK::Body::Spacecraft::Engine::ComputeDeltaM(isp, initialMass, deltaV);
```