## Get body informations

```C++
auto sun=std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
IO::SDK::Body::CelestialBody body(399, "earth", sun);

int bodyId = body.GetId(); // 399
std::string bodyName = body.GetName();
double bodyMass = body.GetMass();
double bodyMu = body.GetMu();
```

## Get satellites
```C++
auto sun=std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(3, "earth", sun);

std::vector<IO::SDK::Body::Body*> earthSatellites = earth->GetSatellites();
std::vector<IO::SDK::Body::Body*> sunSatellites = sun->GetSatellites();
```

## Get sub observer point and its informations
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth);

auto subpoint = moon->GetSubObserverPoint(*earth, IO::SDK::AberrationsEnum::LT, IO::SDK::Time::TDB("2021-06-28T00:00:00"));

double subpointLongitude = subpoint.GetLongitude();
double subpointLatitude = subpoint.GetLatitude();
double subpointAltitude = subpoint.GetAltitude());
```

## Get sub solar point and its informations
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth);

auto subpoint = moon->GetSubSolarPoint(*earth, IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-06-28T12:00:00"));

double subpointLongitude = subpoint.GetLongitude();
double subpointLatitude = subpoint.GetLatitude();
double subpointAltitude = subpoint.GetAltitude());
```