## Get illumination informations
```C++
IO::SDK::Math::Vector3D v(1.0, 2.0, 3.0);

IO::SDK::Time::TDB tdb(789.3s);

IO::SDK::Illumination::Illumination ill(v, 5.0, 6.0, 7.0, tdb);

IO::SDK::Math::Vector3D illObserverToSurfacePoint = ill.GetObserverToSurfacePoint();
double illPhaseAngle = ill.GetPhaseAngle();
double illIncidence = ill.GetIncidence();
double illEmission = ill.GetEmission();
IO::SDK::Time::TDB illEpoch = ill.GetEpoch();
double illEpochCount = illEpoch.GetSecondsFromJ2000().count();
```