---
layout: default
permalink: /
---

# Preliminaries

This document is the specification for the TRX file format. It describes
the structure of a TRX file and its components. For documentation of TRX,
including specific language implementations and example usage, please
visit the [TRX main webpage](https://tee-ar-ex.github.io)

# General structure
- (Un)-Compressed Zip File or simple folder architecture
    - File architecture describes the data
    - Each file basename is the metadata’s name
    - Each file extension is the metadata’s dtype
    - Each file dimension is in the value between basename and metadata,  1-dimension array do not have to follow this convention for readability
- All arrays have a C-style memory layout(row-major)
- All arrays have a little-endian byte order
- Compression is optional
    - use ZIP_STORE, if compression is desired use ZIP_DEFLATE
    - Compressed TRX files will have to be decompressed before being loaded

# Storage backends
The TRX data model (header, positions, offsets, dpv, dps, groups, dpg and the accepted datatypes below) is separate from the container that stores it. The zip file or folder described above is the reference container, and the only one used to exchange TRX files.

- Every implementation must read and write the reference container
- An implementation may also read and write other containers (backends), for example a spatially chunked store for partial or remote reads
- A backend must keep the whole data model, so that reference container → backend → reference container gives back the same TRX:
    - The header, verbatim
    - Every array with its shape and datatype, including float16 and bit
    - Streamline order: on read, streamline `i` is `positions[offsets[i]:offsets[i+1]]`, and dpv rows follow positions, whatever order the backend stores vertices in
    - Group names and indices, and dpg entries that are absent from some groups (absent stays absent, not filled)
- A backend that cannot keep a component must refuse to write it, not store an approximation
- Capabilities beyond the data model (spatial queries, multi-resolution levels, remote partial reads) are optional; an implementation that offers one through its API reports an error when the container in use does not support it
- A backend container uses its own extension or marker and is never named `.trx`

# Header
Only (or mostly) for use-readability, read-time checks and broader compatibility.

- Dictionary in JSON
    - VOXEL_TO_RASMM (4 lists of 4 float, 4x4 transformation matrix)
    - DIMENSIONS (list of 3 uint16)
    - NB_STREAMLINES (uint32)
    - NB_VERTICES (uint64)

# Arrays

## positions.3.float16
- Written in world space(RASMM)
    - Like TCK file
- Should always be a float16/32/64
    - Default could be float16
- As contiguous 3D array(NB_VERTICES, 3)

## offsets.uint64
- Should always be a uint32/64
- Where is the first vertex of each streamline, starts at 0
- Two ways of knowing how many vertices there are:
    - Check the header
    - Positions array size / dtypes / 3
- Includes a final sentinel value equal to `NB_VERTICES`, so that all streamlines lengths can be calculated as the differences between consecutive elements of the array(ediff1d in numpy).

## dpv (data_per_vertex)
- Always of size (NB_VERTICES, 1) or (NB_VERTICES, N)

## dps (data_per_streamline)
- Always of size (NB_STREAMLINES, 1) or (NB_STREAMLINES, N)

# Groups
Groups are tables of indices that allow sparse & overlapping representation(clusters, connectomics, bundles).
- All indices must be 0 =< id < NB_STREAMLINES
- Datatype should be uint32
- Allow to get a predefined streamlines subset from the memmaps efficiently
- Variables in sizes

## dpg (data_per_group)
- Each folder is the name of a group
- Not all metadata have to be present in all groups
- Always of size (1,) or (N,)

## Accepted extensions (datatype)
- int8/16/32/64
- uint8/16/32/64
- float16/32/64
- bit (for binary/boolean array)

# Example structure
```bash
example.trx
├── dpg
│   ├── AF_L
│   │   ├── mean_fa.float16
│   │   ├── shuffle_colors.3.uint8
│   │   └── volume.uint32
│   ├── AF_R
│   │   ├── mean_fa.float16
│   │   ├── shuffle_colors.3.uint8
│   │   └── volume.uint32
│   ├── CC
│   │   ├── mean_fa.float16
│   │   ├── shuffle_colors.3.uint8
│   │   └── volume.uint32
│   ├── CST_L
│   │   └── shuffle_colors.3.uint8
│   ├── CST_R
│   │   └── shuffle_colors.3.uint8
│   ├── SLF_L
│   │   ├── mean_fa.float16
│   │   ├── shuffle_colors.3.uint8
│   │   └── volume.uint32
│   └── SLF_R
│       ├── mean_fa.float16
│       ├── shuffle_colors.3.uint8
│       └── volume.uint32
├── dpv
│   ├── color_x.uint8
│   ├── color_y.uint8
│   ├── color_z.uint8
│   └── fa.float16
├── dps
│   ├── algo.uint8
│   ├── algo.json
│   ├── clusters_QB.uint16
│   ├── commit_colors.3.uint8
│   └── commit_weights.float32
├── groups
│   ├── AF_L.uint32
│   ├── AF_R.uint32
│   ├── CC.uint32
│   ├── CST_L.uint32
│   ├── CST_R.uint32
│   ├── SLF_L.uint32
│   └── SLF_R.uint32
├── header.json
├── offsets.uint64
└── positions.3.float16
```
