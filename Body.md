## Get body informations

```C++
auto sun=std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Body::CelestialBody body(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

int bodyId = body.GetId(); // 399
std::string bodyName = body.GetName();
double bodyMass = body.GetMass();
double bodyMu = body.GetMu();
```

## Get satellites
```C++
auto sun=std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(3, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

std::vector<IO::SDK::Body::Body*> earthSatellites = earth->GetSatellites();
std::vector<IO::SDK::Body::Body*> sunSatellites = sun->GetSatellites();
```

## Get sub observer point and its informations
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth); // Moon NAIF ID Codes is 301, earth parameter is the center of motion for moon

auto subpoint = moon->GetSubObserverPoint(*earth, IO::SDK::AberrationsEnum::LT, IO::SDK::Time::TDB("2021-06-28T00:00:00"));

double subpointLongitude = subpoint.GetLongitude();
double subpointLatitude = subpoint.GetLatitude();
double subpointAltitude = subpoint.GetAltitude());
```

## Get sub solar point and its informations
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for 
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth); // Moon NAIF ID Codes is 301, earth parameter is the center of motion for moon

auto subpoint = moon->GetSubSolarPoint(*earth, IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-06-28T12:00:00"));

double subpointLongitude = subpoint.GetLongitude();
double subpointLatitude = subpoint.GetLatitude();
double subpointAltitude = subpoint.GetAltitude());
```