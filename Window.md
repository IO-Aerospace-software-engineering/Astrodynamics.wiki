## Get duration in hours
```C++
IO::SDK::Time::TDB tdb("2021-01-01 12:00:00 TDB");
IO::SDK::Time::TDB tdb2("2021-01-03 12:00:00 TDB");

IO::SDK::Time::Window<IO::SDK::Time::TDB> w(tdb, tdb2);
double durationInHours = w.GetLength().GetHours().count();
```

## Get end date as string
```C++
IO::SDK::Time::TDB tdb("2021-01-01 12:00:00 UTC");
IO::SDK::Time::TimeSpan ts(72.0h);

IO::SDK::Time::Window<IO::SDK::Time::TDB> w(tdb, ts);
std::string endDate = w.GetEndDate().ToString().c_str());
```

## Check if two windows intersect
```C++
IO::SDK::Time::TDB tdb("2021-01-01 12:00:00 TDB");
IO::SDK::Time::TDB tdb2("2021-01-03 12:00:00 TDB");
IO::SDK::Time::TDB tdb3("2021-01-05 12:00:00 TDB");

IO::SDK::Time::Window<IO::SDK::Time::TDB> w(tdb, tdb2);
IO::SDK::Time::Window<IO::SDK::Time::TDB> w2(tdb, tdb2);

bool firstIntersectsSecond = w.ItIntersects(w2); // true
bool secondIntersectsFirst = w2.ItIntersects(w); // true

IO::SDK::Time::Window<IO::SDK::Time::TDB> w3(tdb2, tdb3);

bool firstIntersectsSecond = w2.ItIntersects(w3); // false
bool secondIntersectsFirst = w3.ItIntersects(w2); // false
```