## Phasing duration
```C++
auto n = 7.2922E-05;
auto phasingDuration = IO::SDK::Maneuvers::PhasingDuration(3, n, 15 * IO::SDK::Constants::PI / 180.0);
double phasingDurationInSeconds = phasingDuration.GetSeconds().count();
```

## Semi major axis
```C++
auto a = IO::SDK::Maneuvers::PhasingSemiMajorAxis(3.986004418E14, IO::SDK::Time::TimeSpan(87359.805954023512s));
```

## Check if can execute
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create two OrbitalParameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::ConicOrbitalElements>(earth, 6800000.0, 0.5, 0.0, 0.0, 0.0, 0.0, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams2 = std::make_unique<IO::SDK::OrbitalParameters::ConicOrbitalElements>(earth, 6800000.0, 0.5, 0.0, 0.0, 30.0 * IO::SDK::Constants::DEG_RAD, 0.0, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Create SpaceCraft
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams1)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Create Integrator and Propagator
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

// Prepare engines list with only spacecraft to use them in PhasingManeuverbelow
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
auto engine1 = s.GetEngine("sn1");
engines.push_back(*engine1);

// Create PhasingManeuver 
IO::SDK::Maneuvers::PhasingManeuver maneuver(engines, prop, 3, orbitalParams2.get());

// Check if can execute
maneuver.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(1.0 * IO::SDK::Constants::DEG_RAD));
```

## Try execute
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create two OrbitalParameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::EquinoctialElements>(earth, 42164000.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, -IO::SDK::Constants::PI2, IO::SDK::Constants::PI2, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams2 = std::make_unique<IO::SDK::OrbitalParameters::EquinoctialElements>(earth, 42164000.0, 0.0, 0.0, 0.0, 0.0, 345.0 * IO::SDK::Constants::DEG_RAD, 0.0, 0.0, -IO::SDK::Constants::PI2, IO::SDK::Constants::PI2, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Create SpaceCraft
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams1)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Create Integrator and Propagator
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

// Prepare engines list with only spacecraft to use them in PhasingManeuverbelow
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
auto engine1 = s.GetEngine("sn1");
engines.push_back(*engine1);

// Create PhasingManeuver 
IO::SDK::Maneuvers::PhasingManeuver maneuver(engines, prop, 3, orbitalParams2.get());

// Add state vector into propagator
prop.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(-10.0s), IO::SDK::Frames::InertialFrames::GetICRF()));

// Try execute maneuver (should perform the maneuver)
auto res = maneuver.TryExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(0.0001));
```