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
0.1.1) fixed bugs (see their CHANGELOG.md files). Some change results without an error (SMITE
positions, pixel indices on edges, `merge_smld` dataset numbers); some 0.7.1 calls now throw:

- `merge_smld(...; adjust_frames, adjust_datasets)` leaves its inputs unchanged. With
  `adjust_datasets`, datasets of each input move past all earlier inputs' datasets and
  `n_datasets` is the total; without it, `n_datasets` is the largest input's.
- `cat_smld` / `merge_smld` refuse cameras that differ in any field (calibration included); with
  one input they return a new SMLD.
- `physical_to_pixel_index` uses half-open pixels: `x = 0` is pixel 1, and a position on an edge
  is in the pixel that starts there (0.7.1 rounded half to even).
- `ROIBatch`: `adapt` moves only `data`; bad arguments throw `ArgumentError` or
  `DimensionMismatch`.
- `@filter` conditions may use the caller's variables and functions (`photons > threshold`): a
  name is the emitter's property if it has one, else the caller's variable (`$name` reads the
  variable). A condition whose value is an assignment (`dataset = 1`) or that assigns through `e`
  (`e.x = 0`) throws `ArgumentError` at macro expansion; another assignment binds a local and no
  longer changes the emitters. `return` decides that emitter; the data set is evaluated once.
- `IdealCamera` / `compute_bin_edges` throw `ArgumentError` for a pixel range starting anywhere
  but 0 or 1 (0.7.1 put it at 0 µm); build a crop from its pixel edges in µm,
  `IdealCamera(edges_x::Vector, edges_y::Vector)`.
- `SCMOSCamera` promotes mixed number types. A whole-number value, or an edge generated from a
  whole-number pixel size, that does not fit a camera's number type, or generated edges that are
  not finite and increasing, throw `InexactError` or `OverflowError`; a negative pixel count
  throws `ArgumentError`; cameras with no pixels display.
- `filter_roi` warns once per logger (once per session by default) for a range bound that is not
  an integer range in steps of 1 (`0.0:2.0` warns, `0:2` does not); results are unchanged (pass a
  tuple).
- `physical_to_pixel` with `Rational` arguments rounds once to `Float64` (0.7.1 twice).
- `merge_smld` throws where a count or a renumbered frame or dataset does not fit its type (0.7.1
  could wrap or round it).
- SMITE loaders return µm (SMITE stores pixels); `save_smite` writes pixels and the camera's
  `XSize`, `YSize`, `PixelSize`, `NDims`, takes any `AbstractSMLD`, and its files load again.
  A file without `PixelSize` needs `pixel_size = ...`. Row-vector fields load every localization;
  empty or per-dataset optional fields load with defaults (`metadata["smite_defaulted_fields"]`).
- After a filter, `save_smite` writes per-localization metadata fields (`PValue`, ...) by each
  emitter's file row, or drops them with a warning when emitters no longer match their rows.
- Files written by 0.7.1's `save_smite` lack `XSize`, `YSize` and `PixelSize` unless the SMLD's
  metadata held them; the loaders refuse them with an `ArgumentError`. Their `X`/`Y` are µm if the
  SMLD was built in Julia, SMITE pixels if it was loaded from a SMITE file (a file whose metadata
  supplied the fields loads, with `X`/`Y` read as pixels).
- `save_smite` refuses (`ArgumentError`, nothing written) emitter values that are not `Float32` or
  `Float64`, `frame`, `dataset`, `track_id` that are not integers of at most 2^53 in size,
  `n_frames`, `n_datasets` outside `0:2^53`, and a camera without square pixels of one size and
  finite edges; 0.7.1 wrote integer and complex emitter values and ignored the camera. A `z` mixing
  `Float32` and `Float64` saves as double (0.7.1 left `Z` out or wrote a cell array). A camera whose
  first edge is not 0 saves with a warning and loads back at 0. Counts and indices are written as
  doubles (0.7.1: int64). The saved file is new (written beside the old one, then renamed over
  it): the saver's, with the folder's default permissions; saving needs permission to create a
  file in the folder.
- Julia 1.10 or later; through SMLMio, MAT 0.10.3 and HDF5.jl 0.16.10 or later.

## Installing beside SMLMCore or SMLMio

SMLMCore and SMLMio cannot be installed beside SMLMData 0.7.1 or earlier. With SMLMData 0.7.2 or
later they install together and share every type. New code can depend on SMLMCore (types only) or
SMLMio (files) directly.

## Saved results

JLD2 files written under SMLMData 0.7.1 load with SMLMData loaded (JLD2 finds each type through
SMLMData's name). Files written from 0.7.2 on record SMLMCore or SMLMio names: they load with
SMLMData 0.7.2, or with the owning packages loaded, and do not load as the same types under
SMLMData 0.7.1. An SMLD that 0.7.1 loaded from a SMITE file holds positions in SMITE pixels (0.7.1
called them µm); load the SMITE file again with 0.7.2 for µm.
