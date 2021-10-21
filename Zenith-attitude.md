## Get orientation
```C++
// Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");

// Create orbital parameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Frames::InertialFrames::GetICRF());

// Create spacecraft
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};

// Create integrator and propagator
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Time::TDB("2021-01-01T13:01:00")));

// Prepare spacecraft fueltank and engine
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Store engine
auto engine1 = s.GetEngine("sn1");
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
engines.push_back(*engine1);

// Create a zenith attitude
IO::SDK::Maneuvers::Attitudes::ZenithAttitude zenith(engines, prop,IO::SDK::Time::TimeSpan(10s));
zenith.Handle(IO::SDK::Time::TDB("2021-01-01T13:00:00"));

// Apply propagation
prop.Propagate();

// Get spacecraft orientation
auto orientation = s.GetOrientation(IO::SDK::Time::TDB("2021-01-01T13:00:00"), IO::SDK::Time::TimeSpan(10s), IO::SDK::Frames::InertialFrames::GetICRF());

// Check informations
IO::SDK::Math::Vector3D zenithDeltaV = zenith.GetDeltaV();
double zenithDeltaVMagnitude = zenithDeltaV.Magnitude(); // 0.00

auto orientationFrame = orientation.GetFrame(); // IO::SDK::Frames::InertialFrames::GetICRF()

auto newVector = s.Front.Rotate(orientation.GetQuaternion());
auto orientationCoverageWindowStartDate = s.GetOrientationsCoverageWindow().GetStartDate();
auto orientationCoverageWindowEndDate = s.GetOrientationsCoverageWindow().GetEndDate();
auto orientationCoverageWindowDuration = s.GetOrientationsCoverageWindow().GetLength().GetSeconds().count();
```

// TODO : Est-ce que la partie check informations fait sens ?

// TODO : Dois-je faire GetOrientationNotBeforeEpoch ? Ou c'est un peu la même approche au final ? Du mal à voir la distinction