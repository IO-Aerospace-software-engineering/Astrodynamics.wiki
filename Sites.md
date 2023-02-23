## Initialize
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(0.0, 45.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
```

## GetRADDec
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(0.0, 45.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto radec = s.GetRADec(*sun, IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-07 12:00:00 UTC"));
    ASSERT_DOUBLE_EQ(44.394214788670517, radec.GetRA() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(16.869593460563181, radec.GetDec() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(1.5096111046738699E+11, radec.GetRange());
```

## Illumination
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(0.0, 45.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto illumination = s.GetIllumination(IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-17 12:00:00 UTC"));
    ASSERT_DOUBLE_EQ(25.566693646305286, illumination.GetIncidence() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(25.566693646305286, illumination.GetEmission() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(0.0, illumination.GetPhaseAngle() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(151295106772.82697, illumination.GetObserverToSurfacePoint().Magnitude());
    ASSERT_EQ(IO::SDK::Time::TDB("2021-05-17 12:00:00 UTC"), illumination.GetEpoch());
```

## IsDay
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(0.0, 45.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto isDay = s.IsDay(IO::SDK::Time::TDB("2021-05-17 12:00:00 UTC"), IO::SDK::Constants::OfficialTwilight);
    ASSERT_TRUE(isDay);
    isDay = s.IsDay(IO::SDK::Time::TDB("2021-05-17 00:00:00 UTC"), IO::SDK::Constants::OfficialTwilight);
    ASSERT_FALSE(isDay);
```

## IsNight
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(0.0, 45.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto isDay = s.IsNight(IO::SDK::Time::TDB("2021-05-17 12:00:00 UTC"), IO::SDK::Constants::OfficialTwilight);
    ASSERT_FALSE(isDay);
    isDay = s.IsNight(IO::SDK::Time::TDB("2021-05-17 00:00:00 UTC"), IO::SDK::Constants::OfficialTwilight);
    ASSERT_TRUE(isDay);
```

## FindDayWindows
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(2.2 * IO::SDK::Constants::DEG_RAD, 48.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto windows = s.FindDayWindows(IO::SDK::Time::Window<IO::SDK::Time::UTC>(IO::SDK::Time::TDB("2021-05-17 12:00:00 TDB").ToUTC(), IO::SDK::Time::TDB("2021-05-18 12:00:00 TDB").ToUTC()), IO::SDK::Constants::OfficialTwilight);

    ASSERT_EQ(2, windows.size());
    ASSERT_STREQ("2021-05-17 12:00:00.000000 (TDB)", windows[0].GetStartDate().ToTDB().ToString().c_str());
    ASSERT_STREQ("2021-05-17 19:34:33.699813 (UTC)", windows[0].GetEndDate().ToString().c_str());
    ASSERT_STREQ("2021-05-18 04:17:40.875540 (UTC)", windows[1].GetStartDate().ToString().c_str());
    ASSERT_STREQ("2021-05-18 12:00:00.000000 (TDB)", windows[1].GetEndDate().ToTDB().ToString().c_str());
```

## FindNightWindows
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(2.2 * IO::SDK::Constants::DEG_RAD, 48.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};

    auto windows = s.FindNightWindows(IO::SDK::Time::Window<IO::SDK::Time::UTC>(IO::SDK::Time::TDB("2021-05-17 12:00:00 TDB").ToUTC(), IO::SDK::Time::TDB("2021-05-18 12:00:00 TDB").ToUTC()), IO::SDK::Constants::OfficialTwilight);

    ASSERT_EQ(1, windows.size());
    ASSERT_STREQ("2021-05-17 19:35:42.885022 (TDB)", windows[0].GetStartDate().ToTDB().ToString().c_str());
    ASSERT_STREQ("2021-05-18 04:17:40.875540 (UTC)", windows[0].GetEndDate().ToString().c_str());
```
## Find body visibility widows from site
```C++
auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, "moon", earth);

    //Position virtual station on same location as DSS-13 at local noon
    IO::SDK::Sites::Site s{399113, "FK_DSS-13",
                           IO::SDK::Coordinates::Geodetic(-116.7944627147624 * IO::SDK::Constants::DEG_RAD, 35.2471635434595 * IO::SDK::Constants::DEG_RAD, 1070.0), earth};

    std::vector<IO::SDK::OrbitalParameters::StateVector> svectors;
    IO::SDK::Time::TDB startDate("2023-02-18 00:00:00 TDB");
    for (int i = 0; i < 50; ++i)
    {
        auto epoch = startDate.Add(IO::SDK::Time::TimeSpan(3600s * i));
        svectors.push_back(s.GetStateVector(IO::SDK::Frames::InertialFrames::GetICRF(), epoch));
    }

    s.WriteEphemeris(svectors);

    auto res=s.GetStateVector(*moon,IO::SDK::Frames::InertialFrames::GetICRF(),IO::SDK::AberrationsEnum::None,IO::SDK::Time::TDB("2023-02-19 00:00:00 TDB"));

    auto windows = s.FindBodyVisibilityWindows(*moon, IO::SDK::Time::Window<IO::SDK::Time::UTC>(IO::SDK::Time::TDB("2023-02-19 00:00:00 TDB").ToUTC(),
                                                                                                IO::SDK::Time::TDB("2023-02-20 00:00:00 TDB").ToUTC()),
                                               IO::SDK::AberrationsEnum::None);
    ASSERT_EQ(1, windows.size());
    ASSERT_STREQ("2023-02-19 14:33:27.641498 (TDB)", windows[0].GetStartDate().ToTDB().ToString().c_str());
    ASSERT_STREQ("2023-02-19 23:57:41.629575 (UTC)", windows[0].GetEndDate().ToString().c_str());
```
## GetStateVector
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(2.2 * IO::SDK::Constants::DEG_RAD, 48.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto sv = s.GetStateVector(*sun, IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-18 12:00:00 TDB"));
    ASSERT_DOUBLE_EQ(81351867346.038025, sv.GetPosition().GetX());
    ASSERT_DOUBLE_EQ(117072193426.44914, sv.GetPosition().GetY());
    ASSERT_DOUBLE_EQ(50747426654.325386, sv.GetPosition().GetZ());
    ASSERT_DOUBLE_EQ(-24376.494389633765, sv.GetVelocity().GetX());
    ASSERT_DOUBLE_EQ(14622.489770348653, sv.GetVelocity().GetY());
    ASSERT_DOUBLE_EQ(6410.5574225323635, sv.GetVelocity().GetZ());
```

## ConvertToLocalFrame
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);

    //Position virtual station on same location as DSS-13
    IO::SDK::Sites::Site s{12945, "FAKE_DSS-13", IO::SDK::Coordinates::Geodetic(-116.7944627147624 * IO::SDK::Constants::DEG_RAD, 35.2471635434595 * IO::SDK::Constants::DEG_RAD, 107.0), earth};
    auto sv = s.GetStateVector(*sun, IO::SDK::Frames::InertialFrames::GetICRF(), IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-18 12:00:00 TDB"));
    auto frm = sv.ToFrame(IO::SDK::Frames::Frames("DSS-13_TOPO"));
    ASSERT_DOUBLE_EQ(151331784302.33798, frm.GetPosition().Magnitude());
    ASSERT_DOUBLE_EQ(10363092.453507947, frm.GetVelocity().Magnitude());
    ASSERT_DOUBLE_EQ(77897211309.970612, frm.GetPosition().GetX());
    ASSERT_DOUBLE_EQ(-127863172317.2211, frm.GetPosition().GetY());
    ASSERT_DOUBLE_EQ(-22007784423.602455, frm.GetPosition().GetZ());
    ASSERT_DOUBLE_EQ(-5361336.2921343744, frm.GetVelocity().GetX());
    ASSERT_DOUBLE_EQ(-4574026.9080048762, frm.GetVelocity().GetY());
    ASSERT_DOUBLE_EQ(7597896.8279020172, frm.GetVelocity().GetZ());
```

## GetHorizontalCoordinates
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    auto marsBarycenter = std::make_shared<IO::SDK::Body::CelestialBody>(4, "mars", sun);

    //Position virtual station on same location as DSS-13 at local noon
    IO::SDK::Sites::Site s{12945, "FAKE_DSS-13", IO::SDK::Coordinates::Geodetic(-116.7944627147624 * IO::SDK::Constants::DEG_RAD, 35.2471635434595 * IO::SDK::Constants::DEG_RAD, 107.0), earth};
    auto hor = s.GetHorizontalCoordinates(*sun, IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-20 19:43:00 UTC"));
    ASSERT_DOUBLE_EQ(151392249055.53369, hor.GetAltitude());
    ASSERT_DOUBLE_EQ(179.02966833518911, hor.GetAzimuth() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(74.90166914480163, hor.GetElevation() * IO::SDK::Constants::RAD_DEG);

    //SunRise
    hor = s.GetHorizontalCoordinates(*sun, IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-20 12:38:00 UTC"));
    ASSERT_DOUBLE_EQ(151390108051.58334, hor.GetAltitude());
    ASSERT_DOUBLE_EQ(64.234701458460961, hor.GetAzimuth() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(-1.135660001562194, hor.GetElevation() * IO::SDK::Constants::RAD_DEG);

    //SunSet
    hor = s.GetHorizontalCoordinates(*sun, IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-21 02:48:00 UTC"));
    ASSERT_DOUBLE_EQ(151406878348.0845, hor.GetAltitude());
    ASSERT_DOUBLE_EQ(295.54578652197779, hor.GetAzimuth() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(-0.66454840555255634, hor.GetElevation() * IO::SDK::Constants::RAD_DEG);

    //Mars
    hor = s.GetHorizontalCoordinates(*marsBarycenter, IO::SDK::AberrationsEnum::None, IO::SDK::Time::TDB("2021-05-20 19:43:00 UTC"));
    ASSERT_DOUBLE_EQ(3.2514463497228497E+11, hor.GetAltitude());
    ASSERT_DOUBLE_EQ(90.420906294082812, hor.GetAzimuth() * IO::SDK::Constants::RAD_DEG);
    ASSERT_DOUBLE_EQ(44.922034555236579, hor.GetElevation() * IO::SDK::Constants::RAD_DEG);
```

## FindWindowsOnIlluminationConstraint
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{2, "S2", IO::SDK::Coordinates::Geodetic(2.2 * IO::SDK::Constants::DEG_RAD, 48.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto windows = s.FindWindowsOnIlluminationConstraint(IO::SDK::Time::Window<IO::SDK::Time::UTC>(IO::SDK::Time::TDB("2021-05-17 12:00:00 TDB").ToUTC(), IO::SDK::Time::TDB("2021-05-18 12:00:00 TDB").ToUTC()),*sun,IO::SDK::IlluminationAngle::Incidence(),IO::SDK::Constraint::LowerThan(),IO::SDK::Constants::PI2- IO::SDK::Constants::OfficialTwilight);

    ASSERT_EQ(2, windows.size());
    ASSERT_STREQ("2021-05-17 12:00:00.000000 (TDB)", windows[0].GetStartDate().ToTDB().ToString().c_str());
    ASSERT_STREQ("2021-05-17 19:34:33.699813 (UTC)", windows[0].GetEndDate().ToString().c_str());
    ASSERT_STREQ("2021-05-18 04:17:40.875540 (UTC)", windows[1].GetStartDate().ToString().c_str());
    ASSERT_STREQ("2021-05-18 12:00:00.000000 (TDB)", windows[1].GetEndDate().ToTDB().ToString().c_str());
```

## Site Frame
```C++
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
    IO::SDK::Sites::Site s{123456, "S1", IO::SDK::Coordinates::Geodetic(2.2 * IO::SDK::Constants::DEG_RAD, 48.0 * IO::SDK::Constants::DEG_RAD, 0.0), earth};
    auto id = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_S1_TOPO", 1);
    ASSERT_EQ(1522456, id[0]);

    auto name = IO::SDK::DataPoolMonitoring::Instance().GetStringProperty("FRAME_1522456_NAME", 1);
    ASSERT_STREQ("S1_TOPO", name[0].c_str());

    auto classVal = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_1522456_CLASS", 1);
    ASSERT_EQ(4, classVal[0]);

    auto classid = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_1522456_CLASS_ID", 1);
    ASSERT_EQ(1522456, classid[0]);

    auto centerid = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("FRAME_1522456_CENTER", 1);
    ASSERT_EQ(522456, centerid[0]);

    auto spec = IO::SDK::DataPoolMonitoring::Instance().GetStringProperty("TKFRAME_1522456_SPEC", 1);
    ASSERT_STREQ("ANGLES", spec[0].c_str());

    auto relative = IO::SDK::DataPoolMonitoring::Instance().GetStringProperty("TKFRAME_1522456_RELATIVE", 1);
    ASSERT_STREQ("IAU_earth", relative[0].c_str());

    auto frameAngles = IO::SDK::DataPoolMonitoring::Instance().GetDoubleProperty("TKFRAME_1522456_ANGLES", 3);
    ASSERT_DOUBLE_EQ(-0.038397, frameAngles[0]);
    ASSERT_DOUBLE_EQ(-0.733038, frameAngles[1]);
    ASSERT_DOUBLE_EQ(3.1415926535897931, frameAngles[2]);

    auto axes = IO::SDK::DataPoolMonitoring::Instance().GetIntegerProperty("TKFRAME_1522456_AXES", 3);
    ASSERT_EQ(3, axes[0]);
    ASSERT_EQ(2, axes[1]);
    ASSERT_EQ(3, axes[2]);

    auto units = IO::SDK::DataPoolMonitoring::Instance().GetStringProperty("TKFRAME_1522456_UNITS", 1);
    ASSERT_STREQ("RADIANS", units[0].c_str());
```