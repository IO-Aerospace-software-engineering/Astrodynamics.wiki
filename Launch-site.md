## Use azimut ranges on launch site
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);

IO::SDK::Sites::LaunchSite ls{1, "S1", IO::SDK::Coordinates::Geodetic(0.0, 45.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};

auto az = IO::SDK::Coordinates::AzimuthRange(1.0, 2.0);

ls.AddAzimuthLaunchRange(az);
bool isAzimuthLaunchAllowed = ls.IsAzimuthLaunchAllowed(1.5);

ls.ClearAzimuthLaunchRanges();
bool isNotAzimuthLaunchAllowed = ls.IsAzimuthLaunchAllowed(1.5);
```

## Exception thrown if two azimuth range added on launch site intersects
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);

IO::SDK::Sites::LaunchSite ls{1, "S1", IO::SDK::Coordinates::Geodetic(0.0, 45.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};

auto az = IO::SDK::Coordinates::AzimuthRange(1.0, 2.0);
auto az2 = IO::SDK::Coordinates::AzimuthRange(1.5, 3.0);

ls.AddAzimuthLaunchRange(az);
// Throw IO::SDK::Exception::SDKException because both azimut ranges intersect
ls.AddAzimuthLaunchRange(az2);
```