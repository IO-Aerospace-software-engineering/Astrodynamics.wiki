## Check if PerigeeHeightChangingManeuver can execute
```C++
// Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); 

// Create orbital parameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6800000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 9000.0, 0.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Create spacecraft
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};

// Create integrator and propagator
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

// Prepare spacecraft fueltank and engine
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

// Store engine
auto engine1 = s.GetEngine("sn1");
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
engines.push_back(*engine1);

// Create a perigee height changing maneuver
IO::SDK::Maneuvers::PerigeeHeightChangingManeuver pcm(engines, prop, 8000000.0);

auto apogeeEpoch{s.GetOrbitalParametersAtEpoch()->GetEpoch() + s.GetOrbitalParametersAtEpoch()->GetPeriod() / 2.0};

// Check if can execute, must be after apogeeEpoch
// TODO Questions
// -> CanExecute renvoi toujours true ?
// -> Pourquoi ces test fonctionneraient-il du coup ?
// -> Pourquoi on peut 3 secondes après mais pas 10 secondes après ?

//Initialize CanExecute
ASSERT_FALSE(pcm.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(apogeeEpoch - IO::SDK::Time::TimeSpan(10.0s))));

//Evaluate 3s before
ASSERT_FALSE(pcm.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(apogeeEpoch - IO::SDK::Time::TimeSpan(3.0s))));

//Evaluate 3s after and must execute
ASSERT_TRUE(pcm.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(apogeeEpoch + IO::SDK::Time::TimeSpan(3.0s)));

//Evaluate 10s after
ASSERT_FALSE(pcm.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(apogeeEpoch + IO::SDK::Time::TimeSpan(10.0s))));
```

## Increase perigee height
```C++
// Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");

// Create orbital parameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Create spacecraft
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};

// Create integrator and propagator
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

// Prepare spacecraft fueltank and engine
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

auto engine1 = s.GetEngine("sn1");

// Add fictive data because it executed outside propagator
prop.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(80.0s), IO::SDK::Frames::InertialFrames::GetICRF()));

// Store engine
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
engines.push_back(*engine1);

// Create perigee height changing maneuver
IO::SDK::Maneuvers::PerigeeHeightChangingManeuver pcm(engines, prop, 42164000.0);
auto apogeeEpoch{s.GetOrbitalParametersAtEpoch()->GetEpoch() + s.GetOrbitalParametersAtEpoch()->GetPeriod() / 2.0};

// TryExecute should increase perigee height
auto res = pcm.TryExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(apogeeEpoch + IO::SDK::Time::TimeSpan(0.1s)));

// IsValid must be true
bool isValid = res.IsValid();

// You can check informations with these methods
IO::SDK::Math::Vector3D pcmDeltaV = pcm.GetDeltaV();
double pcmDeltaVMagnitude = pcmDeltaV.Magnitude();
double pcmDeltaVX = pcmDeltaV.GetX();
double pcmDeltaVY = pcmDeltaV.GetY();
double pcmDeltaVZ = pcmDeltaV.GetZ();
```

## Decrease perigee height
```C++
// Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");

// Create orbital parameters
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(42164000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 3075.035, 0.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

// Create spacecraft
IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};

// Create integrator and propagator
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

// Prepare spacecraft fueltank and engine
s.AddFuelTank("ft1", 1000.0, 900.0);
s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

auto engine1 = s.GetEngine("sn1");

// Add fictive data because it executed outside propagator
prop.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(80.0s), IO::SDK::Frames::InertialFrames::GetICRF()));

// Store engine
std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
engines.push_back(*engine1);

// Create perigee height changing maneuver
IO::SDK::Maneuvers::PerigeeHeightChangingManeuver pcm(engines, prop, 6678000.0);
auto apogeeEpoch{s.GetOrbitalParametersAtEpoch()->GetEpoch() + s.GetOrbitalParametersAtEpoch()->GetPeriod() / 2.0};

// TryExecute should decrease perigee height
auto res = pcm.TryExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(apogeeEpoch + IO::SDK::Time::TimeSpan(0.1s)));

// IsValid must be true
bool isValid = res.IsValid();

// You can check informations with these methods
IO::SDK::Math::Vector3D pcmDeltaV = pcm.GetDeltaV();
double pcmDeltaVMagnitude = pcmDeltaV.Magnitude();
double pcmDeltaVX = pcmDeltaV.GetX();
double pcmDeltaVY = pcmDeltaV.GetY();
double pcmDeltaVZ = pcmDeltaV.GetZ();
```