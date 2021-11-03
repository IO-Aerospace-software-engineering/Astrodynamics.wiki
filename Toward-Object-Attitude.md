## Get and use orientation of TowardObjectAttitude
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth); // Moon NAIF ID Codes is 301, earth parameter is the center of motion for moon

// Create OrbitalParameters, Integrator and Propagator
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));

IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Time::TDB("2021-01-01T13:01:00")));

// Create engine
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Prepare engines list with only spacecraft to use them in TowardObjectAttitude below
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
auto engine1 = s.GetEngine("sn1");
engines.push_back(*engine1);

// Create TowardObjectAttitude, link them to the propagator and activate
auto attitudeHoldDuration = IO::SDK::Time::TimeSpan(10s);
auto targetBody = *moon;
IO::SDK::Maneuvers::Attitudes::TowardObjectAttitude toward(engines, attitudeHoldDuration , targetBody);
prop.SetStandbyManeuver(&toward);

prop.Propagate();

// Get orientation and others data
auto orientation = s.GetOrientation(IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Time::TimeSpan(10s), IO::SDK::Frames::InertialFrames::GetICRF());

auto towardDeltaV = toward.GetDeltaV();
double towardDeltaVMagnitude = towardDeltaV.Magnitude();

auto orientationFrame = orientation.GetFrame(); // IO::SDK::Frames::InertialFrames::GetICRF()
auto newVector = s.Front.Rotate(orientation.GetQuaternion());
```

## Get orientation not before epoch
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth); // Moon NAIF ID Codes is 301, earth parameter is the center of motion for moon

// Create OrbitalParameters, Integrator and Propagator
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));

IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Time::TDB("2021-01-01T13:01:00")));

// Create engine
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Prepare engines list with only spacecraft to use them in TowardObjectAttitude below
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
auto engine1 = s.GetEngine("sn1");
engines.push_back(*engine1);

// Create TowardObjectAttitude, link them to the propagator and activate
IO::SDK::Maneuvers::Attitudes::TowardObjectAttitude toward(engines, prop,IO::SDK::Time::TDB("2021-01-01T13:00:10"),IO::SDK::Time::TimeSpan(10s), *moon);
prop.SetStandbyManeuver(&toward);

prop.Propagate();

/*
auto orientationFrame = orientation.GetFrame(); // IO::SDK::Frames::InertialFrames::GetICRF()
auto newVector = s.Front.Rotate(orientation.GetQuaternion());
*/

// Get orientation and others data
auto orientation = s.GetOrientation(IO::SDK::Time::TDB("2021-01-01T13:00:10"), IO::SDK::Time::TimeSpan(10s), IO::SDK::Frames::InertialFrames::GetICRF());

auto towardDeltaV = toward.GetDeltaV();
double towardDeltaVMagnitude = towardDeltaV.Magnitude();

auto orientationFrame = orientation.GetFrame(); // IO::SDK::Frames::InertialFrames::GetICRF()
auto newVector = s.Front.Rotate(orientation.GetQuaternion());

auto sOrientationsCoverageWindow = s.GetOrientationsCoverageWindow();
auto sOrientationsCoverageWindowStartDate = sOrientationsCoverageWindow.GetStartDate();
auto sOrientationsCoverageWindowEndDate = sOrientationsCoverageWindow.GetEndDate();
auto sOrientationsCoverageWindowLengthSeconds = sOrientationsCoverageWindow.GetLength().GetSeconds();
```