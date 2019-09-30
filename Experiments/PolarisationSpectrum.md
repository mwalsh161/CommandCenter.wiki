# PolarisationSpectrum

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BExperiments/%40PolarisationSpectrum/PolarisationSpectrum.m "repo")
```
PolarisationSpectrum Measures spectra at specified rotations of a motorised HWP or polariser to
                     give polarisation dependent spectra
 Data structure for Nangles polarisation angles measured:
 data: angle - 1 x Nangles struct array with fields
               intensity - measured intensity at each pixel
               wavelength - vector of wavelengths for each pixel value
               err - error that occured at the experiment
 meta: prefs - PolarisationSpectrum prefs
       position - stage position for measurement
       angles - vector of angles corresponding to each of the data.angle
       volatile - 1 x Nangles struct containing the data that fluctuates from spectrum to spectrum
       spec_meta - struct containing the data that should not change from spectrum to spectrum (will error & stop if it changes)
       diamondbase - diamondbase data
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
