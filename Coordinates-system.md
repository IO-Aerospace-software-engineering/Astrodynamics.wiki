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
    auto PlanetographicCoodinateSystem = IO::SDK::CoordinateSystem::Planetographic( longitude, latitude,  altitude)
```

## Latitudinal

```C++
    double longitude = 1.00;
    double latitude = 1.00;
    double radius = 1.00;
    auto LatitudinalCoodinateSystem = IO::SDK::CoordinateSystem::Latitudinal( longitude,  latitude,  radius)
```

## Geodetic

```C++
    double longitude = 1.00;
    double latitude = 1.00;
    double altitude = 1.00;
    auto GeodeticCoodinateSystem = IO::SDK::CoordinateSystem::Geodetic( longitude, latitude,  altitude)
```

## HorizontalCoordinates

```C++
    double azimuth = 1.00;
    double elevation = 1.00;
    double altitude = 1.00;
    auto HorizontalCoodinateSystem = IO::SDK::CoordinateSystem::HorizontalCoordinates(azimuth, elevation, altitude)
```

## RADec

```C++
    double ra = 1.00;
    double dec = 1.00;
    double range = 1.00;
    auto RADecCoodinateSystem = IO::SDK::CoordinateSystem::RADec( ra, dec, range)
```


## SurfaceCoordinates

### Initialization
```C++
	IO::SDK::Coordinates::SurfaceCoordinates sf(5, 2);
	ASSERT_EQ(10, sf.GetSurfaceNormals().capacity());
	ASSERT_EQ(10, sf.GetSurfacePoints().capacity());
```

### Add
```C++
	IO::SDK::Coordinates::SurfaceCoordinates sf(5, 2);
	IO::SDK::Math::Vector3D point(1.0, 2.0, 3.0);

	sf.AddPoint(point);

	ASSERT_EQ(1.0, sf.GetSurfacePoints()[0]->GetX());
	ASSERT_EQ(2.0, sf.GetSurfacePoints()[0]->GetY());
	ASSERT_EQ(3.0, sf.GetSurfacePoints()[0]->GetZ());

	IO::SDK::Math::Vector3D normal(10.0, 20.0, 30.0);

	sf.AddNormal(normal);

	ASSERT_EQ(10.0, sf.GetSurfaceNormals()[0]->GetX());
	ASSERT_EQ(20.0, sf.GetSurfaceNormals()[0]->GetY());
	ASSERT_EQ(30.0, sf.GetSurfaceNormals()[0]->GetZ());
```

### Copy
```C++
	IO::SDK::Coordinates::SurfaceCoordinates sfFilledCopy(0,0);

	{
		IO::SDK::Coordinates::SurfaceCoordinates sf(5, 2);
		IO::SDK::Coordinates::SurfaceCoordinates sfCopy(sf);

		IO::SDK::Math::Vector3D point(1.0, 2.0, 3.0);

		sf.AddPoint(point);

		ASSERT_EQ(1.0, sf.GetSurfacePoints()[0]->GetX());
		ASSERT_EQ(2.0, sf.GetSurfacePoints()[0]->GetY());
		ASSERT_EQ(3.0, sf.GetSurfacePoints()[0]->GetZ());

		IO::SDK::Math::Vector3D normal(10.0, 20.0, 30.0);

		sf.AddNormal(normal);

		ASSERT_EQ(10.0, sf.GetSurfaceNormals()[0]->GetX());
		ASSERT_EQ(20.0, sf.GetSurfaceNormals()[0]->GetY());
		ASSERT_EQ(30.0, sf.GetSurfaceNormals()[0]->GetZ());

		ASSERT_EQ(0.0, sfCopy.GetSurfacePoints().size());
		ASSERT_EQ(0.0, sfCopy.GetSurfaceNormals().size());

		sfFilledCopy = sf;

		//Check if copies are independent from each others
		ASSERT_NE(sf.GetSurfaceNormals(), sfFilledCopy.GetSurfaceNormals());
		ASSERT_NE(sf.GetSurfaceNormals()[0], sfFilledCopy.GetSurfaceNormals()[0]);


		ASSERT_NE(sf.GetSurfaceNormals(), sfFilledCopy.GetSurfaceNormals());
		ASSERT_NE(sf.GetSurfaceNormals()[0], sfFilledCopy.GetSurfaceNormals()[0]);

		ASSERT_NE(sf.GetSurfacePoints(), sfFilledCopy.GetSurfacePoints());
		ASSERT_NE(sf.GetSurfacePoints()[0], sfFilledCopy.GetSurfacePoints()[0]);
	}//forcesf and sfcopy out of scope

	//Check if copy exists if copy source is deleted
	ASSERT_EQ(1, sfFilledCopy.GetSurfacePoints().size());
	ASSERT_EQ(1, sfFilledCopy.GetSurfaceNormals().size());
	ASSERT_EQ(1.0, sfFilledCopy.GetSurfacePoints()[0]->GetX());
	ASSERT_EQ(2.0, sfFilledCopy.GetSurfacePoints()[0]->GetY());
	ASSERT_EQ(3.0, sfFilledCopy.GetSurfacePoints()[0]->GetZ());
	ASSERT_EQ(10.0, sfFilledCopy.GetSurfaceNormals()[0]->GetX());
	ASSERT_EQ(20.0, sfFilledCopy.GetSurfaceNormals()[0]->GetY());
	ASSERT_EQ(30.0, sfFilledCopy.GetSurfaceNormals()[0]->GetZ());

```

## SurfaceInterceptpoint

### Initialization
```C++
	IO::SDK::Math::Vector3D v1(1.0, 2.0, 3.0);
	IO::SDK::Math::Vector3D v2(4.0, 5.0, 6.0);
	IO::SDK::Time::TDB epoch{ 123.5s };
	IO::SDK::Coordinates::SurfaceInterceptPoint sf(v1, v2, epoch);
	ASSERT_EQ(v1.GetX(), sf.GetInterceptPoint().GetX());
	ASSERT_EQ(v1.GetY(), sf.GetInterceptPoint().GetY());
	ASSERT_EQ(v1.GetZ(), sf.GetInterceptPoint().GetZ());

	ASSERT_EQ(v2.GetX(), sf.GetObserverInterceptPointVector().GetX());
	ASSERT_EQ(v2.GetY(), sf.GetObserverInterceptPointVector().GetY());
	ASSERT_EQ(v2.GetZ(), sf.GetObserverInterceptPointVector().GetZ());

	ASSERT_EQ(epoch.GetSecondsFromJ2000().count(), sf.GetInterceptEpoch().GetSecondsFromJ2000().count());
```

### Copy
```C++
	IO::SDK::Math::Vector3D v1(1.0, 2.0, 3.0);
	IO::SDK::Math::Vector3D v2(4.0, 5.0, 6.0);
	IO::SDK::Time::TDB epoch{ 123.5s };
	IO::SDK::Coordinates::SurfaceInterceptPoint sf(v1, v2, epoch);
	IO::SDK::Coordinates::SurfaceInterceptPoint sfCopy(sf);

	ASSERT_EQ(v1.GetX(), sfCopy.GetInterceptPoint().GetX());
	ASSERT_EQ(v1.GetY(), sfCopy.GetInterceptPoint().GetY());
	ASSERT_EQ(v1.GetZ(), sfCopy.GetInterceptPoint().GetZ());

	ASSERT_EQ(v2.GetX(), sfCopy.GetObserverInterceptPointVector().GetX());
	ASSERT_EQ(v2.GetY(), sfCopy.GetObserverInterceptPointVector().GetY());
	ASSERT_EQ(v2.GetZ(), sfCopy.GetObserverInterceptPointVector().GetZ());

	ASSERT_EQ(epoch.GetSecondsFromJ2000().count(), sfCopy.GetInterceptEpoch().GetSecondsFromJ2000().count());

	ASSERT_NE(&(sf.GetInterceptPoint()), &(sfCopy.GetInterceptPoint()));
	ASSERT_NE(&(sf.GetObserverInterceptPointVector()), &(sfCopy.GetObserverInterceptPointVector()));
```