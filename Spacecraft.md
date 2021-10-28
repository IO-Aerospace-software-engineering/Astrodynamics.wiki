## Build Spacecraft
To create a new Spacecraft object you need 6 parameteres :  
    id   
    name   
    dryOperatingMass   
    maximumOperatingMass   
    missionPrefix   
    orbitalParametersAtEpoch (refere to [OrbitalParameters](https://github.com/IO-Aerospace-software-engineering/SDK/wiki/Orbital-parameters) section)   
      

```C++
int id = -1;   
std::string name = "Spacecraft1";   
double dryOperatingMass =1000.0;   
double maximumOperatingMass = 3000.0;   
std::string missionPrefix = "Mission1";
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft spc(id, name, dryOperatingMass , maximumOperatingMass, missionPrefix, std::move(orbitalParams));

```

## Add Engine
Engine parameters :  
id (int)   
serialNumber (string)  
name (string)  
fueltank (string)  
position (Vector3D)  
orientation (Vector3D)  
isp (double)  
fuelFlow (double)  
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);
```
## Add FuelTank
FuelTank parameters:   
serialNumber (string)  
capacity (double)  
quantity (double)  

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

s.AddFuelTank("ft1", 1000.0, 900.0);
```

## Add Payload
Payload parameters:  
serialNumber (string)  
name (string)  
mass (double)   
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

s.AddPayload("p1", "payload1", 300.0);
```

## Release Payload
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

s.AddPayload("p1", "payload1", 300.0);

s.ReleasePayload("p1");

```

## Get Mass
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);
s.AddPayload("p1", "payload1", 300.0);

double Mass = s.GetMass();
```

## Get Orientation
epoch Orientation at epoch  
tolerance Tolerance after and before epoch  
frame Frame in wich orienation will be returned  
return StateOrientation object

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

const IO::SDK::Time::TDB epoch = IO::SDK::Time::TDB(100.0s);
const IO::SDK::Time::TimeSpan tolerance = IO::SDK::Time::TimeSpan(1.0s);
const IO::SDK::Frames::Frames frame = IO::SDK::Frames::InertialFrames::GetICRF();

IO::SDK::OrbitalParameters::StateOrientation orientation = s;GetOrientation(epoch, tolerance, frame);
```


## Get spacecraft payload informations
```C++
IO::SDK::Body::Spacecraft::Payload payload("sn1", "payload1", 123.5);

auto payloadName = payload.GetName().c_str();
auto payloadSerialNumber = payload.GetSerialNumber().c_str();
double payloadMass = payload.GetMass();
```