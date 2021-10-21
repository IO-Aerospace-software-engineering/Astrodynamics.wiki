## Get RADec informations
```C++
IO::SDK::Coordinates::RADec radec(1.0, 2.0, 3.0);

double radecRA = radec.GetRA();
double radecDec = radec.GetDec();
double radecRange = radec.GetRange();
```