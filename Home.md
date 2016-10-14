Welcome to the Siccuracy.extra wiki!

# Notes

Compiling source code with gfortran:

```
gfortran  -fpic -g -O2  -c  auxil.f95 -o auxil.o
gfortran  -fpic -g -O2  -c  converters.f95 -o converters.o
gfortran  -fpic -g -O2  -c  hetero.f95 -o hetero.o
gfortran  -fpic -g -O2  -c  impacc.f95 -o impacc.o
gfortran -shared -L/exports/applications/apps/SL7/R/3.2.2/lib64/R/lib -L/usr/local/lib64 -o Siccuracy.so auxil.o converters.o hetero.o impacc.o -L/exports/applications/apps/SL7/R/3.2.2/lib64/R/lib -lR
```