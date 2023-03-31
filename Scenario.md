# Scenario
## Definition
A scenario is like a container which holds all necessary data to run a simulation.

A scenario is defined by a name and an UTC time window.

It contains:

* Spacecrafts
  * Engines
  * Fuel tank
  * Instruments
  * Maneuvers
  * ...
* Launch sites & sites
* Constraints :
  * Distances
  * Occultations
  * Illumination
  * Body visibility from site
  * In field of view
  * Launch parameters

## Example

I want to know when the moon is visible from ground station between 19-FEB-2023 and 20-FEB-2023.
```C++
IO::SDK::Time::Window<IO::SDK::Time::UTC> window(IO::SDK::Time::UTC("2023-02-19T00:00:00"),
                                                     IO::SDK::Time::UTC("2023-02-20T00:00:00"));
    IO::SDK::Scenario scenario("scenarioDistance", window);
    auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10);
    auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, sun);
    auto moon = std::make_shared<IO::SDK::Body::CelestialBody>(301, earth);

    //Position virtual station on same location as DSS-13 at local noon
    IO::SDK::Sites::Site s{399113, "FK_DSS-13",
                           IO::SDK::Coordinates::Geodetic(-116.7944627147624 * IO::SDK::Constants::DEG_RAD, 35.2471635434595 * IO::SDK::Constants::DEG_RAD, 1070.0), earth};

    scenario.AddCelestialBody(*sun);
    scenario.AddCelestialBody(*earth);
    scenario.AddCelestialBody(*moon);

    scenario.AddSite(s);

    auto constraint = IO::SDK::Constraints::Parameters::BodyVisibilityFromSiteParameters(s, *moon, IO::SDK::AberrationsEnum::None);
    scenario.AddBodyVisibilityConstraint(&constraint);
    scenario.Execute();

    auto constraints = scenario.GetBodyVisibilityFromSiteConstraints();
    auto res = *constraints[&constraint];
    
    //You can read the first result here :
    res[0].GetStartDate().ToTDB().ToString();
    res[0].GetEndDate().ToString();
```
You should obtain these results : 

"2023-02-19 14:33:27.641498 (TDB)"

"2023-02-20 00:00:00.000000 (UTC)" <-- This is the end of the scenario
