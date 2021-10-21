## Get inertial frames informations
```C++
char *icrf = IO::SDK::Frames::InertialFrames::GetICRF().ToCharArray();
char *icrfName = IO::SDK::Frames::InertialFrames::GetICRF().GetName().ToCharArray();

char *ecliptic = IO::SDK::Frames::InertialFrames::Ecliptic().ToCharArray();
char *eclipticName = IO::SDK::Frames::InertialFrames::Ecliptic().GetName().ToCharArray();

char *galactic = IO::SDK::Frames::InertialFrames::Galactic().ToCharArray());
char *galacticName = IO::SDK::Frames::InertialFrames::Galactic().GetName().ToCharArray());
```

## Convert ICRF to Frame6x6 and get values
```C++
auto mtx = IO::SDK::Frames::InertialFrames::GetICRF().ToFrame6x6(IO::SDK::Frames::InertialFrames::Ecliptic(), IO::SDK::Time::TDB(0.0s));

double mtxValue = mtx.GetValue(0, 0);
```

## Change vector from frame to another frame
```C++
IO::SDK::Math::Vector3D vector{1.0, 0.0, 0.0};
IO::SDK::Frames::BodyFixedFrames earthFrame("IAU_EARTH");

// Change vector from ICRF frame to earth frame
auto bodyFixedVector = IO::SDK::Frames::InertialFrames::GetICRF().TransformVector(IO::SDK::Frames::BodyFixedFrames("IAU_EARTH"), vector, IO::SDK::Time::TDB(0.0s));

// Must go back to original vector
auto ICRFVector = earthFrame.TransformVector(IO::SDK::Frames::InertialFrames::GetICRF(), bodyFixedVector, IO::SDK::Time::TDB(0.0s));

double vectorX = vector.GetX() // Must be equal to ICRFVector.GetX()
double vectorY = vector.GetY() // Must be equal to ICRFVector.GetY()
double vectorZ = vector.GetZ() // Must be equal to ICRFVector.GetZ()
```