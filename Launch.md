## Initialization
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
```

## Get informations
```C++
double intertialAscendingAzimuthLaunch = launch.GetInertialAscendingAzimuthLaunch() * IO::SDK::Constants::RAD_DEG;
double inertianlDescendingAzimuthLaunch = launch.GetInertialDescendingAzimuthLaunch() * IO::SDK::Constants::RAD_DEG;
double inertialInsertionVelocity = launch.GetInertialInsertionVelocity();
double nonInertialAscendingAzimuth = launch.GetNonInertialAscendingAzimuthLaunch() * IO::SDK::Constants::RAD_DEG;
double nonInertialDescendingAzimuth = launch.GetNonInertialDescendingAzimuthLaunch() * IO::SDK::Constants::RAD_DEG;
double nonInertialInsertionVelocity= launch.GetNonInertialInsertionVelocity();
```

## Get launch windows
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

// Create LaunchSite
auto ls = std::make_shared<IO::SDK::Sites::LaunchSite>(1, "S1", IO::SDK::Coordinates::Geodetic(-81.0 * IO::SDK::Constants::DEG_RAD, 28.5 * IO::SDK::Constants::DEG_RAD, 0.0), earth);

// Create OrbitalParameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(ls->GetStateVector(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::Time::TDB("2021-06-02T00:00:00")));

// Create SpaceCraft with orbitalParams
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Create TLE array (Two-Line element array)
std::string tle[3] = {"ISS (ZARYA)", "1 25544U 98067A   21153.20885672  .00000635  00000-0  19731-4 0  9999", "2 25544  51.6454  56.8104 0003459  55.0598  93.6040 15.48940796286274"};

// Create targetOrbit and launch
auto recoverySite = ls;
bool launchByDay = false;
auto targetOrbit = std::make_shared<IO::SDK::OrbitalParameters::TLE>(earth, tle);
IO::SDK::Maneuvers::Launch launch(ls, recoverySite, launchByDay, *targetOrbit);

// Get all launch windows
auto windows = launch.GetLaunchWindows(IO::SDK::Time::Window<IO::SDK::Time::UTC>(IO::SDK::Time::UTC("2021-06-02T00:00:00"), IO::SDK::Time::UTC("2021-06-03T00:00:00")));

// Get informations
int windowsSize = windows.size(); // 2 if launchByDay = false, 1 if launchByDay = true (in launch constructor above)

std::string firstWindowStartDate = windows[0].GetWindow().GetStartDate().ToString().c_str();
int firstWindowId = windows[0].GetLaunchSite()->GetId();

double firstWindowInertialAzimuth = windows[0].GetInertialAzimuth() * IO::SDK::Constants::RAD_DEG;
double firstWindowNonInertialAzimuth = windows[0].GetNonInertialAzimuth() * IO::SDK::Constants::RAD_DEG;

double firstWindowInertialInsertionVelocity = windows[0].GetInertialInsertionVelocity();
double firstWindowNonInertialInsertionVelocity = windows[0].GetNonInertialInsertionVelocity();
```

## Get south (launch site) launch windows
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

// Create LaunchSite
auto ls = std::make_shared<IO::SDK::Sites::LaunchSite>(1, "S1", IO::SDK::Coordinates::Geodetic(-104.0 * IO::SDK::Constants::DEG_RAD, -41.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth);

// Create OrbitalParameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(ls->GetStateVector(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::Time::TDB("2021-06-02T00:00:00")));

// Create SpaceCraft with orbitalParams
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Create TLE array (Two-Line element array)
std::string tle[3] = {"ISS (ZARYA)", "1 25544U 98067A   21153.20885672  .00000635  00000-0  19731-4 0  9999", "2 25544  51.6454  56.8104 0003459  55.0598  93.6040 15.48940796286274"};

// Create targetOrbit and launch
auto targetOrbit = std::make_shared<IO::SDK::OrbitalParameters::TLE>(earth, tle);
IO::SDK::Maneuvers::Launch launch(ls, ls, false, *targetOrbit);

// Get all launch windows
auto windows = launch.GetLaunchWindows(IO::SDK::Time::Window<IO::SDK::Time::UTC>(IO::SDK::Time::UTC("2021-06-02T00:00:00"), IO::SDK::Time::UTC("2021-06-03T00:00:00")));

// Get informations
int windowsSize = windows.size(); // 2 if launchByDay = false, 1 if launchByDay = true (in launch constructor above)

std::string firstWindowStartDate = windows[0].GetWindow().GetStartDate().ToString().c_str();
int firstWindowId = windows[0].GetLaunchSite()->GetId();

double firstWindowInertialAzimuth = windows[0].GetInertialAzimuth() * IO::SDK::Constants::RAD_DEG;
double firstWindowNonInertialAzimuth = windows[0].GetNonInertialAzimuth() * IO::SDK::Constants::RAD_DEG;

double firstWindowInertialInsertionVelocity = windows[0].GetInertialInsertionVelocity();
double firstWindowNonInertialInsertionVelocity = windows[0].GetNonInertialInsertionVelocity();
```