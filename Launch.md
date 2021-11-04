## Inertial ascending azimuth
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

// Create LaunchSite
auto ls = std::make_shared<IO::SDK::Sites::LaunchSite>(1, "S1", IO::SDK::Coordinates::Geodetic(-81.0 * IO::SDK::Constants::DEG_RAD, 28.5 * IO::SDK::Constants::DEG_RAD, 0.0), earth);

// Create OrbitalParameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(ls->GetStateVector(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::Time::TDB("2013-10-14T10:18:00")));

// Create SpaceCraft with orbitalParams
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Create targetOrbit and launch
auto recoverySite = ls;
bool launchByDay = false;
auto targetOrbit = std::make_shared<IO::SDK::OrbitalParameters::ConicOrbitalElements>(earth, 6728137, 0.0, 51.6494 * IO::SDK::Constants::DEG_RAD, 0.0, 0.0, 0.0, IO::SDK::Time::TDB("2013-10-14T10:18:00"), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Maneuvers::Launch launch(ls, recoverySite, launchByDay, *targetOrbit);

double ascendingAzimuthLaunch = launch.GetInertialAscendingAzimuthLaunch() * IO::SDK::Constants::RAD_DEG;
```

## Inertial descending azimuth
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

// Create LaunchSite
auto ls = std::make_shared<IO::SDK::Sites::LaunchSite>(1, "S1", IO::SDK::Coordinates::Geodetic(-81.0 * IO::SDK::Constants::DEG_RAD, 28.5 * IO::SDK::Constants::DEG_RAD, 0.0), earth);

// Create OrbitalParameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(ls->GetStateVector(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::Time::TDB("2013-10-14T10:18:00")));

// Create SpaceCraft with orbitalParams
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Create targetOrbit and launch
auto recoverySite = ls;
bool launchByDay = false;
auto targetOrbit = std::make_shared<IO::SDK::OrbitalParameters::ConicOrbitalElements>(earth, 6728137, 0.0, 51.6494 * IO::SDK::Constants::DEG_RAD, 0.0, 0.0, 0.0, IO::SDK::Time::TDB("2013-10-14T10:18:00"), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Maneuvers::Launch launch(ls, recoverySite, launchByDay , *targetOrbit);

double descendingAzimuthLaunch = launch.GetInertialDescendingAzimuthLaunch() * IO::SDK::Constants::RAD_DEG;
```