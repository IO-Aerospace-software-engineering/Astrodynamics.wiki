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


## Spacecraft Frame
```C++
	std::string filepath = std::string(IO::SDK::Parameters::KernelsPath) + "/sc17_mis1Scn1/Frames/sc17.tf";
	if (std::filesystem::exists(filepath))
	{
		std::filesystem::remove(filepath);
	}

	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s{-17, "sc17", 1000.0, 3000.0, "mis1Scn1", std::move(orbitalParams)};
	ASSERT_TRUE(std::filesystem::exists(filepath));
	ASSERT_GT(std::filesystem::file_size(filepath), 0.0);

	auto id = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_sc17", 1);
	ASSERT_EQ(-17000, id[0]);

	auto name = IO::SDK::DataPoolMonitoring::Instance().GetStringProperty("FRAME_-17000_NAME", 1);
	ASSERT_STREQ("sc17", name[0].c_str());

	auto classFrame = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_-17000_CLASS", 1);
	ASSERT_EQ(3, classFrame[0]);

	auto classId = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_-17000_CLASS_ID", 1);
	ASSERT_EQ(-17000, classId[0]);

	auto center = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_-17000_CENTER", 1);
	ASSERT_EQ(-17, center[0]);

	auto clock = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("CK_-17000_SCLK", 1);
	ASSERT_EQ(-17, clock[0]);

	auto ephemeris = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("CK_-17000_SPK", 1);
	ASSERT_EQ(-17, ephemeris[0]);

	auto frameName = IO::SDK::DataPoolMonitoring::Instance().GetStringProperty("OBJECT_-17_FRAME", 1);
	ASSERT_STREQ("sc17", frameName[0].c_str());
```
