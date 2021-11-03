## Integrate gravity
```C++

// Prepare forces list with only gravityForce to use them in VVIntegrator below
std::vector<IO::SDK::Integrators::Forces::Force *> forces{};
IO::SDK::Integrators::Forces::GravityForce gravityForce;
forces.push_back(&gravityForce);

// Create VVIntegrator, link them to the propagator and activate
IO::SDK::Integrators::VVIntegrator integrator(IO::SDK::Time::TimeSpan(1s), forces);
IO::SDK::Time::TDB epoch("2021-Jan-01 00:00:00.0000 TDB");
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun"); // Sun NAIF ID Codes is 10

//  2459215.500000000 = A.D. 2021-Jan-01 00:00:00.0000 TDB [del_T=     69.183909 s]
//  X =-2.679537555216521E+07 Y = 1.327011135216045E+08 Z = 5.752533467064925E+07
//  VX=-2.976558008982104E+01 VY=-5.075339952746913E+00 VZ=-2.200929976753953E+00
auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun); // Earth NAIF ID Codes is 399, sun parameter is the center of motion for earth

//  2459215.500000000 = A.D. 2021-Jan-01 00:00:00.0000 TDB [del_T=     69.183909 s]
//  X =-2.068864826237993E+05 Y = 2.891146390982051E+05 Z = 1.515746884380044E+05
//  VX=-8.366764389833921E-01 VY=-5.602543663174073E-01 VZ=-1.710459390585548E-01
auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth); // Moon NAIF ID Codes is 301, earth parameter is the center of motion for moon
std::unique_ptr<IO::SDK::OrbitalParameters::OrbitalParameters> orbitalParams = std::make_unique<IO::SDK::OrbitalParameters::StateVector>(earth, IO::SDK::Math::Vector3D(6800000.0, 0.0, 0.0), IO::SDK::Math::Vector3D(0.0, 8000.0, 0.0), epoch, IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::OrbitalParameters::StateOrientation attitude(IO::SDK::Time::TDB(100.0s), IO::SDK::Frames::InertialFrames::GetICRF());
IO::SDK::Body::Spacecraft::Spacecraft spc(-12, "spc12", 1000.0, 3000.0, "missGravity", std::move(orbitalParams));


ASSERT_DOUBLE_EQ(6799995.6897156574, sv.GetPosition().GetX());
ASSERT_DOUBLE_EQ(7999.9982033708893, sv.GetPosition().GetY());
ASSERT_DOUBLE_EQ(-0.00069076103852024734, sv.GetPosition().GetZ());
ASSERT_DOUBLE_EQ(-8.620565236076974, sv.GetVelocity().GetX());
ASSERT_DOUBLE_EQ(7999.9913360235832, sv.GetVelocity().GetY());
ASSERT_DOUBLE_EQ(-0.001381498705046451, sv.GetVelocity().GetZ());
```