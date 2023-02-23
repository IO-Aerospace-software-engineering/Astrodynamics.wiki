## Build fuel tank and get its informations
```C++
auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");

std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

double capacity = 1000.0;
double quantity = 900.0;
s.AddFuelTank("ft1", capacity, quantity);

const IO::SDK::Body::Spacecraft::FuelTank *ft = s.GetFueltank("ft1");

double ftCapacity = ft->GetCapacity(); // 1000
double ftQuantity = ft->GetQuantity(); // 900
double ftInitialQuantity = ft->GetInitialQuantity(); // 900
std::string ftSerialNumber = ft->GetSerialNumber().c_str();
IO::SDK::Body::Spacecraft::Spacecraft ftSpaceCraft= ft->GetSpacecraft();
```

## Update fuel quantity in fuel tank
```C++
auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");

std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

double capacity = 1000.0;
double quantity = 900.0;
s.AddFuelTank("ft1", capacity, quantity);

IO::SDK::Body::Spacecraft::FuelTank *ft = s.GetFueltank("ft1");
ft->UpdateFuelQuantity(-200.0); // Quantity = 700
ft->UpdateFuelQuantity(100.0); // Quantity = 800

// If you try to add more fuel than capacity, it will throw IO::SDK::Exception::InvalidArgumentException
// ft->UpdateFuelQuantity(2000.0);

// If you try to consume fuel to have less than 0, it will throw IO::SDK::Exception::InvalidArgumentException
// ft->UpdateFuelQuantity(-2000.0);
```

## Check if fuel tank is empty
```C++
auto earth=std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth");
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(1.0, 2.0, 3.0), IO::SDK::Math::Vector3D(4.0, 5.0, 6.0), IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());

IO::SDK::Body::Spacecraft::Spacecraft s{-1, "sptest", 1000.0, 3000.0, "ms01", std::move(orbitalParams)};

double capacity = 1000.0;
double quantity = 900.0;
s.AddFuelTank("ft1", capacity, quantity);

IO::SDK::Body::Spacecraft::FuelTank *ft = s.GetFueltank("ft1");

ft->UpdateFuelQuantity(-900.0); // Quantity = 0
bool fuelTankIsEmpty = ft->IsEmpty();
```