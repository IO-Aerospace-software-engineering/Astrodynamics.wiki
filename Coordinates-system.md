## Rectangular

```C++
    double X = 1.00;
    double Y = 1.00;
    double Z = 1.00;
    auto RectangularCoodinateSystem = IO::SDK::CoordinateSystem::Rectangular(X, y, Z)
```

## Spherical

```C++
    double longitude = 1.00;
    double colatitude = 1.00;
    double radius = 1.00;
    auto SphericalCoodinateSystem = IO::SDK::CoordinateSystem::Spherical( longitude, colatitude, radius)
```

## Cylindrical

```C++
    double radius = 1.00;
    double longitude = 1.00;
    double z = 1.00;
    auto CylindricalCoodinateSystem = IO::SDK::CoordinateSystem::Cylindrical(radius, longitude, z)
```

## Planetographic

```C++
    double longitude = 1.00;
    double latitude = 1.00;
    double altitude = 1.00;
    auto RectangularCoodinateSystem = IO::SDK::CoordinateSystem::Planetographic( longitude, latitude,  altitude)
```

## Latitudinal

```C++
    double longitude = 1.00;
    double latitude = 1.00;
    double radius = 1.00;
    auto RectangularCoodinateSystem = IO::SDK::CoordinateSystem::Latitudinal( longitude,  latitude,  radius)
```

## Geodetic

```C++
    double longitude = 1.00;
    double latitude = 1.00;
    double altitude = 1.00;
    auto RectangularCoodinateSystem = IO::SDK::CoordinateSystem::Geodetic( longitude, latitude,  altitude)
```

## HorizontalCoordinates

```C++
    double azimuth = 1.00;
    double elevation = 1.00;
    double altitude = 1.00;
    auto RectangularCoodinateSystem = IO::SDK::CoordinateSystem::HorizontalCoordinates(azimuth, elevation, altitude)
```

## RADec

```C++
    double ra = 1.00;
    double dec = 1.00;
    double range = 1.00;
    auto RectangularCoodinateSystem = IO::SDK::CoordinateSystem::RADec( ra, dec, range)
```