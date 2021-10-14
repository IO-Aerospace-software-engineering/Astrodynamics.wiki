## Get the sphere of influence from values
```C++
double semimajorAxis = 150000000000;
double majorMass = 1.32712440018E+20;
double minorMass = 3.98600435436E+14;

double res = IO::SDK::Body::SphereOfInfluence(semimajorAxis, majorMass, minorMass);
```

## Get the sphere of influence from celestial body
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

double earthSOI = earth->GetSphereOfInfluence();
double sunSOI = sun->GetSphereOfInfluence(); // std::numeric_limits<double>::infinity()
```

## Get the hill sphere from values
```C++
double semimajorAxis = 150000000000;
double eccentricity = 0;
double majorMass = 1.32712440018E+20;
double minorMass = 3.98600435436E+14;

double res = IO::SDK::Body::HillSphere(semimajorAxis, eccentricity, majorMass, minorMass)
```

## Get the hill sphere from celestial body
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

double earthHS = earth->GetHillSphere();
double sunHS = sun->GetHillSphere(); // std::numeric_limits<double>::infinity()
```

## Get state vector
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

// earth relative to sun
auto sv = earth->ReadEphemeris(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, epoch, *sun);

// second overload (from center of motion)
auto sv2 = earth->ReadEphemeris(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, epoch);
```

## Get relative state vector
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto marsBarycenter = std::make_shared<IO::SDK::Body::CelestialBody>(4, "mars", sun); // Mars barycenter NAIF ID Codes is 4, sun parameter is the center of motion for mars

auto sv = earth->GetRelativeStatevector(marsBarycenter->ReadEphemeris( IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, epoch,*sun));
```

## Check if is in sphere of influence
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);  // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

auto marsBarycenter = std::make_shared<IO::SDK::Body::CelestialBody>(4, "mars", sun); // Mars barycenter NAIF ID Codes is 4, sun parameter is the center of motion for mars
bool isInSOI = earth->IsInSphereOfInfluence(marsBarycenter->ReadEphemeris(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, epoch,*sun));

auto fictiveBody = IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(900000000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 1000.0, 0.0), epoch, IO::SDK::Frames::InertialFrames::GetICRF());
bool isInSOI2 = earth->IsInSphereOfInfluence(fictiveBody);
```

## Check if is in hill sphere
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

auto marsBarycenter = std::make_shared<IO::SDK::Body::CelestialBody>(4, "mars", sun);
bool isInHS = earth->IsInHillSphere(marsBarycenter->ReadEphemeris(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, epoch,*sun));

auto fictiveBody = IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1400000000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 1000.0, 0.0), epoch, IO::SDK::Frames::InertialFrames::GetICRF());
bool isInHS2 = earth->IsInHillSphere(fictiveBody);
```

## Get radius
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

IO::SDK::Math::Vector3D earthRadius = earth->GetRadius();
```

## Get flattening 
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

double earthFlattening = earth->GetFlattening();
```

## Get angular velocity
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

double earthAngularVelocity = earth->GetAngularVelocity(epoch);
```

## Get sideral rotation period
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

// Then we get sideral rotation period in hours
double earthSideralRotationPeriod = earth->GetSideralRotationPeriod(epoch).GetHours().count();
```

## Find distance constraint
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth); // Moon NAIF ID Codes is 301, earth parameter is the center of motion for moon

auto searchWindow = IO::SDK::Time::Window<IO::SDK::Time::TDB>(IO::SDK::Time::TDB("2007 JAN 1"), IO::SDK::Time::TDB("2007 APR 1"));
auto results = earth->FindWindowsOnDistanceConstraint(searchWindow,*moon, *earth, IO::SDK::Constraint::GreaterThan(), IO::SDK::AberrationsEnum::None, 400000000.0, IO::SDK::Time::TimeSpan(86400s));

std::string firstResultStartDate = results[0].GetStartDate().ToString().c_str();
std::string firstResultEndDate = results[0].GetEndDate().ToString().c_str();
```

## Find occultation constraint
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth); // Moon NAIF ID Codes is 301, earth parameter is the center of motion for moon

auto searchWindow = IO::SDK::Time::Window<IO::SDK::Time::TDB>(IO::SDK::Time::TDB("2001 DEC 13"), IO::SDK::Time::TDB("2001 DEC 15"));
auto results = earth->FindWindowsOnOccultationConstraint(searchWindow,*sun, *moon,IO::SDK::OccultationType::Any(), IO::SDK::AberrationsEnum::LT, IO::SDK::Time::TimeSpan(240s));

std::string firstResultStartDate = results[0].GetStartDate().ToString().c_str();
std::string firstResultEndDate = results[0].GetEndDate().ToString().c_str();
```