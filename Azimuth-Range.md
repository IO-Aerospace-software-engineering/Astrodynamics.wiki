## Get azimuth informations
```C++
IO::SDK::Coordinates::AzimuthRange az(4.0, 6.0);

double azStart = az.GetStart();
double azEnd = az.GetEnd();
double azSpan = az.GetSpan();
```

## Check if azimuth is in range
```C++
IO::SDK::Coordinates::AzimuthRange az(4.0, 6.0);

bool isInRange = az.IsInRange(4.0);
bool isNotInRange = az.IsInRange(3.9);
```

## Check if azimuth is intersected
```C++
IO::SDK::Coordinates::AzimuthRange az(2.0, 5.0);

IO::SDK::Coordinates::AzimuthRange azIntersect = IO::SDK::Coordinates::AzimuthRange(3.0, 4.0);
bool isIntersected = az.IsIntersected(azIntersect);

IO::SDK::Coordinates::AzimuthRange azNotIntersect = IO::SDK::Coordinates::AzimuthRange(1.0, 1.99);
bool isNotIntersected = az.IsIntersected(azNotIntersect);
```