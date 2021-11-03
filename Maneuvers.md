
## Initialize and Execute manoeuver

To initialize and execute a maneuver you need at least a spacecraft engin and propagator

```C++
    const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
    std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF());
    IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

    IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
    IO::SDK::Propagators::Propagator pro(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(300.0s)));

    //Fictive data are enough for this test
    pro.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s),IO::SDK::Frames::InertialFrames::GetICRF()));
    pro.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(110.0s),IO::SDK::Frames::InertialFrames::GetICRF()));
    pro.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(120.0s),IO::SDK::Frames::InertialFrames::GetICRF()));
    pro.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(130.0s),IO::SDK::Frames::InertialFrames::GetICRF()));
    pro.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(140.0s),IO::SDK::Frames::InertialFrames::GetICRF()));
    pro.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(150.0s),IO::SDK::Frames::InertialFrames::GetICRF()));

    s.AddFuelTank("ft1", 1000.0, 800.0);
    s.AddFuelTank("ft2", 1000.0, 700.0);
    s.AddFuelTank("ft3", 1000.0, 200.0);

    s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 300.0, 50.0);
    s.AddEngine("sn2", "eng2", "ft2", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 300.0, 30.0);
    s.AddEngine("sn3", "eng3", "ft3", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 300.0, 100.0);

    auto engine1 = s.GetEngine("sn1");
    auto engine2 = s.GetEngine("sn2");
    auto engine3 = s.GetEngine("sn3");

    std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
    engines.push_back(*engine1);
    engines.push_back(*engine2);
    engines.push_back(*engine3);

    TestManeuver maneuver(engines, pro);

    maneuver.Handle(IO::SDK::Time::TDB(100.0s));

    IO::SDK::OrbitalParameters::StateVector maneuverPoint(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(130.0s),IO::SDK::Frames::InertialFrames::GetICRF());

    //Execute maneuver
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    
```

## Perigee Height Changing Maneuver 

Increase or decrease perigee height  

```C++
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); 
    std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
    IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};
    IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
    IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

    s.AddFuelTank("ft1", 1000.0, 900.0);
    s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

    auto engine1 = s.GetEngine("sn1");

    //Add fictive data because it executed outside propagator
    prop.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(80.0s), IO::SDK::Frames::InertialFrames::GetICRF()));
    std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
    engines.push_back(*engine1);
    IO::SDK::Maneuvers::PerigeeHeightChangingManeuver pcm(engines, prop, 42164000.0);
    auto apogeeEpoch{s.GetOrbitalParametersAtEpoch()->GetEpoch() + s.GetOrbitalParametersAtEpoch()->GetPeriod() / 2.0};

    auto res = pcm.TryExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(apogeeEpoch + IO::SDK::Time::TimeSpan(0.1s)));

    bool validity = res.IsValid());
    double Magnitude  = pcm.GetDeltaV().Magnitude());
    double X =  pcm.GetDeltaV().GetX());
    double Y =  pcm.GetDeltaV().GetY());
    double Z = pcm.GetDeltaV().GetZ());
```

## Apogee Height Changing Maneuver
Increase or decrease apogee height 

```C++
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth"); //GEOPHYSICAL PROPERTIES provided by JPL

    std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6678000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 7727.0, 0.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
    IO::SDK::Body::Spacecraft::Spacecraft s{-1, "maneuverTest", 1000.0, 3000.0, "mt01", std::move(orbitalParams1)};
    IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
    IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

    s.AddFuelTank("ft1", 1000.0, 900.0);
    s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

    auto engine1 = s.GetEngine("sn1");

    //Add fictive data because it executed outside propagator
    prop.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(80.0s), IO::SDK::Frames::InertialFrames::GetICRF()));
    std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
    engines.push_back(*engine1);
    IO::SDK::Maneuvers::ApogeeHeightChangingManeuver acm(engines, prop, 42164000.0);

    acm.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(IO::SDK::Time::TDB(80.0s)));
    auto res = acm.TryExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(IO::SDK::Time::TDB(100.1s)));

    bool validity = res.IsValid());
    double Magnitude  = pcm.GetDeltaV().Magnitude());
    double X =  pcm.GetDeltaV().GetX());
    double Y =  pcm.GetDeltaV().GetY());
    double Z = pcm.GetDeltaV().GetZ());
```

## Apsidal Alignment Maneuver

```C++
    const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
    std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::ConicOrbitalElements>(earth, 10000000.0, 0.333333, 0.0, 0.0, 0.0, 0.0, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());
    std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams2 = std::make_unique<IO::SDK::OrbitalParameters::ConicOrbitalElements>(earth, 9000000.0, 0.5, 0.0, 0.0, 30.0 * IO::SDK::Constants::DEG_RAD, 0.0, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());

    IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams1)};

    IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
    IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

    s.AddFuelTank("ft1", 1000.0, 900.0);
    s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

    auto engine1 = s.GetEngine("sn1");

    std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
    engines.push_back(*engine1);

    IO::SDK::Maneuvers::ApsidalAlignmentManeuver maneuver(engines, prop, orbitalParams2.get());

    //Initialize
    maneuver.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(340.0 * IO::SDK::Constants::DEG_RAD));
    maneuver.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(341.0 * IO::SDK::Constants::DEG_RAD));

    //Add fictive data because it executed outside propagator
    prop.AddStateVector(IO::SDK::OrbitalParameters::StateVector(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(10.0s), IO::SDK::Frames::InertialFrames::GetICRF()));

    //try execute at Q
    auto res = maneuver.TryExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(342.0 * IO::SDK::Constants::DEG_RAD));

```

## CombinedManeuver

```C++
     const auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
    std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams1 = std::make_unique<IO::SDK::OrbitalParameters::ConicOrbitalElements>(earth, 6678000.0, 0.726546824, 28.5 * IO::SDK::Constants::DEG_RAD, 0.0, 0.0, 0.0, IO::SDK::Time::TDB(0.0s), IO::SDK::Frames::InertialFrames::GetICRF());

    IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 10000.0, "ms01", std::move(orbitalParams1)};

    IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1.0s));
    IO::SDK::Propagators::Propagator prop(s, integrator, IO::SDK::Time::Window(IO::SDK::Time::TDB(100.0s), IO::SDK::Time::TDB(200.0s)));

    s.AddFuelTank("ft1", 9000.0, 9000.0);
    s.AddEngine("sn1", "eng1", "ft1", {1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}, 450.0, 50.0);

    auto engine1 = s.GetEngine("sn1");

    std::vector<IO::SDK::Body::Spacecraft::Engine> engines;
    engines.push_back(*engine1);

    IO::SDK::Maneuvers::CombinedManeuver maneuver(engines, prop, 0.0, 42164000.0);

    //Initialize
    maneuver.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(178.0 * IO::SDK::Constants::DEG_RAD));
    maneuver.CanExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(179.0 * IO::SDK::Constants::DEG_RAD));

    //Add fictive data because it executed outside propagator
    prop.AddStateVector(s.GetOrbitalParametersAtEpoch()->GetStateVector(179.0 * IO::SDK::Constants::DEG_RAD));

    auto res = maneuver.TryExecute(s.GetOrbitalParametersAtEpoch()->GetStateVector(180.01 * IO::SDK::Constants::DEG_RAD));

    bool validity = res.IsValid());
    double Magnitude  = pcm.GetDeltaV().Magnitude());
    double X =  pcm.GetDeltaV().GetX());
    double Y =  pcm.GetDeltaV().GetY());
    double Z = pcm.GetDeltaV().GetZ());
```
## After maneuver
### Check Validity
After executing a maneuver you can check the result validity  

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    bool validity = res.IsValid());
```

### Check if maneuver wase executed too early
After executing a maneuver you can check if it wase executed too early

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    bool isExecutedTooEarly = res.IsExecutedTooEarly());
```

### Get Thrust Duration
After executing a maneuver you can get th thrust duration

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    IO::SDK::Time::TimeSpan ThrustDuration = maneuver.GetThrustDuration();
```

### Get DeltaV
After executing a maneuver you can get DeltaV

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    IO::SDK::Math::Vector3D GetDeltaV = maneuver.GetDeltaV();
```

### Get FuelBurned
After executing a maneuver you can get burned fuel

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    double BurnedFuel = maneuver.GetFuelBurned();
```

### Get ThrustWindow
After executing a maneuver you can get ThrustWindow

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    IO::SDK::Time::Window<IO::SDK::Time::TDB> ThrustWindows = *maneuver.GetThrustWindow();
```

### Get StateVectors Size

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    int StateVectorSize = pro.GetStateVectors().size());
```

### Get Epoch

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    IO::SDK::Time::TDB Epoch1 = pro.GetStateVectors()[0].GetEpoch());
    IO::SDK::Time::TDB Epoch2 = pro.GetStateVectors()[1].GetEpoch());
    IO::SDK::Time::TDB Epoch3 = pro.GetStateVectors()[2].GetEpoch());
    IO::SDK::Time::TDB Epoch4 = pro.GetStateVectors()[3].GetEpoch());
    IO::SDK::Time::TDB Epoch5 = pro.GetStateVectors()[4].GetEpoch());
```

### Get Spacecraft mass after maneuver

```C++
    auto res = maneuver.TryExecute(maneuverPoint, 2000.0);
    double totalMass = s.GetMass();
```