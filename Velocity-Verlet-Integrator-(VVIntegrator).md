## Integrate gravity into a VVIntegrator
```C++
// Prepare forces list with only gravityForce to use them in VVIntegrator below
std::vector<IO::SDK::Integrators::Forces::Force *> forces{};
IO::SDK::Integrators::Forces::GravityForce gravityForce;
forces.push_back(&gravityForce);

// Create VVIntegrator with forces list
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1s), forces);
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
```