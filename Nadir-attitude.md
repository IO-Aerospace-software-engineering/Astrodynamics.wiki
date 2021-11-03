## Get and use orientation of nadir attitude

```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create OrbitalParameters, Integrator and Propagator
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));

IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Time::TDB("2021-01-01T13:01:00")));

// Create engine
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Prepare engines list with only spacecraft to use them in Nadir attitude below
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
auto engine1 = s.GetEngine("sn1");
engines.push_back(*engine1);

// Create Nadir attitude, link them to the propagator and activate
auto attitudeHoldDuration = IO::SDK::Time::TimeSpan(10s);
IO::SDK::Maneuvers::Attitudes::NadirAttitude nadir(engines, prop, attitudeHoldDuration);
prop.SetStandbyManeuver(&nadir);

prop.Propagate();

// Get orientation and others data
auto orientation = s.GetOrientation(IO::SDK::Time::TDB("2021-01-01T13:00:00"), attitudeHoldDuration, IO::SDK::Frames::InertialFrames::GetICRF());

auto nadirDeltaV = nadir.GetDeltaV();
double nadirDeltaVMagnitude = nadirDeltaV.Magnitude();

auto orientationFrame = orientation.GetFrame(); // IO::SDK::Frames::InertialFrames::GetICRF()
auto newVector = s.Front.Rotate(orientation.GetQuaternion());

auto sOrientationsCoverageWindow = s.GetOrientationsCoverageWindow();
auto sOrientationsCoverageWindowStartDate = sOrientationsCoverageWindow.GetStartDate();
auto sOrientationsCoverageWindowEndDate = sOrientationsCoverageWindow.GetEndDate();
auto sOrientationsCoverageWindowLengthSeconds = sOrientationsCoverageWindow.GetLength().GetSeconds();
```

## Get and use minimum epoch orientation of nadir attitude
```C++
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); // Earth NAIF ID Codes is 399

// Create OrbitalParameters, Integrator and Propagator
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));

IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Time::TDB("2021-01-01T13:01:00")));

// Create engine
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Prepare engines list with only spacecraft to use them in Nadir attitude below
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
auto engine1 = s.GetEngine("sn1");
engines.push_back(*engine1);

// Create Nadir attitude with a minimumEpoch parameter, link them to the propagator and activate
auto attitudeHoldDuration = IO::SDK::Time::TimeSpan(10s);
auto minimumEpoch = IO::SDK::Time::TDB("2021-01-01T13:00:10");
IO::SDK::Maneuvers::Attitudes::NadirAttitude nadir(engines, prop, minimumEpoch, attitudeHoldDuration);
prop.SetStandbyManeuver(&nadir);

prop.Propagate();

// Get orientation and others data
auto orientation = s.GetOrientation(minimumEpoch, attitudeHoldDuration, IO::SDK::Frames::InertialFrames::GetICRF());

auto nadirDeltaV = nadir.GetDeltaV();
double nadirDeltaVMagnitude = nadirDeltaV.Magnitude();

auto orientationFrame = orientation.GetFrame(); // IO::SDK::Frames::InertialFrames::GetICRF();
auto newVector = s.Front.Rotate(orientation.GetQuaternion());

auto sOrientationsCoverageWindow = s.GetOrientationsCoverageWindow();
auto sOrientationsCoverageWindowStartDate = sOrientationsCoverageWindow.GetStartDate();
auto sOrientationsCoverageWindowEndDate = sOrientationsCoverageWindow.GetEndDate();
auto sOrientationsCoverageWindowLengthSeconds = sOrientationsCoverageWindow.GetLength().GetSeconds();
```