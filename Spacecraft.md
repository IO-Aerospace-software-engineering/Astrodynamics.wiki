## Get spacecraft payload informations
```C++
IO::SDK::Body::Spacecraft::Payload payload("sn1", "payload1", 123.5);

auto payloadName = payload.GetName().c_str();
auto payloadSerialNumber = payload.GetSerialNumber().c_str();
double payloadMass = payload.GetMass();
```