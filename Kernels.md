## Spacecraft Clock Kernel


### BuildGenericKernel

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	auto path = s.GetClock().GetPath();
	ASSERT_TRUE(std::filesystem::exists(path));
	ASSERT_GT(std::filesystem::file_size(filepath), 0.0);
```

### GetCoverage

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	const auto window = s.GetClock().GetCoverageWindow();
	ASSERT_DOUBLE_EQ(6.62731200E+08, window.GetStartDate().GetSecondsFromJ2000().count());
	ASSERT_DOUBLE_EQ(4.9576984959999084E+09, window.GetEndDate().GetSecondsFromJ2000().count());
	ASSERT_DOUBLE_EQ(4.2949672959999089E+09, window.GetLength().GetSeconds().count());
```

### ConvertToTDB

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	IO::SDK::Time::TDB tdb = s.GetClock().ConvertToTDB("1/0000001000:00000");
	ASSERT_DOUBLE_EQ(6.62732200E+08, tdb.GetSecondsFromJ2000().count());
```

### ConvertToClock

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	std::string sclk = s.GetClock().ConvertToClockString(IO::SDK::Time::TDB(6.62732200E+08s));
	ASSERT_STREQ("1/0000001000:00000", sclk.c_str());
```

### ConvertToEncodedClock

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	double encodedClock = s.GetClock().ConvertToEncodedClock(IO::SDK::Time::TDB(6.62732200E+08s)); //T+1000

	//T+1000*resolution = 65536000
	ASSERT_DOUBLE_EQ(1000.0 * 65536, encodedClock);
```

### GetResolution

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	double res = s.GetClock().GetResolution();

	ASSERT_DOUBLE_EQ(16, res); //16 bits
```

### GetSecondsPerTick

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	double res = s.GetClock().GetSecondsPerTick();

	ASSERT_DOUBLE_EQ(1.52587890625e-05, res); //15.259us
```

### GetTicksPerSeconds

```C++
	const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-456, "sc456", 1000.0, 3000.0, "mission1", std::move(orbitalParams));
	std::string filepath = s.GetFilesPath() + "/Clocks/" + s.GetName() + ".tsc";

	double res = s.GetClock().GetTicksPerSeconds();

	ASSERT_DOUBLE_EQ(65536, res);
```

## Ephemerise Kernel
### WriteEvenlySpacedData

```C++

	auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft iss(-34, "ISS", 1.0, 3000.0, "mission1", std::move(orbitalParams));
	IO::SDK::OrbitalParameters::StateVector sv1(earth, IO::SDK::Math::Vector3D{5.314354587795519E+06, 3.155847941008321E+06, 2.822346477531172E+06}, IO::SDK::Math::Vector3D{-4.672670954754818E+03, 3.299429157421530E+03, 5.095794593488111E+03}, IO::SDK::Time::TDB(626417577.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv2(earth, {1.549954329309747E+06, 4.293503281635832E+06, 5.028588262180220E+06}, {-7.392939450028063E+03, 3.477943951618910E+02, 1.975839635187658E+03}, IO::SDK::Time::TDB(626418177.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv3(earth, {-2.896454033701685E+06, 3.542462012835863E+06, 5.016706976013824E+06}, {-6.859533085983158E+03, -2.755493626717945E+03, -2.014315631800109E+03}, IO::SDK::Time::TDB(626418777.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv4(earth, {-6.067539550053780E+06, 1.232431673036192E+06, 2.790829351763826E+06}, {-3.303131089221453E+03, -4.649328429479942E+03, -5.120408159473961E+03}, IO::SDK::Time::TDB(626419377.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv5(earth, {-6.563060493594203E+06, -1.620694354914843E+06, -6.686255917855799E+05}, {1.715272858993747E+03, -4.494999424926766E+03, -5.966010139168663E+03}, IO::SDK::Time::TDB(626419977.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv6(earth, {-4.164043911247631E+06, -3.759318199666532E+06, -3.832720991152593E+06}, {5.972111804776327E+03, -2.360655620937066E+03, -4.175153894575193E+03}, IO::SDK::Time::TDB(626420577.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv7(earth, {6.797277129039097E+04, -4.244124430692066E+06, -5.306286538854225E+06}, {7.593158397309122E+03, 8.052537216112745E+02, -5.494145941903844E+02}, IO::SDK::Time::TDB(626421177.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv8(earth, {4.270491162042410E+06, -2.865435312472839E+06, -4.443628659923305E+06}, {5.878548089282711E+03, 3.614706201375017E+03, 3.314943902644025E+03}, IO::SDK::Time::TDB(626421777.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv9(earth, {6.596527926846848E+06, -2.282558581529159E+05, -1.623786084927301E+06}, {1.575739453772276E+03, 4.839146422881710E+03, 5.723844038649382E+03}, IO::SDK::Time::TDB(626422377.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv10(earth, {6.018903384887210E+06, 2.509035785364610E+06, 1.912315011562237E+06}, {-3.427657631033425E+03, 3.934463471348762E+03, 5.608912859898233E+03}, IO::SDK::Time::TDB(626422977.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	std::vector<IO::SDK::OrbitalParameters::StateVector> v;
	v.push_back(sv1);
	v.push_back(sv2);
	v.push_back(sv3);
	v.push_back(sv4);
	v.push_back(sv5);
	v.push_back(sv6);
	v.push_back(sv7);
	v.push_back(sv8);
	v.push_back(sv9);
	v.push_back(sv10);

	iss.WriteEphemeris(v);

	auto svStart = iss.ReadEphemeris(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB(626417577.7641s), *earth);

	ASSERT_NEAR(5.314354587795519E+06, svStart.GetPosition().GetX(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(3.155847941008321E+06, svStart.GetPosition().GetY(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(2.822346477531172E+06, svStart.GetPosition().GetZ(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(-4.672670954754818E+03, svStart.GetVelocity().GetX(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);
	ASSERT_NEAR(3.299429157421530E+03, svStart.GetVelocity().GetY(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);
	ASSERT_NEAR(5.095794593488111E+03, svStart.GetVelocity().GetZ(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);

	auto svEnd = iss.ReadEphemeris(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB(626421177.7641s), *earth);

	ASSERT_NEAR(6.797277129039097E+04, svEnd.GetPosition().GetX(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(-4.244124430692066E+06, svEnd.GetPosition().GetY(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(-5.306286538854225E+06, svEnd.GetPosition().GetZ(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(7.593158397309122E+03, svEnd.GetVelocity().GetX(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);
	ASSERT_NEAR(8.052537216112745E+02, svEnd.GetVelocity().GetY(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);
	ASSERT_NEAR(-5.494145941903844E+02, svEnd.GetVelocity().GetZ(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);

	auto svInterpolated = iss.ReadEphemeris(IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB(626421000.000000s), *earth); //"2019-11-07 17:50:00.0 TDB"

	ASSERT_NEAR(-1.274181283920850E+06, svInterpolated.GetPosition().GetX(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(-4.301645045480280E+06, svInterpolated.GetPosition().GetY(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(-5.103108831484487E+06, svInterpolated.GetPosition().GetZ(), IO::SDK::Test::Constants::DISTANCE_ACCURACY);
	ASSERT_NEAR(7.456849062509065E+03, svInterpolated.GetVelocity().GetX(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);
	ASSERT_NEAR(-1.603316800166004E+02, svInterpolated.GetVelocity().GetY(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);
	ASSERT_NEAR(-1.728953017174353E+03, svInterpolated.GetVelocity().GetZ(), IO::SDK::Test::Constants::VELOCITY_ACCURACY);
```

### GetCoverage

```C++
	auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft iss(-34, "ISS", 1.0, 3000.0, "mission1", std::move(orbitalParams));

	IO::SDK::OrbitalParameters::StateVector sv1(earth, IO::SDK::Math::Vector3D{5.314354587795519E+03, 3.155847941008321E+03, 2.822346477531172E+03}, IO::SDK::Math::Vector3D{-4.672670954754818E+00, 3.299429157421530E+00, 5.095794593488111E+00}, IO::SDK::Time::TDB(626417577.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv2(earth, {1.549954329309747E+03, 4.293503281635832E+03, 5.028588262180220E+03}, {-7.392939450028063E+00, 3.477943951618910E-01, 1.975839635187658E+00}, IO::SDK::Time::TDB(626418177.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv3(earth, {-2.896454033701685E+03, 3.542462012835863E+03, 5.016706976013824E+03}, {-6.859533085983158E+00, -2.755493626717945E+00, -2.014315631800109E+00}, IO::SDK::Time::TDB(626418777.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv4(earth, {-6.067539550053780E+03, 1.232431673036192E+03, 2.790829351763826E+03}, {-3.303131089221453E+00, -4.649328429479942E+00, -5.120408159473961E+00}, IO::SDK::Time::TDB(626419377.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv5(earth, {-6.563060493594203E+03, -1.620694354914843E+03, -6.686255917855799E+02}, {1.715272858993747E+00, -4.494999424926766E+00, -5.966010139168663E+00}, IO::SDK::Time::TDB(626419977.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv6(earth, {-4.164043911247631E+03, -3.759318199666532E+03, -3.832720991152593E+03}, {5.972111804776327E+00, -2.360655620937066E+00, -4.175153894575193E+00}, IO::SDK::Time::TDB(626420577.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv7(earth, {6.797277129039097E+01, -4.244124430692066E+03, -5.306286538854225E+03}, {7.593158397309122E+00, 8.052537216112745E-01, -5.494145941903844E-01}, IO::SDK::Time::TDB(626421177.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv8(earth, {4.270491162042410E+03, -2.865435312472839E+03, -4.443628659923305E+03}, {5.878548089282711E+00, 3.614706201375017E+00, 3.314943902644025E+00}, IO::SDK::Time::TDB(626421777.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv9(earth, {6.596527926846848E+03, -2.282558581529159E+02, -1.623786084927301E+03}, {1.575739453772276E+00, 4.839146422881710E+00, 5.723844038649382E+00}, IO::SDK::Time::TDB(626422377.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv10(earth, {6.018903384887210E+03, 2.509035785364610E+03, 1.912315011562237E+03}, {-3.427657631033425E+00, 3.934463471348762E+00, 5.608912859898233E+00}, IO::SDK::Time::TDB(626422977.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	std::vector<IO::SDK::OrbitalParameters::StateVector> v;
	v.push_back(sv1);
	v.push_back(sv2);
	v.push_back(sv3);
	v.push_back(sv4);
	v.push_back(sv5);
	v.push_back(sv6);
	v.push_back(sv7);
	v.push_back(sv8);
	v.push_back(sv9);
	v.push_back(sv10);

	iss.WriteEphemeris(v);
	auto coverage = iss.GetEphemerisCoverageWindow();
	ASSERT_DOUBLE_EQ(5400.0, coverage.GetLength().GetSeconds().count());
	ASSERT_DOUBLE_EQ(626417577.7641, coverage.GetStartDate().GetSecondsFromJ2000().count());
	ASSERT_DOUBLE_EQ(626422977.7641, coverage.GetEndDate().GetSecondsFromJ2000().count());
```

### AddComment

```C++
	auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft iss(-34, "ISS", 1.0, 3000.0, "mission1", std::move(orbitalParams));

	IO::SDK::OrbitalParameters::StateVector sv1(earth, IO::SDK::Math::Vector3D{5.314354587795519E+03, 3.155847941008321E+03, 2.822346477531172E+03}, IO::SDK::Math::Vector3D{-4.672670954754818E+00, 3.299429157421530E+00, 5.095794593488111E+00}, IO::SDK::Time::TDB(626417577.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv2(earth, {1.549954329309747E+03, 4.293503281635832E+03, 5.028588262180220E+03}, {-7.392939450028063E+00, 3.477943951618910E-01, 1.975839635187658E+00}, IO::SDK::Time::TDB(626418177.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv3(earth, {-2.896454033701685E+03, 3.542462012835863E+03, 5.016706976013824E+03}, {-6.859533085983158E+00, -2.755493626717945E+00, -2.014315631800109E+00}, IO::SDK::Time::TDB(626418777.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv4(earth, {-6.067539550053780E+03, 1.232431673036192E+03, 2.790829351763826E+03}, {-3.303131089221453E+00, -4.649328429479942E+00, -5.120408159473961E+00}, IO::SDK::Time::TDB(626419377.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv5(earth, {-6.563060493594203E+03, -1.620694354914843E+03, -6.686255917855799E+02}, {1.715272858993747E+00, -4.494999424926766E+00, -5.966010139168663E+00}, IO::SDK::Time::TDB(626419977.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv6(earth, {-4.164043911247631E+03, -3.759318199666532E+03, -3.832720991152593E+03}, {5.972111804776327E+00, -2.360655620937066E+00, -4.175153894575193E+00}, IO::SDK::Time::TDB(626420577.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv7(earth, {6.797277129039097E+01, -4.244124430692066E+03, -5.306286538854225E+03}, {7.593158397309122E+00, 8.052537216112745E-01, -5.494145941903844E-01}, IO::SDK::Time::TDB(626421177.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv8(earth, {4.270491162042410E+03, -2.865435312472839E+03, -4.443628659923305E+03}, {5.878548089282711E+00, 3.614706201375017E+00, 3.314943902644025E+00}, IO::SDK::Time::TDB(626421777.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv9(earth, {6.596527926846848E+03, -2.282558581529159E+02, -1.623786084927301E+03}, {1.575739453772276E+00, 4.839146422881710E+00, 5.723844038649382E+00}, IO::SDK::Time::TDB(626422377.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	IO::SDK::OrbitalParameters::StateVector sv10(earth, {6.018903384887210E+03, 2.509035785364610E+03, 1.912315011562237E+03}, {-3.427657631033425E+00, 3.934463471348762E+00, 5.608912859898233E+00}, IO::SDK::Time::TDB(626422977.7641s), IO::SDK::Frames::InertialFrames::GetICRF());

	std::vector<IO::SDK::OrbitalParameters::StateVector> v;
	v.push_back(sv1);
	v.push_back(sv2);
	v.push_back(sv3);
	v.push_back(sv4);
	v.push_back(sv5);
	v.push_back(sv6);
	v.push_back(sv7);
	v.push_back(sv8);
	v.push_back(sv9);
	v.push_back(sv10);

	iss.WriteEphemeris(v);
	iss.WriteEphemerisKernelComment("Comment Test");
	auto comment = iss.ReadEphemerisKernelComment();
	ASSERT_STREQ("Comment Test", comment.c_str());
```

### AddTooLongComment

```C++
	auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft iss(-34, "ISS", 1.0, 3000.0, "mission1", std::move(orbitalParams));

	ASSERT_THROW(iss.WriteEphemerisKernelComment("This is a big message which exceed the maximum chars allowed-This is a big message which exceed the maximum chars allowed"), IO::SDK::Exception::SDKException);
```


## Orientation Kernel

### WriteData
```C++
	const auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-150, "Spacecraft150", 500.0,3000.0, "MissionTest",std::move(orbitalParams));

	std::vector<std::vector<IO::SDK::OrbitalParameters::StateOrientation>> data;
	std::vector<IO::SDK::OrbitalParameters::StateOrientation> interval;
	auto e = IO::SDK::Time::TDB("2021-01-01T12:00:00");
	auto a = IO::SDK::Math::Vector3D(1.0, 0.0, 0.0);
	auto v = IO::SDK::Math::Vector3D();
	IO::SDK::Time::TimeSpan tol(5.0s);

	for (size_t i = 0; i < 20; i++)
	{
		e = e + IO::SDK::Time::TimeSpan(10s);
		auto q = IO::SDK::Math::Quaternion(a, i * 10 * IO::SDK::Constants::DEG_RAD);
		IO::SDK::OrbitalParameters::StateOrientation s(q, v, e,IO::SDK::Frames::InertialFrames::GetICRF());
		interval.push_back(s);
	}

	data.push_back(interval);

	s.WriteOrientations(data);

	//Read first known orientation 0deg
	auto e0 = IO::SDK::Time::TDB("2021-01-01T12:00:10");

	auto orientation = s.GetOrientation(e0, tol, IO::SDK::Frames::InertialFrames::GetICRF());
	ASSERT_DOUBLE_EQ(1.0, orientation.GetQuaternion().GetQ0());
	ASSERT_DOUBLE_EQ(0.0, orientation.GetQuaternion().GetQ1());
	ASSERT_DOUBLE_EQ(0.0, orientation.GetQuaternion().GetQ2());
	ASSERT_DOUBLE_EQ(0.0, orientation.GetQuaternion().GetQ3());

	ASSERT_DOUBLE_EQ(0.0, orientation.GetAngularVelocity().GetX());
	ASSERT_DOUBLE_EQ(0.0, orientation.GetAngularVelocity().GetY());
	ASSERT_DOUBLE_EQ(0.0, orientation.GetAngularVelocity().GetZ());

	ASSERT_EQ(e0, orientation.GetEpoch());

	//Read middle known orientation - 60deg
	auto e1 = IO::SDK::Time::TDB("2021-01-01T12:01:10");

	auto orientation1 = s.GetOrientation(e1, tol, IO::SDK::Frames::InertialFrames::GetICRF());
	ASSERT_DOUBLE_EQ(0.86602540378443882, orientation1.GetQuaternion().GetQ0());
	ASSERT_DOUBLE_EQ(0.49999999999999972, orientation1.GetQuaternion().GetQ1());
	ASSERT_DOUBLE_EQ(0.0, orientation1.GetQuaternion().GetQ2());
	ASSERT_DOUBLE_EQ(0.0, orientation1.GetQuaternion().GetQ3());

	ASSERT_DOUBLE_EQ(0.0, orientation1.GetAngularVelocity().GetX());
	ASSERT_DOUBLE_EQ(0.0, orientation1.GetAngularVelocity().GetY());
	ASSERT_DOUBLE_EQ(0.0, orientation1.GetAngularVelocity().GetZ());

	ASSERT_EQ(e1, orientation1.GetEpoch());

	//Read end known orientation - 200deg
	auto e2 = IO::SDK::Time::TDB("2021-01-01T12:03:20");

	auto orientation2 = s.GetOrientation(e2, tol, IO::SDK::Frames::InertialFrames::GetICRF());
	ASSERT_DOUBLE_EQ(0.087155742747658208, orientation2.GetQuaternion().GetQ0());
	ASSERT_DOUBLE_EQ(-0.99619469809174555, orientation2.GetQuaternion().GetQ1());
	ASSERT_DOUBLE_EQ(0.0, orientation2.GetQuaternion().GetQ2());
	ASSERT_DOUBLE_EQ(0.0, orientation2.GetQuaternion().GetQ3());

	ASSERT_DOUBLE_EQ(0.0, orientation2.GetAngularVelocity().GetX());
	ASSERT_DOUBLE_EQ(0.0, orientation2.GetAngularVelocity().GetY());
	ASSERT_DOUBLE_EQ(0.0, orientation2.GetAngularVelocity().GetZ());

	ASSERT_STREQ(e2.ToString().c_str(), orientation2.GetEpoch().ToString().c_str());

	//Read interpolated orientation - 35deg
	auto e3 = IO::SDK::Time::TDB("2021-01-01T12:00:45");

	auto orientation3 = s.GetOrientation(e3, tol, IO::SDK::Frames::InertialFrames::GetICRF());
	ASSERT_DOUBLE_EQ(0.95371695074822693, orientation3.GetQuaternion().GetQ0());
	ASSERT_DOUBLE_EQ(0.30070579950427306, orientation3.GetQuaternion().GetQ1());
	ASSERT_DOUBLE_EQ(0.0, orientation3.GetQuaternion().GetQ2());
	ASSERT_DOUBLE_EQ(0.0, orientation3.GetQuaternion().GetQ3());

	ASSERT_DOUBLE_EQ(0.0, orientation3.GetAngularVelocity().GetX());
	ASSERT_DOUBLE_EQ(0.0, orientation3.GetAngularVelocity().GetY());
	ASSERT_DOUBLE_EQ(0.0, orientation3.GetAngularVelocity().GetZ());

	ASSERT_STREQ(e3.ToString().c_str(), orientation3.GetEpoch().ToString().c_str());
```


### GetCoverage
```C++
	const auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-150, "Spacecraft150", 500.0,3000.0, "MissionTest",std::move(orbitalParams));

	std::vector<std::vector<IO::SDK::OrbitalParameters::StateOrientation>> data;
	std::vector<IO::SDK::OrbitalParameters::StateOrientation> interval;
	auto e = IO::SDK::Time::TDB("2021-01-01T12:00:00");
	auto a = IO::SDK::Math::Vector3D(1.0, 0.0, 0.0);
	auto v = IO::SDK::Math::Vector3D();

	for (size_t i = 0; i < 20; i++)
	{
		e = e + IO::SDK::Time::TimeSpan(10s);
		auto q = IO::SDK::Math::Quaternion(a, i * 10 * IO::SDK::Constants::DEG_RAD);
		IO::SDK::OrbitalParameters::StateOrientation s(q, v, e,IO::SDK::Frames::InertialFrames::GetICRF());
		interval.push_back(s);
	}

	data.push_back(interval);

	s.WriteOrientations(data);

	const auto window = s.GetOrientationsCoverageWindow();
	ASSERT_DOUBLE_EQ(662774479.18394315, window.GetStartDate().GetSecondsFromJ2000().count());//2021-01-01 12:00:10.000000 UTC

	ASSERT_DOUBLE_EQ(662774669.18394315, window.GetEndDate().GetSecondsFromJ2000().count());//2021-01-01 12:03:20.000000 UTC

	ASSERT_DOUBLE_EQ(190.0, window.GetLength().GetSeconds().count());
```


### WriteComment
```C++
	const auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
	std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
	IO::SDK::Body::Spacecraft::Spacecraft s(-150, "Spacecraft150", 500.0,3000.0, "MissionTest",std::move(orbitalParams));

	std::vector<std::vector<IO::SDK::OrbitalParameters::StateOrientation>> data;
	std::vector<IO::SDK::OrbitalParameters::StateOrientation> interval;
	auto e = IO::SDK::Time::TDB("2021-01-01T12:00:00");
	auto a = IO::SDK::Math::Vector3D(1.0, 0.0, 0.0);
	auto v = IO::SDK::Math::Vector3D();

	for (size_t i = 0; i < 20; i++)
	{
		e = e + IO::SDK::Time::TimeSpan(10s);
		auto q = IO::SDK::Math::Quaternion(a, i * 10 * IO::SDK::Constants::DEG_RAD);
		IO::SDK::OrbitalParameters::StateOrientation s(q, v, e,IO::SDK::Frames::InertialFrames::GetICRF());
		interval.push_back(s);
	}

	data.push_back(interval);

	s.WriteOrientations(data);

	s.WriteOrientationKernelComment("Comment Test");
	auto comment = s.ReadOrientationKernelComment();
	ASSERT_STREQ("Comment Test", comment.c_str());
```