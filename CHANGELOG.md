# Changelog

All notable changes to `grib2_meteo` (`Blood-Libs/grib2-meteo`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & WMO Binary Math (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `Grib2Error` covering framing, section ordering,
    sign-magnitude descriptors, template validation, bitmap consistency, buffer sizing, and writer errors.
  - WMO FM 92 sign-magnitude codecs (`decode_grib_i8`, `decode_grib_i16`, `decode_grib_i24`,
    `decode_grib_i32`, `decode_grib_int_bytes`, and matching encoders), checked `u64` arithmetic,
    and deterministic `pow2_f32` / `pow10_f64` / `inv_pow10_f32` scaling helpers.
- **Zero-Alloc Sections 0–8 Framing (`sections.blood`):**
  - Complete parsers for Section 0 (Indicator, Code Table 0.0 `Discipline`), Section 1 (Identification),
    Section 2 (Local Use), Section 3 (Grid Templates `3.0` Lat/Lon, `3.10` Mercator, `3.20` Polar
    Stereographic, `3.30` Lambert Conformal, `3.40` Gaussian, Code Table 3.2 `EarthShape`, Flag Table
    3.4 `ScanningMode`), Section 4 (Product Templates `4.0`, `4.1`, `4.8`, `4.9`, `FixedSurface`),
    Section 5 (Data Representation Templates `5.0`, `5.2`, `5.3`, `5.4`), Section 6 (Bit-Map `0`,
    `254` reuse, `255` none, O(1) `BitmapView`), Section 7 (Data), and Section 8 (`"7777"`).
  - Zero-allocation `@derive(Copy)` `Grib2MessageIter`, `SubMessageIter`, and flat `Grib2StreamIter`.
- **Zero-Alloc Grid Coordinate Iterators (`grid.blood`):**
  - `@derive(Copy)` `GridIndexIter` and `GridCoordIter` covering Templates `3.0`, `3.10`, `3.20`,
    `3.30`, and `3.40` (spherical & ellipsoidal projections + Legendre Newton-Raphson Gaussian solver).
- **Zero-Alloc Fast Value Decoders (`decoder.blood`):**
  - 64-bit MSB-aligned big-endian `BitReader` (`1..=32` bits) with fast unrolled paths for `0`, `8`,
    `10`, `12`, and `16` bits/value.
  - Zero-allocation `decode_values_into` for Templates `5.0`, `5.2`, `5.3` (1st/2nd-order spatial
    differencing), and `5.4` (IEEE 32/64-bit) plus `decode_ieee_f64_into` and `decode_values`.
- **WMO-Compliant GRIB2 Writer (`writer.blood`):**
  - `BitWriter` and `Grib2Writer` supporting multi-message / multi-submessage emission, all 5 Grid
    Templates, Product Templates `4.0`/`4.1`/`4.8`, Simple Packing `5.0`, IEEE `5.4`, automatic and
    explicit Section 6 bitmaps (`0`/`254`/`255`), patched 64-bit `total_length`, and `"7777"` end marker.
- **Verification Suite (`sections_tests.blood`, `decoder_writer_tests.blood`, `property_tests.blood`):**
  - 29 tests including pygrib/ecCodes projection reference tests, `grib-rs` decoding vectors,
    `@budget(max_heap_allocs: 0)` proofs across all templates and grid iterators, `std.Tape` property
    round-trips, and zero-trap fuzzing on arbitrary and mutated bytes.
