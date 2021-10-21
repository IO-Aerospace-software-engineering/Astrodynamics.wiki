## Get launch window informations
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
auto ls = std::make_shared<IO::SDK::Sites::LaunchSite>(1, "S1", IO::SDK::Coordinates::Geodetic(81.0 * IO::SDK::Constants::DEG_RAD, 28.5 * IO::SDK::Constants::DEG_RAD, 0.0), earth);

IO::SDK::Maneuvers::LaunchWindow lw(ls, IO::SDK::Time::Window<IO::SDK::Time::UTC>(IO::SDK::Time::UTC(10.0s), IO::SDK::Time::UTC(20.0s)), 1.0, 2.0, 3.0, 4.0);

auto lwLaunchSite = lw.GetLaunchSite();
int lwLaunchSiteId = lwLaunchSite->GetId();
auto lwWindow = lw.GetWindow();
double lwInertialAzimuth = lw.GetInertialAzimuth();
double lwNonInertialAzimuth = lw.GetNonInertialAzimuth();
double lwInertialInsertionVelocity = lw.GetInertialInsertionVelocity();
double lwNonInertialInsertionVelocity = lw.GetNonInertialInsertionVelocity();
```