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

## How to
```C++
IO::SDK::Math::Vector3D vector{1.0, 0.0, 0.0};
IO::SDK::Frames::BodyFixedFrames earthFrame("IAU_EARTH");

auto bodyFixedVector = IO::SDK::Frames::InertialFrames::GetICRF().TransformVector(IO::SDK::Frames::BodyFixedFrames("IAU_EARTH"), vector, IO::SDK::Time::TDB(0.0s));

// Must go back to original vector
auto ICRFVector = earthFrame.TransformVector(IO::SDK::Frames::InertialFrames::GetICRF(), bodyFixedVector, IO::SDK::Time::TDB(0.0s));

ASSERT_DOUBLE_EQ(vector.GetX(), ICRFVector.GetX());
ASSERT_DOUBLE_EQ(vector.GetY(), ICRFVector.GetY());
ASSERT_DOUBLE_EQ(vector.GetZ(), ICRFVector.GetZ());
```