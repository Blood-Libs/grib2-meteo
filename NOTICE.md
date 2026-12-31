# NOTICE

`grib2_meteo` (`Blood-Libs/grib2-meteo`) is an independent, clean-room pure Blood
implementation of the WMO FM 92 GRIB Edition 2 (GRIB2) meteorological grid binary format,
featuring zero-allocation message/submessage streaming, zero-allocation grid coordinate
iterators, zero-allocation value unpacking (`Template 5.0`, `5.2`, `5.3`, `5.4`), and a
WMO-compliant `Grib2Writer`.

## Upstream Reference Studied

- **Project:** `noritada/grib-rs` (crate `grib` `0.21.2`)
  - **Repository:** <https://github.com/noritada/grib-rs>
  - **Commit SHA studied:** `0e8bb2df3329691f324fc92ba75970c23c3e26ce` (v0.21.2)
  - **Original Author:** Noritada Kobayashi
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **WMO Manual on Codes (WMO-No. 306), Volume I.2, Part B — FM 92 GRIB Edition 2:**
  - Section 0 (Indicator Section, 16 octets, `"GRIB"` magic, discipline, edition 2, 64-bit length)
  - Section 1 (Identification Section: originating centre/subcentre, master/local tables, reference time)
  - Section 2 (Local Use Section, optional)
  - Section 3 (Grid Definition Section: Templates `3.0` Latitude/Longitude, `3.10` Mercator,
    `3.20` Polar Stereographic, `3.30` Lambert Conformal Conic, `3.40` Gaussian Lat/Lon,
    Earth shape Code Table 3.2, scanning modes Flag Table 3.4, WMO sign-magnitude integers)
  - Section 4 (Product Definition Section: Templates `4.0`, `4.1`, `4.8`, `4.9`, fixed surfaces)
  - Section 5 (Data Representation Section: Templates `5.0` Simple Packing, `5.2` Complex Packing,
    `5.3` Complex Packing + 1st/2nd-order Spatial Differencing, `5.4` IEEE Floating Point 32/64-bit)
  - Section 6 (Bit-Map Section: Code Table 6.0 indicators `0`, `254`, `255`)
  - Section 7 (Data Section: big-endian bitstream packing & unpacking)
  - Section 8 (End Section, `"7777"` 4-octet terminator)

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
