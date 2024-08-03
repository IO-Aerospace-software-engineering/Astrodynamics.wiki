IO SDK.Net needs data files named kernels, frames definition, digital shapes or leapseconds file.

These data files can be found from this [page](https://naif.jpl.nasa.gov/naif/data_generic.html).

To extend or update capabilities you can download new kernels from previous link and copy paste new kernels in the folder of your choice.

Then you can load recursively these data file with this command :

```C#
API.Instance.LoadKernels(new DirectoryInfo("/home/spacer/Sources/SDK.Net/IO.Astrodynamics.Tests/Data/SolarSystem"));
```