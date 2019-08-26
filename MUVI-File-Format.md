### Motivation

Ideally, volumetric data would be stored in a standard format such as HDF5.
Unfortunately, for performance reasons this is not ideal: in practice the read speed of HDF5 files in insufficient for real-time playback of reasonably sized volumes (e.g., 512^3). 

As an alternative, we developed a stripped down data format using the standard Blosc compressor (http://blosc.org/).
This format is pretty simple: it includes some basic binary information about the size, type, and number of volumes, a JSON formatted metadata header (used for distortion correction, scaling, etc.), and the raw data as compressed blocks of Blosc data.
The current reader/writer only works with individual volumes with uncompressed size 2GB or less in size (e.g. two channel images up to 1024^3), although the format is designed to support larger volumes in the future.
Note that this limitation is only for a single frame in time; complete movies may be up to 2^64 bytes in size.

*Note: Although in principle volumes may be of any size, powers of 2 are recommended for each axis whenever possible.  This is especially true for width and height; graphics cards may be slower or fail to display properly when different sizes are used.*

### Details

The file format is a mix of binary data and a text JSON header.
A byte-by-byte breakdown is below:

Location (bytes from start) | Type | Field | Description
---:|:--- | --- | ---
0 | `4 char` |  Magic number | `MUVI`
4 | `uint64` | Version | Should be `1`.
12 | `uint64` | Binary Offset | Location of binary data.  >= 8192 in standard writer to leave room for adding fields to JSON Header
20 | `uint64` | JSON Header Length | Length of JSON data in bytes
28 | `N char` | JSON Header | Metadata information in JSON format.  Assumed to be UTF-8 encoded, and total number of bytes indicated by previous field.
Binary Offset | `uint64` | Number of Volumes |
Binary Offset + 8 | `uint64` | Depth of Volume | in z
Binary Offset + 16 | `uint64` | Height of Volume | in y
Binary Offset + 24 | `uint64` | Width of Volume | in x
Binary Offset + 32 | `uint64` | Color Channels | typically 1, although other options supported
Binary Offset + 40 | `char` | Data Type | should be `u` (unsigned), `s` (signed), or `f` (float)
Binary Offset + 41 | `char` | Data Size | in bytes.  Should be `1`, `2`, or `4` for integer types, and `2`, `4`, or `8` for float types.  Typical data is `u1`; all other options should be considered experimental in the viewer at this time
Binary Offset + 42 | `uint64` | Volume 0 offset | Location of first volume
Binary Offset + 50 | `uint64` | Volume 1 offset | Location of second volume
... | ... | ... | (the total number of offsets indicated by "Number of Volumes")
Volume 0 offset | `uint64` | Volume 0 data length | Length of data of first volume (not including these 8 bytes).  Standard writer aligns data to 1024 byte edges, although this is not required
Volume 0 offset + 8 | `N char` | Volume 0 data | One or more blosc compressed data chunks.  If each volume is < 2 GB, there should only be a single chunk.  The length of each blosc compressed chunk can be determined from its header, see: https://github.com/Blosc/c-blosc/blob/master/README_HEADER.rst.  If a single chunk is present, the compressed length indicated by the blosc header should match the `uint64` which precedes the chunk.  If multiple chunks are present, they should be written sequentially with no padding between them.  *Note: multiple chunks are currently not supported in the reader/writer, although this feature will be added at a later date*
Volume 1 offset | `uint64` | Volume 1 data length |
Volume 1 offset + 8 | `N char` | Volume 1 data |
... | ... | ... | ...

