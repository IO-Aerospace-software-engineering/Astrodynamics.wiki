
## Create a new OrbitalParameters
 To Construct a new Orbital Parameters object you need 3 parameters:  
	centerOfMotion (CelectialBody type)  
	epoch (TDB type)  
	frame (Frame type)  
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
IO::SDK::Time::TDB epoch = IO::SDK::Time::TDB(100.0s);
IO::SDK::Frames frame = IO::SDK::Frames::InertialFrames::GetICRF();

std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), epoch, frame);	
```


## Get the Center Of Motion

return CelestialBody object
	
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	
IO::SDK::Body::CelestialBody celestialBody = orbitalParams.GetCenterOfMotion() ;
```


## Get Epoch
return TDB  Object  
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Time::TDB epoch = orbitalParams.GetEpoch() ;
```

## Get Period
return TimeSpan Object  
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Time::TimeSpan period = orbitalParams.GetPeriod() ;
```

## Get Time To TrueAnomaly
param True anomaly targeted parameter (type: double)  
return TDB  Object  
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Time::TDB timeToTrueAnomaly = orbitalParams.GetTimeToTrueAnomaly() ;
```

## Get Time To MeanAnomaly
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Time::TDB timeToMeanAnomaly = orbitalParams.GetTimeToMeanAnomaly() ;
```

## Get Specific Angular Momentum
return Vector3D object
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Math::Vector3D specificAngularMomentum = orbitalParams.GetSpecificAngularMomentum() ;
```


## Get Mean Motion

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double meanMotion = orbitalParams.GetMeanMotion() ;
```

## Get StateVector
Get the State Vector at given epoch  
param epoch (TDB)  
return StateVector   

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto epoch = IO::SDK::Time::TDB(500.0s);
IO::SDK::OrbitalParameters::StateVector stateVector = orbitalParams.GetStateVector(epoch) ;
```

## Get StateVector
Get the State Vector at current epoch  
return StateVector   
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::OrbitalParameters::StateVector stateVector = orbitalParams.GetStateVector() ;
```

## IsElliptical

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

bool isElliptical = orbitalParams.IsElliptical() ;
```

## IsParabolic

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto isParabolic = orbitalParams.IsParabolic() ;
```

## IsHyperbolic

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto isHyperbolic = orbitalParams.IsHyperbolic() ;
```


## IsCircular

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto isCircular = orbitalParams.IsCircular() ;
```

## Get Eccentricity

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double eccentricity = orbitalParams.GetEccentricity() ;
```

## Get SemiMajorAxis

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double semiMajorAxis = orbitalParams.GetSemiMajorAxis() ;
```

## Get Inclination

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double inclination = orbitalParams.GetInclination() ;
```

## Get Right Ascending Node Longitude

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double rightAscendingNodeLongitude = orbitalParams.GetRightAscendingNodeLongitude() ;
```

## Get MeanAnomaly

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double meanAnomaly = orbitalParams.GetMeanAnomaly() ;
```
## Get TrueAnomaly

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double trueAnomaly = orbitalParams.GetTrueAnomaly() ;
```
## Get Specific Orbital Energy

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double specificOrbitalEnergy  = orbitalParams.GetSpecificOrbitalEnergy() ;
```
## Get Eccentric Anomaly at specific epoch
param epoch 

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto epoch = IO::SDK::Time::TDB(100.0s);

double eccentricAnomaly = orbitalParams.GetEccentricAnomaly(epoche) ;
```
## Get Mean Anomaly at specific epoch
param epoch 

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto epoch = IO::SDK::Time::TDB(100.0s);

double meanAnomaly = orbitalParams.GetMeanAnomaly(epoche) ;
```
## Get True Anomaly at specific epoch
param epoch 

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

auto epoch = IO::SDK::Time::TDB(100.0s);

double trueAnomaly = orbitalParams.GetTrueAnomaly(epoche) ;
```
## Get Frame
return  IO::SDK::Frames::Frames object
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Frames::Frames frame = orbitalParams.GetFrame() ;
```
## Get Eccentricity Vector
return IO::SDK::Math::Vector3D 
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Math::Vector3D  eccentricityVector = orbitalParams.GetEccentricityVector() ;
```

## Get Perigee Vector
return IO::SDK::Math::Vector3D 
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Math::Vector3D  perigeeVector = orbitalParams.GetPerigeeVector() ;
```

## Get Apogee Vector
return IO::SDK::Math::Vector3D 
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Math::Vector3D  apogeeVector = orbitalParams.GetApogeeVector() ;
```

## Get State Vector
Get the State Vector from true anomalie  
param trueAnomalie   
return StateVector   
```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double trueAnomaly = orbitalParams.GetTrueAnomaly() ;

IO::SDK::OrbitalParameters::StateVector stateVector  = orbitalParams.GetStateVector(trueAnomaly) ;
```
## Get Ascending Node Vector

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Math::Vector3D ascendingNodeVector = orbitalParams.GetAscendingNodeVector() ;
```
## Get right ascension and declination

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Coordinates::RADec rADec = orbitalParams.GetRADec() ;
```
## Get Velocity At Perigee

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double velocityAtPerigee = orbitalParams.GetVelocityAtPerigee() ;
```
## Get Velocity At Apogee

```C++
const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

double velocityAtApogee = orbitalParams.GetVelocityAtApogee() ;
```
