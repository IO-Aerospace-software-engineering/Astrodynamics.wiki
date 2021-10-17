# Introduction

IO SDK is an astrodynamic framework based on the JPL Spice framework.

# Installation
## Download SDK
Download the latest Linux or Windows release :
[Releases](https://github.com/IO-Aerospace-software-engineering/SDK/releases)

At this stage we assume that you have mastered your development environment but if you need some advises we can suggest you these approches :
- [Cross plateform development](https://code.visualstudio.com/docs/cpp/cmake-linux)
- [Linux development](https://code.visualstudio.com/docs/cpp/config-linux)
- [Windows development](https://code.visualstudio.com/docs/cpp/config-mingw)

In this quick start we suggest you to use [cross plateform approach](https://code.visualstudio.com/docs/cpp/cmake-linux) with CMake.

## Install the SDK on Linux

1. Create a cmake project

2. Extract **Includes** folder from archive IO-Toolkit-Linux-vx.x.xx-x to the root folder.

3. Extract **Data** and **Templates** folders from archive IO-Toolkit-Linux-vx.x.xx-x to your executable build folder.

4. You should have :
    ```
    SdkProject
        | Includes
        | build
           | Data
           | Template
    ```
5. Copy **libIO.SDK.so<span>** to /usr/lib/

## Install the SDK on Windows

1. Create a cmake project

2. From the dll package you just downloaded
   - Copy **Includes** folder at the root of the project
   - Copy **IO.SDK.dll** and **IO.SDK.lib** in the build folder and in the Debug folder
   - Copy folders : **Data** and **Template** in the Debug folder\ 

    You should have a folder tree like below

    ```
    SdkProject
        | Includes
        | build
            | IO.SDK.dll
            | IO.SDK.lib
            | Debug (generated after the first compile and run)
                | Data
                | Template
                | IO.SDK.dll
                | IO.SDK.lib
    ```


## Use the SDK

In this example we will create a small program that will compute ISS orbital period from TLE(two lines elements), earth Hill sphere and angle between two vectors. 

1. Ensure your CMake projet contains at least these parameters :
    ```CMAKE
    cmake_minimum_required(VERSION 3.18.0)
    project(MyApp VERSION 0.1.0)

    project (MyApp C CXX)

    set(CMAKE_C_STANDARD 99)
    set(CMAKE_CXX_STANDARD 17)
    set(CMAKE_POSITION_INDEPENDENT_CODE ON)
    set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)

    add_executable(MyApp main.cpp)

    include_directories(${CMAKE_SOURCE_DIR}/Includes)

    if (MSVC)
        target_link_libraries(MyApp IO.SDK.dll)
    elseif(UNIX)
        target_link_libraries(MyApp libIO.SDK.so)
    endif ()
    ```

2. Create a main.cpp file in project root folder.

3. Create program in main.cpp file :
    ```C++
    #include <memory>
    #include <iostream>
    #include <string>

    //IO SDK headers to include
    #include <TLE.h>
    #include <Vector3D.h>
    #include <CelestialBody.h>    

    int main(int, char **)
    {
        //1. Compute ISS orbital period from two lines elements
        auto sun = std::make_shared<IO::SDK::Body::CelestialBody>(10, "sun");
        auto earth = std::make_shared<IO::SDK::Body::CelestialBody>(399, "earth", sun);
        std::string lines[3]{"ISS", "1 25544U 98067A   21020.53488036  .00016717  00000-0  10270-3 0  9054", "2 25544  51.6423 353.0312 0000493 320.8755  39.2360 15.49309423 25703"};
        IO::SDK::OrbitalParameters::TLE tle(earth, lines);

        double period = tle.GetPeriod().GetSeconds().count();
        std::cout << "ISS orbital period is :" << period << std::endl;

        //2. Get the Earth Hill sphere
        double hillSphereRadius = earth->GetHillSphere();
        std::cout << "the earth Hill sphere radius is :" << hillSphereRadius << std::endl;

        //3. Compute angle between two vectors
        IO::SDK::Math::Vector3D v1(1.0, 0.0, 0.0);
        IO::SDK::Math::Vector3D v2(0.0, 1.0, 0.0);
        std::cout << "Angle between v1 and v2 is :" << v1.GetAngle(v2) << std::endl;
    }
    ```
4. Run your application, you should have these outputs :
    ```CMD
    ISS orbital period is :5576.68
    the earth's Hill sphere radius is :1.4716e+09
    Angle between v1 and v2 is :1.5708
    ```
    Remark : All values are expressed in international system of units (meter, second, radian, m/s, ...)

# Standards
## System of units
All inputs and outputs values are expressed in [international system of units](https://en.wikipedia.org/wiki/International_System_of_Units)

## Identifying object
In IO SDK an object could be a celestial body, a spacecraft, an instrument and some methods require object id to perform operation.

Identifying rules are based on [NAIF ID codes](https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/C/req/naif_ids.html#NAIF%20Object%20ID%20numbers)

### Barycenters
* 0           'SOLAR_SYSTEM_BARYCENTER'
* 0           'SSB'
* 0           'SOLAR SYSTEM BARYCENTER'
* 1           'MERCURY_BARYCENTER'
* 1           'MERCURY BARYCENTER'
* 2           'VENUS_BARYCENTER'
* 2           'VENUS BARYCENTER'
* 3           'EARTH_BARYCENTER'
* 3           'EMB'
* 3           'EARTH MOON BARYCENTER'
* 3           'EARTH-MOON BARYCENTER'
* 3           'EARTH BARYCENTER'
* 4           'MARS_BARYCENTER'
* 4           'MARS BARYCENTER'
* 5           'JUPITER_BARYCENTER'
* 5           'JUPITER BARYCENTER'
* 6           'SATURN_BARYCENTER'
* 6           'SATURN BARYCENTER'
* 7           'URANUS_BARYCENTER'
* 7           'URANUS BARYCENTER'
* 8           'NEPTUNE_BARYCENTER'
* 8           'NEPTUNE BARYCENTER'
* 9           'PLUTO_BARYCENTER'
* 9           'PLUTO BARYCENTER'
* 10          'SUN'

### Planets and moons
> Planet id = barycenter id * 100 + 99   
> Earth id = 3 * 100 + 99 = 399

> Moon id = barycenter id * 100 + 1   
> Moon id = 3 * 100 + 1 = 301

### Spacecrafts
Spacecraft id must be a **negative number**.  
Don't use spacecraft id already used : https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/C/req/naif_ids.html#Spacecraft

# Data
IO SDK is provided with data files named kernels, frames definition, digital shapes or leapseconds file.

Default data allow you to work with solar system barycenters based on DE440s ephemeris, Earth ITRF93 and the moon.

You can extend SDK capabilities to other bodies by adding more kernels from this [page](https://naif.jpl.nasa.gov/naif/data_generic.html).

To extend or update capabilities you can download new kernels from previous link and copy paste new kernels in yourproject/Data/SolarSytem/

DE440s ephemeris provided with the SDK is time limited from 1849 DEC 26 00:00:00.000 ET  to 2150 JAN 22 00:00:00.000 ET



