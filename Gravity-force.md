## Compute force
```C++
double m1 = 3.986004418e14 / IO::SDK::Constants::G;
double m2 = 10.0;
double distance =  7000000;
IO::SDK::Math::Vector3D u12 = IO::SDK::Math::Vector3D(1, 0, 0);

IO::SDK::Math::Vector3D force = IO::SDK::Integrators::Forces::ComputeForce(m1, m2, distance, u12);
```

## Apply gravity force to body
```C++

IO::SDK::Integrators::Forces::GravityForce gravityForce;

auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");

std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(10000000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 1000.0, 0.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft spc(-12, "spc12", 1000.0, 3000.0, "missGravity", std::move(orbitalParams));

auto force = gravityForce.Apply(spc, *dynamic_cast<IO::SDK::OrbitalParameters::StateVector *>(spc.GetOrbitalParametersAtEpoch().get()));
```

## Apply gravity force to body with satellites
```C++

IO::SDK::Integrators::Forces::GravityForce gravityForce;
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");

auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth);

std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6800000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 8000.0, 0.0), epoch, IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft spc(-12, "spc12", 1000.0, 3000.0, "missGravity", std::move(orbitalParams));

auto force = gravityForce.Apply(spc, *dynamic_cast<IO::SDK::OrbitalParameters::StateVector *>(spc.GetOrbitalParametersAtEpoch().get()));
```