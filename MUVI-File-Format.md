### Motivation

Ideally, volumetric data would be stored in a standard format such as HDF5.
Unfortunately, for performance reasons this is not ideal: in practice the read speed of HDF5 files in insufficient for real-time playback of reasonably sized volumes (e.g., 512^3). 

As an alternative, we developed a stripped down data format using the standard Blosc compressor (http://blosc.org/).

### Details