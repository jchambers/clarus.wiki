# Rez

`Rez` and `DeRez` still ship with mac OS (Xcode?), but it's not clear for how long that will be true.

A definition of the `rez` language can be found in Appendix C of ["Building and Managing Programs in MPW"](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxtYWNpbnRvc2hwcm9ncmFtbWVyc3dvcmtzaG9wfGd4OjIwYWM3NjhjMGZhOWU4ZjQ). Resource type definitions can be found in the `RIncludes` directory of "Universal Interfaces" or the "Interfaces and Libraries" section of MPW (I can't find copies of either on Apple's site, but both are still floating around the internet at large). They still work with Rez, but may need some options defined.

An example invocation of `DeRez` for extracting resources—with type definitions—from [Glider Pro](https://github.com/softdorothy/glider_pro):

```sh
RIncludes=/path/to/RIncludes DeRez -useDF \
    -d cicn_RezTemplateVersion=0 \
    -d crsr_RezTemplateVersion=0 \
    -d ALRT_RezTemplateVersion=0 \
    -d DLOG_RezTemplateVersion=0 \
    -d WIND_RezTemplateVersion=0 \
    /path/to/Glider.rsrc \
    Dialogs.r Icons.r MacTypes.r MacWindows.r Sound.r Types.r > Glider.r
```