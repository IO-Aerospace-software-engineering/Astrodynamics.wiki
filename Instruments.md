
## Add and Get Rectangular FOVInstrument
RectangularFOVInstrument parameters :   
    id (unsigned short)  
    name (string)  
    orientation (Vector3D )  
    boresight (Vector3D )  
    fovRefVector (Vector3D )  
    fovAngle (double)  
    crossAngle (double)  
```C++
IO::SDK::Math::Vector3D orientation{1.0, 2.0, 3.0};
IO::SDK::Math::Vector3D boresight{1.0, 2.0, 3.0};
IO::SDK::Math::Vector3D fovvector{4.0, 5.0, 6.0};

const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, O::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft s{-17, "sc17", 1000.0, 3000.0, "mis1Scn1", std::move(orbitalParams)};
s.AddRectangularFOVInstrument(200, "Camera200", orientation, boresight, fovvector, 1.5, 3.5);
const IO::SDK::Instruments::Instrument *instrument{s.GetInstrument(200)};


```

## Add Elliptical FOVInstrument
RectangularFOVInstrument parameters :   
    id (unsigned short)  
    name (string)  
    orientation (Vector3D )  
    boresight (Vector3D )  
    fovRefVector (Vector3D )  
    fovAngle (double)  
    crossAngle (double)  
```C++
IO::SDK::Math::Vector3D orientation{1.0, 2.0, 3.0};
IO::SDK::Math::Vector3D boresight{1.0, 2.0, 3.0};
IO::SDK::Math::Vector3D fovvector{4.0, 5.0, 6.0};

const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, O::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft s{-17, "sc17", 1000.0, 3000.0, "mis1Scn1", std::move(orbitalParams)};
s.AddEllipticalFOVInstrument(200, "Camera200", orientation, boresight, fovvector, 1.5, 3.0);
const IO::SDK::Instruments::Instrument *instrument{s.GetInstrument(200)};

```

## Add Circular FOVInstrument
FOVInstrument parameters :   
    id (unsigned short)  
    name (string)  
    orientation (Vector3D )  
    boresight (Vector3D )  
    fovRefVector (Vector3D )  
    fovAngle (double)  
```C++
IO::SDK::Math::Vector3D orientation{1.0, 2.0, 3.0};
IO::SDK::Math::Vector3D boresight{1.0, 2.0, 3.0};
IO::SDK::Math::Vector3D fovvector{4.0, 5.0, 6.0};

const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, O::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft s{-17, "sc17", 1000.0, 3000.0, "mis1Scn1", std::move(orbitalParams)};
s.AddCircularFOVInstrument(200, "Camera200", orientation, boresight, fovvector, 1.5);
const IO::SDK::Instruments::Instrument *instrument{s.GetInstrument(200)};

```

## Get Boundaries
```C++

	IO::SDK::Math::Vector3D orientation{0.0, 0.0, 0.0};
	IO::SDK::Math::Vector3D boresight{0.0, 0.0, 1.0};
	IO::SDK::Math::Vector3D fovvector{1.0, 0.0, 0.0};

	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s{-17, "sc17", 1000.0, 3000.0, "mis1Scn1", std::move(orbitalParams)};
	s.AddCircularFOVInstrument(200, "Camera200", orientation, boresight, fovvector, 5 * IO::SDK::Constants::DEG_RAD);

	const IO::SDK::Instruments::Instrument *instrument{s.GetInstrument(200)};

	auto boundaries = instrument->GetFOVBoundaries();
```
## Get Boresight
```C++

	IO::SDK::Math::Vector3D orientation{0.0, 0.0, 0.0};
	IO::SDK::Math::Vector3D boresight{1.0, 2.0, 3.0};
	IO::SDK::Math::Vector3D fovvector{1.0, 0.0, 0.0};

	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::Body::Spacecraft::Spacecraft s{-17, "sc17", 1000.0, 3000.0, "mis1Scn1", std::move(orbitalParams)};
	s.AddCircularFOVInstrument(200, "Camera200", orientation, boresight, fovvector, 5 * IO::SDK::Constants::DEG_RAD);

	const IO::SDK::Instruments::Instrument *instrument{s.GetInstrument(200)};

	auto boresightRes = instrument->GetBoresight();

```

## Get FOVShape
```C++
	
	IO::SDK::Math::Vector3D orientation{0.0, 0.0, 0.0};
	IO::SDK::Math::Vector3D boresight{1.0, 2.0, 3.0};
	IO::SDK::Math::Vector3D fovvector{1.0, 0.0, 0.0};

	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	
	IO::SDK::Body::Spacecraft::Spacecraft s{-17, "sc17", 1000.0, 3000.0, "mis1Scn1", std::move(orbitalParams)};
	s.AddCircularFOVInstrument(200, "Camera200", orientation, boresight, fovvector, 5 * IO::SDK::Constants::DEG_RAD);

	const IO::SDK::Instruments::Instrument *instrument{s.GetInstrument(200)};

	auto shape = instrument->GetFOVShape();
```