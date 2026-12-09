# SMLMData API overview

SMLMData (0.7.2 and later) is a container: it holds no code of its own, loads SMLMCore and SMLMio,
and exports every name SMLMData 0.7.1 exported. `using SMLMData` gives exactly those names.

## Where each name lives

- **SMLMCore** (types and operations): `AbstractEmitter`, `AbstractCamera`, `AbstractSMLD`, `SMLD`
  (an alias of `AbstractSMLD`), `AbstractSMLMConfig`, `AbstractSMLMInfo`, `Emitter2D`, `Emitter3D`,
  `Emitter2DFit`, `Emitter3DFit`, `IdealCamera`, `SCMOSCamera`, `SingleROI`, `ROIBatch`, `BasicSMLD`,
  `pixel_to_physical`, `physical_to_pixel`, `physical_to_pixel_index`, `compute_bin_edges`,
  `get_pixel_centers`, `@filter`, `filter_frames`, `filter_roi`, `emitter_ndims`, `cat_smld`,
  `merge_smld`.
- **SMLMio** (SMITE files): `SmiteSMD`, `SmiteSMLD`, `load_smite_2d`, `load_smite_3d`, `save_smite`.
  Each has a docstring (`?load_smite_2d`); the SMITE format and its units are described in SMLMio's
  manual, https://JuliaSMLM.github.io/SMLMio.jl/stable.
- **SMLMData** itself: only `api_overview()` (not exported), which returns this text followed by
  SMLMCore's overview.

Every name is the owning package's object (`SMLMData.BasicSMLD === SMLMCore.BasicSMLD`). Extend
the owner's function either way: `SMLMData.emitter_ndims(::Type{<:MyEmitter}) = 3` adds a method
to `SMLMCore.emitter_ndims`.

## Units and conventions

Lengths are in µm; pixel (1, 1) is the top-left pixel, centered at half a pixel from the camera's
origin. SMITE files store `X`, `Y`, `X_SE`, `Y_SE` in pixels; the SMITE loaders convert them to µm
and `save_smite` converts back.

## Changes from 0.7.1

Names, types and fields are unchanged. Behavior changes where SMLMCore and SMLMio (0.1.0 and
0.1.1) fixed bugs (see their CHANGELOG.md files):

- `merge_smld(...; adjust_frames, adjust_datasets)` leaves its inputs unchanged. With
  `adjust_datasets`, datasets of each input move past all earlier inputs' datasets and
  `n_datasets` is the total; without it, `n_datasets` is the largest input's.
- `cat_smld` / `merge_smld` refuse cameras that differ in any field (calibration included); with
  one input they return a new SMLD.
- `physical_to_pixel_index` uses half-open pixels: `x = 0` is pixel 1.
- `ROIBatch`: `adapt` moves only `data`; bad arguments throw `ArgumentError` or
  `DimensionMismatch`.
- `@filter` conditions may use the caller's variables and functions (`photons > threshold`): a
  name is the emitter's property if it has one, else the caller's variable (`$name` reads the
  variable). A condition that assigns (`dataset = 1`, `e.x = 0`) throws `ArgumentError`.
- `IdealCamera` / `compute_bin_edges` throw `ArgumentError` for a pixel range starting anywhere
  but 0 or 1 (0.7.1 put it at 0 µm); build a crop from its pixel edges.
- `SCMOSCamera` promotes mixed number types; a whole-number value or pixel edge that does not fit
  a camera's number type throws `InexactError` or `OverflowError`; cameras with no pixels display.
- `filter_roi` warns once per session for a range bound other than whole numbers in steps of 1;
  results are unchanged (pass a tuple).
- `merge_smld` throws where a count or a renumbered frame or dataset does not fit its type (0.7.1
  could wrap or round it).
- SMITE loaders return µm (SMITE stores pixels); `save_smite` writes pixels and the camera's
  `XSize`, `YSize`, `PixelSize`, `NDims`, takes any `AbstractSMLD`, and its files load again.
  A file without `PixelSize` needs `pixel_size = ...`.
- Files written by 0.7.1's `save_smite` lack `XSize`, `YSize` and `PixelSize`; the loaders refuse
  them with an `ArgumentError`. Their `X`/`Y` are µm if the SMLD was built in Julia, SMITE pixels
  if it was loaded from a SMITE file.
- `save_smite` refuses (`ArgumentError`, nothing written) emitter values that are not `Float32` or
  `Float64` and `frame`, `dataset`, `track_id`, `n_frames`, `n_datasets` that are not integers of
  at most 2^53; 0.7.1 wrote integer and complex emitter values and saved a `missing` or `Float16`
  `z` without `Z`. A `z` mixing `Float32` and `Float64` now saves its `Z`. The saved file is new
  (written beside the old one, then renamed over it).
- Julia 1.10 or later.

## Installing beside SMLMCore or SMLMio

SMLMCore and SMLMio cannot be installed beside SMLMData 0.7.1 or earlier. With SMLMData 0.7.2 or
later they install together and share every type. New code can depend on SMLMCore (types only) or
SMLMio (files) directly.

## Saved results

JLD2 files written under SMLMData 0.7.1 load with SMLMData loaded (JLD2 finds each type through
SMLMData's name). Files written from 0.7.2 on record SMLMCore or SMLMio names: they load with
SMLMData 0.7.2, or with the owning packages loaded, and do not load as the same types under
SMLMData 0.7.1.
