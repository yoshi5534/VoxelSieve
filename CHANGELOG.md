# Changelog

## Unreleased

- **Faster graphics card for the 3D view**: the 3D views ask the browser for the high-performance
  graphics card of computers with two, and "View settings" names the card the view renders on,
  so a view left on the integrated graphics shows.

- **No shadows on a slow graphics card**: the 3D view leaves out shadows and ambient occlusion
  when the browser draws without a graphics card or the first frames with them take too long,
  so the view keeps answering; the rest of the light stays. A note under the lighting says so
  and can draw them anyway (ADR 0043).

- **HDF5 and NeXus volumes** (ADR 0045): reconstructions in HDF5 files (`.h5`, `.hdf5`, `.nxs`)
  are imported with the HDF5 library, the largest volume or the one named by `dataset`, with the
  voxel size from the dataset's attributes where it has them (operation `import_hdf5`,
  `vs-sieve --dataset`). New dependency: `hdf5` (C library, deflate filter).

- **More scan formats** (ADR 0044): MetaImage (`.mhd`, `.mha`) and NRRD (`.nhdr`, `.nrrd`) files
  with their spacing and position, raw and gzip/zlib data in one or many files (operation
  `import_header_volume`); PNG slice stacks from a directory or ZIP archive (`import_png`); raw
  files of signed, 32-bit and float samples (`import_raw` `sample_type`, sidecar `format.dtype`,
  or the file name), kept with a value mapping as float TIFF stacks are. All of them open with
  one click through `open_scan`, and `vs-sieve` reads them.

- **Colours, light and video in the 3D view** (ADR 0043): sixteen colour maps in groups
  (perceptual maps such as inferno and cividis, material looks such as gold and jade, turbo, a
  diverging map and an own three-colour gradient), reversible, that colour every grey value
  between two markers dragged under the histogram; edge emphasis; per-material opacity and
  material palettes. Lighting with presets (studio, top light, dramatic, back light, flat) or by
  hand: key light direction (following the camera or fixed in the scene), fill and rim light,
  ambient light, highlights, soft shadows and ambient occlusion. Looks set curve, colours, light
  and background in one click. "Record video" makes a turntable, swing, orbit, cut sweep, zoom or
  flight through the saved views as MP4 (or WebM) up to 3840 × 2160, encoded by the browser.

- **Icons in the browser UI** (ADR 0042): stages, header, view modes, layers, analysis groups and
  cards, region tools and the file browser have icons from Lucide (ISC licence, the used icons
  copied into `resources/ui/icons.js`, no new dependency). Descriptions of analyses and groups
  are tooltips, and the key figures of a result are large numbers instead of a table.

- **Regions of a scan** (ADR 0041): draw a box, sphere or cylinder in the slice view, or take
  the inside of a CAD model, add or cut out solids and save the result as a named region of the
  scan (operation `define_region`). Regions show in the slice and 3D views and in the layer tree;
  the porosity analysis and the wall thickness take a `region` parameter and report only what
  lies in it (pores and zones by their centre, the porosity against the part volume inside the
  region; wall thickness only on the surface inside). The analyses column has one "Where" choice.
  An inspection zone of an order can name such a region (`"region": "Flange"`).

- **The analysis is one workspace** (ADR 0040): the stages Analysis, Results and View of the
  browser UI are one workspace with objects and layers on the left, the view in the middle and
  the analyses on the right. The analyses come in groups in the order of the work (prepare,
  segment, defects, geometry, reports and export, plugins) with their main settings on the card
  and their latest result in it; all results are under "History". What the views show is one
  model of layers for slice and 3D: the style of the grey values, one colouring (grey value,
  materials, nominal-actual deviation, wall thickness) and overlays (pores and loosened zones,
  now separately, other objects), each with its properties such as the pore list. The protocol
  column can be hidden.

- **Imports of TIFF stacks and other slow inputs touch the disk less**: the staging copy is held
  in memory as far as it fits into the memory budget and the free memory, and only the rest is
  written to a file and read back (all of it before),
  and level 1 is built from the bricks while pass 2 has them in memory instead of reading level 0
  back from disk. On a float TIFF ZIP of 768 x 768 x 1536 voxels the import wrote 2.3 GB instead
  of 4.0 GB and read no bricks back (2.0 GB before); the levels took 0.6 s instead of 4.7 s.
  With less memory, more of the copy goes to the file: 3.3 GB written with `--memory 2500`,
  4.0 GB with `--memory 800`. vs-sieve prints how much of the copy was in memory (ADR 0011).

- **Open a scan in one step** (ADR 0039): the browser UI starts with "Open a scan …". It finds
  out what the file is, creates a project next to the scan (or opens the one that has it), imports
  it without a form and shows the part in 3D. Detected or assumed values (size from the grey
  values, a missing voxel size) are shown for a check first; every import setting stays under
  "Import with settings …". New API and MCP methods `inspect_scan` and `open_scan`; the MCP
  prompt `first_look` uses them.

- **Raw files without a sidecar**: their size, sample type, byte order and header are read from
  the name ("part_512x512x400_16bit_0.05mm.raw") or detected in the grey values; without a voxel
  size, 1 mm is assumed with a warning instead of an error. `import_raw` also takes the sample
  type and byte order from the sidecar's `format` now, which it ignored before. The file browser
  lists .raw, .vol, .rec, .img, .bin and .dat files as raw data, and STL files as CAD models.

- **Suggested analyses**: above the 3D view and in the analysis stage, the analyses that suit
  the scan, each with its reason and a Run button: porosity and wall thickness for a part,
  material segmentation when the histogram shows several materials, the comparison with a CAD
  model next to the scan, battery cell inspection for a round part of several materials, fibre
  orientation for composites, beam hardening correction for cupping, the report after the
  porosity analysis. Their results are shown right away. API and MCP method `suggest_analyses`.

- **A test clicks through the browser UI**: the inspection of the sample part (new project,
  import, porosity, report, slice and 3D view, undo and redo) runs in a headless browser as the
  test `ui_smoke`, in CI with every pull request (ADR 0038). Playwright drives the browser; it is
  a tool of this test only.

- **A project that cannot be saved no longer blocks the program**: when writing `project.json`
  failed after a step (a full disk), every later call answered "Operation … is still running"
  until the program was started again, and the step was lost. The step now stays in the project,
  the status names the error under `save_error`, and the project is saved with the next change.

- **DICOM text in other character sets**: names and descriptions in ISO 8859-1 and the other
  character sets of DICOM are converted to UTF-8 when they are read. An import of a series with
  an umlaut in the component name failed at its end with "invalid UTF-8 byte". Text of any input
  that is not UTF-8 no longer makes the write of a result file fail: the byte is replaced.

- **One program per project** (ADR 0036): a second program that opened a project took its running
  step for an interrupted one and removed its files, for example an MCP server started while the
  browser UI was importing. A project is now locked while it is open; a second program gets
  "The project … is open in another VoxelSieve program", and `vs-gui --mcp` starts without a
  project instead of reopening that one.

- **A step that fails keeps the undone steps**: the steps taken back with undo were deleted as
  soon as a new step started, so a mistyped path in it lost them. They are now removed when the
  new step is done; after a failed one, redo brings them back.

- **Orders and plans are strict**: a key nothing reads in the sections of an inspection order
  that hold limits (`acceptance` with its zones, regions and reference volume, `wall_thickness`,
  `fibres`, `battery`) and in an inspection plan is now an error that names the key meant. Before,
  `max_pore_size` instead of `max_pore_size_mm` or `tolerence` in a plan dropped the limit and
  the part passed. A section named nearly like an evaluated one (`acceptence`) and a zone
  without any limit are errors too. The sections that describe the inspection stay free. The
  keys are listed in `docs/schema/inspection_order.schema.json` and
  `docs/schema/inspection_plan.schema.json`. **An order that carried an unused key in one of
  these sections is now rejected until the key is corrected or removed.**

- **Dimensions are checked**: dimensions of a raw volume whose product overflows (2³² × 2³² × 1)
  passed the size check and ended in "std::bad_alloc" or a crash of the MCP server; dimensions
  must now lie between 1 and 1 048 576 voxels per axis. A dataset whose `index.json` is damaged
  is reported as "Damaged dataset: …/index.json" with the reason.

- **An interrupted import in a project resumes** (ADR 0037): a step of an import that failed (a
  full disk, a share that went away) or was running when the program ended keeps its files; run
  again with the same parameters, or with "Resume" at the step in the UI, it continues from its
  journal instead of starting over. Any other step that runs removes the kept files. Plugins
  can mark their own operations with `OperationInfo::resumable`; the plugin API version is 6.

- **An import resumes only for the same input**: the journal now holds the path, size and time
  of the last change of the input. Another scan of the same size imported into the directory of
  an interrupted import continued it and mixed the bricks of both.

- **Projects keep the CAD model of a comparison**: `compare_cad` copies the model into the
  project, and the nominal wall thickness and the dimensional measurement read that copy. They
  failed once the file had moved and measured against a changed file without notice.

- **Files named inside files stay within the allowed directories**: the mesh of a region in an
  inspection order and the volume files of a gzipped XML project were read wherever they lay,
  also when the server was limited to some directories.

- **Safer against power cuts**: `project.json`, the index of a dataset and the journal of an
  import are flushed to the disk before they replace the old file, and a resumed import writes
  again the bricks whose files did not reach the disk.

- **Shorter answers over MCP**: `project_status`, `project_open`, `project_create`,
  `project_save_as`, `undo` and `redo` list each step with its id, operation, status, outputs
  and summary instead of all parameters and the telemetry, and every tool result comes without
  indentation. A project of six steps answered with 34 kB on each of these calls. The new
  method `step` returns one step in full.

- **Missing prerequisites run as steps of their own**: `compare_cad`, `compare_objects`,
  `measure_dimensions` and `wall_thickness` extract the surface first when the object has none,
  as a `surface` step in the protocol that later steps use; the answer names it under
  `preceded_by`. Before, the first three failed with "No surface available" and the wall
  thickness extracted a surface of its own on every run. Plugins declare such an input with
  `PortInfo::made_by`.

- **Reports without a porosity analysis**: `report` writes a report of the nominal-actual
  comparison, the wall thickness, the fibre orientation or the materials alone. An order with
  limits for pores still needs the porosity result.

- **Mistakes found before a step runs**: a path that does not exist and an inspection order
  with an unknown key are rejected before the step is made, so they leave no failed step in the
  protocol (`Operation::check`). A step that failed is no longer listed as active.

- **`--version`** in every tool. A build from a checkout calls itself by what git says, such as
  `0.7.0-12-g21fd9a5`, also as the MCP server and in reports, instead of 0.3.1.

- **Battery inspection of a part without an electrode stack**: a volume whose sections show at
  most one layer, such as a casting given by mistake, made the inspection fail with "Region
  outside dataset level 0"; it now finishes with the warning that no electrode stack was found
  and leaves the overhang out.

- **Packages ship every example order**: the P 203 order with its region mesh
  (`examples/inspection_order_p203.json`, `examples/regions/boss.stl`) and the 18650 battery order
  are installed under `share/voxelsieve/examples` with the others.

- **Options of the tools take the limits of the operations**: the options that set a parameter
  of an operation (`--min-pore`, `--zone-min`, `--materials`, `--strength`, `--order`, `--bits`,
  `--tolerance`, `--search-angle`, `--angles` and the others of `vs-porosity`, `vs-report`,
  `vs-segment`, `vs-denoise`, `vs-beam-hardening`, `vs-surface`, `vs-compare`, `vs-thickness`
  and `vs-battery`) are checked against the schema of that parameter. `vs-porosity --min-pore 0`
  or `--zone-min 1.5` ran with the value before; now it ends with "--min-pore must be at least
  1". A test keeps the defaults of the tools and of the GUI the same.

- **Limits that exclude the bound are checked**: a parameter declared as greater than zero (the
  strength of the denoising, the pitch of an import) accepted zero and negative values in the
  GUI and over MCP.

- **Plugins build against a package**: the release packages hold the headers and a CMake
  package (`find_package(VoxelSieve)`, target `VoxelSieve::voxelsieve`). A plugin now also
  exports `voxelsieve_plugin_build()`, which returns `VOXELSIEVE_PLUGIN_BUILD`: the standard
  library and the versions of OpenVDB and nlohmann/json it was built with. A plugin built with
  others is refused with a message that names both, instead of crashing when it is called.
  **Plugins need to be rebuilt with this function (plugin API 7).**

## 0.7.0 (2026-11-22)

- **Tools stay within `--memory` on Linux**: the brick cache gives the memory of evicted bricks
  back to the system after evicting a quarter of its budget, as glibc otherwise kept it in the heap
  of every thread. At 2048³ with `--memory 3000` vs-surface peaks at 2.9 instead of 3.4 GB,
  vs-thickness at 2.8 instead of 3.8 GB and vs-segment at 2.9 instead of 3.1 GB, at the same
  speed. vs-surface also needs one copy of each chunk less.

- **Porosity reads the scan half as often**: the voxels across a brick face come from the faces
  each brick leaves when it is read, not from reading the neighbouring brick again; the pore
  volumes and the material images are summed in the pass over the bricks that the part volume
  makes anyway. At 2048³ with `--memory 3000` on 4 cores the analysis reads 16.4 instead of
  34.5 GB of bricks and takes 39 instead of 67 s, with the same results.

- **Smaller porosity VDB output**: inside large pores `porosity.vdb` stores one tile per 8³ cell
  with the mean void fraction of the cell instead of a value per voxel; the walls of the pores
  keep the fraction of every voxel. At 2048³ (the phantom's cavity) the output phase took 5 s
  instead of 18 s and 2.9 instead of 3.9 GB, and the file 5 MB instead of 1.5 GB.

- **Training on large scans and on the GPU**: `tools/models/train_unet.py` and
  `train_denoiser.py` read their patches as they train, from raw volumes or directly from a
  dataset (`.vsieve`) and material volume, without a pass over the scan first; batches are made
  in a background thread, and training runs on CUDA or Apple's MPS when there is one
  (`--device`).

- **Command-line tools share their parsing**: every tool takes `--memory`, `--cache`, `--threads`
  and `--telemetry` and lists them the same way; a mistake on the command line prints the usage,
  other errors only their message. The options of the sieve in `vs-sieve` are made from the
  parameters of the import operations, so their checks, defaults and descriptions are the same
  in the GUI, over MCP and on the command line. `vs-beam-hardening --cache` is now the shared
  brick cache of all tools instead of a cache of its own.

- **Faster surface distance of large pores**: the distance of a pore to the surface and the gap
  between two pores (BDG P 203) are searched leaf by leaf of the pore, in parallel, instead of
  from every voxel of it: a cavity of 46 million voxels takes 0.4 s instead of six minutes,
  with the same results.

- **3D view down to level 0**: the 3D view of the GUI streams bricks of the finer levels into
  an atlas within a VRAM budget set in the view (512 MB by default), where the picture needs
  them, instead of one detail box of at most 256³. Empty space is skipped, the view keeps its
  WebGL context across re-renders and survives a lost one, and draws at half resolution while
  the camera moves (ADR 0035).

- **Beam hardening correction**: the operation `beam_hardening` and the tool `vs-beam-hardening`
  remove cupping and the dark streaks between dense or thick regions from a reconstructed scan
  and write a new dataset, without projections or a spectrum. Every slice across the rotation
  axis of a coarse level is projected again; the path lengths to the powers 2 and 3 are
  reconstructed and added with the weights that make the material most uniform. On synthetic
  scans of a cylinder with dense rods, less than 1 % of the contrast is left beside the noise. A
  simpler method scales the grey values by their depth below the surface, for one material when
  the rotation axis is unknown. Both report the material grey value by depth and the cupping
  before and after (`--measure` only measures it; ADR 0033).

- **Porosity after BDG P 203 in freely defined regions**: inspection zones are regions made of
  boxes, spheres, cylinders and closed meshes, minus excluded ones; in a project a region can be
  a mesh object, such as one drawn on the CAD model, and follows its pose. The new operation
  `inspection_regions` shows them as objects. The porosity analysis measures per pore the
  enclosing diameter, surface area, sphericity, compactness and distance to the surface, and the
  report evaluates the porosity key of the drawing (`porosity_key`, e.g. `PV7/ Øp3/ da0,3/
  UØp0,3`): porosity of the part, the region and a reference volume at its most porous spot,
  pore volume, diameters, shape, gap between pores, distance to the surface and pores to
  disregard, each with where it was found (ADR 0032, `examples/inspection_order_p203.json`).
  Porosity results written before need the analysis run again for these criteria.

- **Python package**: `pip install .` builds the package `voxelsieve`, with numpy access to
  datasets of any size (`ds[z0:z1, y0:y1, x0:x1]`, every resolution level, bricks one by one),
  datasets written from numpy arrays and memory-mapped raw files, your own processing brick by
  brick into a new dataset (`write_derived_dataset`), material labels as arrays, and projects
  that run every operation by id with its parameters, as the GUI does (`docs/python.md`,
  ADR 0031). Releases carry wheels for Linux, Windows and macOS (Python 3.12 and newer).

## 0.6.1 (2026-10-25)

- **Staging copy kept in memory on Windows**: the temporary copy of a TIFF stack is created as a
  temporary file, which Windows keeps in memory instead of writing it to disk while memory
  suffices. Written back during the brick pass, it had stalled that pass for half a minute with
  all cores idle, and it cost as many GB of disk writes as the copy holds.

- **More cores busy on large datasets**: threads waited on the system's memory management more
  than on each other. Material segmentation and the brick pass of the import reuse their work
  buffers from brick to brick instead of allocating and zeroing hundreds of MB for each, and
  bricks are read from disk in one piece instead of with two system calls per 512 voxels. On
  Windows, TBB's scalable allocator replaces the C runtime's heap in the whole process; the
  telemetry records which allocator was active. Segmentation of a 1024x1024x768 test scan spent
  4 s instead of 11 s in the kernel.

- **Wall thickness against the CAD model**: after a nominal-actual comparison (`compare_cad`,
  `compare_objects`), `wall_thickness` also measures the nominal thickness of the aligned model at
  every point of the surface, by the same method, and the deviation of the actual thickness from
  it, with statistics, the regions thinner or thicker than nominal and coloured views
  (`vs-thickness --nominal`). The 3D view shows the deviation, and the inspection order takes
  `nominal_tolerance_mm` and `max_area_outside_nominal_mm2` (ADR 0030).

- **Thickness map inside the part**: `wall_thickness` with `volume_map` (`vs-thickness
  --volume-map`) writes the local thickness of every material voxel, the diameter of the largest
  sphere inside the material that contains it, as a dataset with statistics, regions thinner or
  thicker than the limits and slices through the thickest spot. Convex edges count to the wall
  they bound. The slice view colours the material by it, and the report shows it and evaluates
  the thickest spot inside the part against the order's maximum (ADR 0030).

- **Learned models three to four times faster on the CPU**: the convolution keeps the sums of
  4 channels x 24 voxels in registers with AVX2 and FMA, chosen at run time on CPUs that have
  them (the portable kernel stays for the others), concatenations are read by the next
  convolution without being copied, and the feature maps of one tile are reused by the next
  instead of being freshly allocated and zeroed. The Me 163 U-Net segmented a 1020x780x420
  casting in 138 s instead of 493 s on four cores; a single voxel of 99 million changed class
  through the rounding of FMA.

- **Wall thickness**: the operation `wall_thickness` and the tool `vs-thickness` measure the wall
  thickness at every point of the part's surface, along the inward normal to the opposite face
  (ray, default) or as the largest inscribed sphere. Internal pores thin the wall they lie in.
  Statistics, histogram and the regions thinner than the minimum or thicker than the maximum wall
  go into `wall_thickness.json`, the coloured surface into `thickness.ply` and two views. The GUI
  shows the surface coloured by thickness in the 3D view, MCP clients get the prompt
  `wall_thickness_check`, and the report evaluates a `wall_thickness` section of the inspection
  order (minimum, maximum, tolerated area below the minimum). Out of core: only the surface mesh
  is held in memory (ADR 0030).

- **Faster porosity analysis**: the connected pores and the outside air are found by a parallel
  labelling of the voxels instead of one flood fill on one thread, the pore shells and pore
  volumes are computed in parallel, and the depth below the surface is kept at block resolution
  in a grid. On a 1020x780x420 casting the pore and zone phase took 2.2 s instead of 9.1 s on
  four cores, with the same result.

- **Coarser levels without waiting**: the import builds the coarser levels as a tree over the
  level-0 bricks, in parallel at every node, instead of level by level. A coarse brick no longer
  waits until the whole level before it is written, the bricks below it are read in parallel,
  and only level 0 is read back from disk. The levels are unchanged.

- **vs-phantom in parallel and in slabs**: the phantom is computed slab by slab on all cores and
  written as it goes, so it no longer needs the whole volume in memory.

- **Battery section images next to the can wall**: bright pixels within 0.5 mm of the housing
  outside the winding are taken for the bright fringe of the wall, strongest where the can bends
  at the bottom, instead of rows of particles in the outermost turn. A warning says how many.

- **Battery section images with fine layers and noise**: the particle threshold of each section
  image, and of each 2 mm band of a longitudinal section, lies at least six times the noise
  (measured along the layers) above the brightest 1 % of its electrode stack. Images that grow
  brighter along the cell no longer show their noise as thousands of particles; a warning says
  where the threshold was raised. Voids are dropped near and beyond the ends of the stack where
  more than 1 % of a cross-section's stack is as dark as gas. With
  layers fewer than six pixels apart the overhang is reported as not measured rather than read
  from the blur of two or three pixels.

## 0.6.0 (2026-10-23)

- **Battery images with many findings**: sections of findings are joined through a grid instead
  of comparing every pair, which kept one core busy for hours on large cells.

- **Faster ZIP reading from slow shares**: only the first handle on a ZIP archive compares every
  entry's local header with the central directory, and section images of battery cells check an
  unchanged archive once rather than once per cell. Each check reads a little of the whole
  archive; on a Windows drive seen from WSL, the repeated checks left the CPU idle.

- **Battery particles from section images**: bright and dark sections that overlap across the
  axis in neighbouring cross-sections are one finding, as long as all of them together. Tabs and
  welds that run through many cross-sections become one bright structure instead of a row of
  particles. The largest particle and void in `cells.csv` are the longest, as in the report.

- **Battery overhang, tabs and particles at the can**: a cathode end more than half of
  `max_end_deviation_mm` from its neighbouring layers in the same section, such as a tab bent
  over the winding, is left out of the overhang with the layers next to it; an anode end that is
  dark right at the cathode end is not resolved and no longer counts as zero overhang. Particles
  are looked for only inside the outermost turn, so the can wall at the ends is no longer one, and
  small bright pieces within a long bright structure count as part of it. New example order
  `examples/battery_order_18650.json` with the IEEE 1725 minimum overhang of 0.1 mm.

- **Battery overhang and voids on real cells**: layer ends more than `max_end_deviation_mm`
  (default 1 mm, `vs-battery --max-end-deviation`) from the median end of their edge, such as
  tabs and layers the tracking lost, are left out of the overhang with a warning, and an edge left
  with fewer layer ends than sections is reported as not measured. Voids are no
  longer looked for in the innermost turn of a winding, where folded separator next to the core
  looks like gas.

- **Battery cells from section images**: `vs-battery --images` and the operation
  `battery_images` inspect cylindrical cells handed over as PNG images of longitudinal sections
  and cross-sections, from a folder or a ZIP archive, one cell or all of them with a summary in
  `cells.csv`. The anode overhang comes from both halves of every longitudinal section. Cells
  whose anodes are as dark as the separator get their overhang from the band between
  neighbouring cathodes beyond the cathode ends; an end where the anode does not stand out is
  reported as not measured. Particles and voids are looked for only where the electrodes are,
  and long bright structures such as tabs are no longer counted as particles.

- **Battery cells**: the new tool `vs-battery` and operation `battery_inspection` inspect a
  cylindrical or stacked (pouch, prismatic) lithium-ion cell: housing diameter, roundness, dents
  and wall, the core, electrode layer count, pitch and gaps, the anode overhang at every edge
  layer by layer, foreign particles and gas voids, with sections as images. `battery_report`
  (`vs-battery --order`) writes a test report with an overhang chart and an assessment against
  the requirements of the order (`examples/battery_order.json`). `vs-battery --cell` writes
  synthetic cells with known geometry (ADR 0029).

- **Report for fibre composites**: the report step takes a material segmentation and a fibre
  orientation as well. The report then lists the materials with their shares and slices coloured
  by material, and the fibre families with direction, share and spread; a `fibres` section in
  the inspection order sets a direction tolerance and a share range per family, which count for
  the verdict. Sections after the results are numbered by what the report holds.

- **Fibre orientation**: the new operation `fibre_orientation` finds the direction of the fibres
  of a composite block by block from the structure tensor of the grey values, groups the blocks
  into fibre families (warp and weft of a fabric, the plies of a laminate) with their share and
  spread, and writes the orientation tensor, slices coloured by direction and a VDB file with the
  directions. With a material segmentation only the fibre bundles count (ADR 0028).

- **Porosity per material**: given a material segmentation, the porosity analysis compares each
  material with its own grey value, so the resin between the fibre bundles of a composite or a
  lighter insert is no longer taken for loosened zones. The material segmentation splits classes
  in the valley of the histogram when the peaks are clear, instead of by Otsu.

## 0.5.2 (2026-10-18)

- **Tool titles for MCP clients**: every MCP tool has a readable `title`, also in its
  annotations next to `readOnlyHint` and `destructiveHint`, as the Claude directory asks.

- **`~` and new directories for `vs-gui`**: a leading `~` in the directories, `--project` and
  `--plugins` stands for the home directory, and directories that do not exist yet are created.
  MCP clients start the server without a shell, so the Claude plugin can now default to
  `~/VoxelSieve`. The MCP bundle has an icon.

## 0.5.1 (2026-10-17)

- **Docker image in the MCP registry entry**: the `server.json` attached to each release also
  lists the image on ghcr.io, run with `--mcp` on the scan directory mounted at `/data`, once the
  image is published (`PUBLISH_IMAGE`).

## 0.5.0 (2026-10-17)

- **First article inspection report**: the new operation `measure_dimensions` measures the
  characteristics of a drawing on the scan (sizes, distances, angles, form, orientation, position
  and profile with their tolerances) on elements found on the CAD model, aligned on the datums of
  the drawing (3-2-1, RPS) or by best fit. `first_article_report` writes the report with cover sheet,
  characteristic list, ballooned views and decision; `cad_features` lists the planes, cylinders
  and spheres of a CAD model with a picture, and the MCP prompt `first_article_inspection` walks
  an AI assistant through it (ADR 0027).

- **Gaps between slices**: imports warn in their summary (`warnings`) when the slices are thinner
  than their spacing, much farther apart than the pixels, or the voxel size was only assumed, and
  `interpolate_slices` fills the gaps with linearly interpolated slices.

- **DICOM from ZIP archives**: `import_dicom` and `vs-sieve` read a ZIP archive of DICOM slices
  directly, without extracting it.

- **The project stays open**: `vs-gui --mcp` reopens the project used last when it starts, so
  an AI client that restarts the server between chats finds it open (`--no-reopen` turns this
  off).

- **Measure objects**: the new operation `measure_objects` measures every connected object of a
  material, and the enclosed air with material 0: volume, surface area, centroid, bounding box,
  lengths along the principal axes and along a given axis, written as `objects.csv` and
  `objects.json`.

- **Pipelines**: the new tool `pipeline` runs several operations one after the other in one call,
  in the background as well, and stops at the first failure.

## 0.4.1 (2026-10-16)

- **Histogram with a suggested number of materials**: the new tool `histogram` shows the grey
  values of a dataset as numbers and a picture, with the air threshold and one material per
  peak above it. The material segmentation takes `materials` 0 to use that suggestion, with the
  thresholds in the valleys between the peaks, instead of a number given by hand. A Gaussian
  mixture fitted to the histogram also counts classes that show only as a shoulder or a tail,
  the share of voxels at class boundaries (`ambiguous_fraction`) shows how certain the classes
  are, and `view_slice` with `preview_thresholds` previews the classes before segmenting.

- **Isolate the part**: the new operation `isolate_part` removes voxels outside a region (a crop)
  and every object but the largest ones, such as a holder or debris, and writes a new dataset, so
  the material classes, volumes, porosity and surface no longer count them (ADR 0026). Objects
  that touch are separated by erosion and regrowth (`separate_voxels`), and cut planes and a
  cylinder cut away what a box cannot.

- **Materials in 3D over MCP, and as meshes**: `view_objects` with `materials` draws each
  material of a segmented volume as a surface in its colour (`material_ids` picks some), and the
  new operation `material_meshes` exports one STL per material. `view_objects` can cut the
  scene open with a plane (`cut_axis`, `cut_mm`, `cut_keep`). The material meshes become
  objects of the project in the materials' colours, at the pose of the segmented volume; objects
  can have a colour of their own (`color` of `add_mesh`).

- **Voxel size of more TIFF stacks**: the pixel size is now also read from OME-XML image
  descriptions and from inch resolutions that are not printing defaults; the import summary says
  whether the voxel size came from the files, the parameters or was assumed (1 mm).

## 0.4.0 (2026-10-15)

- **Ready for the MCP registry and ghcr.io**: every release gets `server.json`, the entry of its
  MCP bundles with download links and hashes for the official MCP registry, and the Docker image
  carries the label the registry checks. Releases push the image to
  `ghcr.io/yoshi5534/voxelsieve` once the maintainer turns it on, and the quickstart runs it from
  there instead of building it. Issue templates and a security policy (`SECURITY.md`) are new.

- **Long operations in the background**: an AI assistant can start the import or analysis of a
  large scan with `background: true` and follow it with the new tool `wait` instead of holding
  one tool call open for hours, which clients give up on. The new `cancel` stops the running
  operation, over MCP and with the new *Cancel* button of the browser UI. A client that gives up
  on a call no longer stops an operation the call did not start. The MCP tool set for analyses
  leaves out `list_operations` and `object_add`, which other tools already cover; `--tools all`
  still offers them.

## 0.3.2 (2026-10-13)

- **Release packages carry the release's version**: the packages and MCP bundles attached to the
  releases 0.2.2 to 0.3.1 were named and versioned 0.2.1, and so were the MCP server, reports and
  DICONDE files written with them.
  They now take the version of the release tag. Run by hand with a tag, the "Packages" workflow
  rebuilds that release's packages and replaces the misnamed ones.

## 0.3.1 (2026-10-13)

- **Smooth material edges in the 3D view**: with a material segmentation shown, the surface
  view drew the voxels of the segmentation as blocks where it and the grey-value threshold
  disagreed, most visible when zoomed in, and so did materials left out. The edges of what the
  materials let be seen are now interpolated like the grey values.

- **3D view of large scans with materials**: with a material segmentation, the 3D view of a large
  scan could stay black at "Loading overview …" or end the program. The materials of the overview
  are now read brick by brick, each brick once.

- **New program name `vs-gui`**: the program with the browser UI and the MCP server has a new
  name; its options are unchanged. MCP configurations need the new path.

- **Denoising that keeps small pores**: the new operation `denoise` and the tool `vs-denoise`
  write a denoised copy of a dataset, tile by tile, with the same bricks and value type. The
  default is non-local means with a noise model measured from the scan itself, correlation of
  neighbouring voxels included, and a similarity cutoff, so pores of a few voxels keep their
  contrast. Alternatively a model trained on the noisy scan alone (`tools/models/
  train_denoiser.py`, Noise2Void with structured blind spots) runs as a `.vsm` of the new task
  `denoising`. `vs-denoise --benchmark` measures both on a synthetic scan against its noise-free
  version; `vs-synth --noise-correlation` makes correlated noise (ADR 0025).

- **DICONDE in and out**: scans and their results can be written as DICONDE (ASTM E2339, DICOM
  for nondestructive evaluation) with the new operation `export_diconde` and the tool
  `vs-diconde`: the volume as CT slices with exact grey values, voxel size and position, the
  inspection order as component, inspection and scan metadata, pores and loosened zones as
  indications and the material segmentation as a derived label series. DICONDE files import like
  DICOM slices, and the import reports their component and indications (ADR 0024).

- **All results of a scan in one place**: the GUI has a new stage *Results* that lists every
  analysis per scanned object (pores, materials, surface, nominal-actual comparison, report,
  plugin outputs) with key figures, pictures and files. Replaced results stay reachable below
  the current ones, and *Show in the view* chooses which result the slice and 3D views show; the
  views name it above the picture. The API method `results` and `project_status` give the same
  list to MCP clients and exports (ADR 0023).

## 0.3.0 (2026-10-11)

- **Disk reads in the telemetry on Windows**: device reads and writes and hard page faults now come
  from the system-wide performance counters (ADR 0017 amendment). Windows counts reads of
  memory-mapped files in no per-process counter, so every import showed 0 B read and the hints
  blamed too few parallel parts where the work waited for the disk.

- **The import preview gets sharper as the import goes on**: after the first look, a staged
  import (stacks, ZIP archives, DICOM, files on a share) copies the rest of the preview's slices
  coarse to fine and shows a sharper preview after each round, three times as many slices each
  time, until every slice is read and the histogram and threshold are those of the whole volume.
  The preview is finer in-plane too (up to 1024 voxels per edge, 32 million in all). The GUI
  replaces the picture under the progress bar as each arrives; nothing is read twice (ADR 0020).

- **Grey values in the input's 16 or 8 bits instead of float**: datasets and `.vdb` files store
  `uint16` grids, or `uint8` for 8-bit raw files, TIFF and DICOM stacks, with exactly the input's
  values. Bricks take half (a quarter) of the memory in the cache, datasets are 11 to 17 %
  smaller and pass 2 is about a third faster. Coarse levels hold the rounded mean. Blender and
  Houdini read only float grids: `vs-sieve --value-type float` and the imports' `value_type`
  write them as before. Datasets of the old format still open. Plugin API version 4: bricks come
  as `GreyGrid`, walked with `Dataset::forEachGrid` (ADR 0021).

- **A first look at large scans right away, also from a network share**: every import first
  reads 64 slices spread over the volume and shows their sections, histogram and the estimated
  threshold while the import goes on, in the GUI under the progress bar, through the new API
  method `import_preview` and with `vs-sieve --preview <png>`. The import does not read these
  slices again: they are the first the staging copy takes. Raw files on SMB or NFS shares and
  mapped network drives are now staged too, so they cross the network once instead of twice in
  small pieces (ADR 0020).

- **gzip-compressed raw volumes**: `scan.raw.gz` with `scan.json` imports with `vs-sieve`,
  `import_raw` and the GUI's file browser, decompressed once with zlib into the staging file
  (ADR 0020).

- **Faster import with far less memory on Windows**: a 22 GB TIFF stack (1250 x 1250 x 4000,
  float, ZIP) imports in 133 s instead of 175 s, with a peak of 4.8 GB instead of 35 GB. Bricks are
  written in one piece instead of leaf by leaf, and pages of the input archive and the staging copy
  that were read already are let go on Windows too (ADR 0011).

- **DICOM stacks as input**: `import_dicom` reads a directory of DICOM slices with DCMTK
  (uncompressed or RLE, with or without preamble), sorted by position, with the voxel size and
  pose of the files; signed values and the rescale slope and intercept are kept as the value
  mapping. `vs-sieve` reads them too. New dependencies: DCMTK, pugixml, zlib (ADR 0019).

- **Material segmentation in the 3D view**: the surface and transfer function views colour the
  materials of the latest segmentation, and a legend under the view and next to the slice lets
  each material be hidden, so the base material can be left out to see the inclusions in it. The
  legend also gives each material's share of all material in percent.

## 0.2.2 (2026-10-09)

- **Bell housing sample part and realistic defect placement**: `vs-synth --part bellhousing` scans
  a cast bell housing (75 mm across) with flanges, bolt lugs, bosses, ribs, a starter motor mount
  and an inspection window. `--hot-spots` places lunkers and loosened zones in the thickest
  sections, where a casting solidifies last, and `--lunker-spread` varies their sizes. The
  porosity images in the README and on the website now show this part instead of a box.

- **Fix: oblique and curved faces were taken for loosened zones.** Where the partial-volume edge
  cut through a block at an angle, its mean fell below the material reference; the bell housing
  showed hundreds of false zones. Voxels within 3 voxels of the outside air are now left out of
  the zone detection (ADR 0006). The analysis takes about 15 % longer.

- **Quickstart, sample data and Docker image**: `docs/quickstart.md` walks from download to a
  porosity report and a CAD comparison with an AI assistant. Releases get
  `voxelsieve-<version>-samples.zip`, a synthetic scan of the sample housing with its CAD model,
  inspection order and ground truth. `packaging/Dockerfile` builds an image from the Linux package
  that serves the browser UI, or MCP with `--mcp`; the release workflow builds and checks it.

- **MCP for analysis**: tools carry annotations (read-only, destructive), the result files of the
  steps are MCP resources, and three prompts (`porosity_check`, `compare_with_cad`, `first_look`)
  walk a model through the usual inspections. The six tools of the UI's saved views are left out
  unless `vs-gui --mcp --tools all` is given, and `read_file` returns PNG pictures as images.

- **Faster material segmentation**: bricks are segmented in parallel. Before, only the filters
  inside one brick ran in parallel and the 1250 x 1250 x 4000 LoDoInd scan took 23 min with 1.3
  of 16 cores busy. A 768³ phantom now takes 8 s instead of 19 s on 4 cores; memory grows by
  about 300 MB per core.

- **Fix: porosity results could vary from run to run.** In about 3 % of runs `analyzePorosity`
  gave slightly different pore and part volumes for the same dataset (relative about 1e-5): a
  thread could start on another brick while it was still merging the previous one into its
  per-thread result. The merge now runs isolated, so the results are reproducible.

## 0.2.1 (2026-10-07)

- **MCP bundles hold the server again**: the `.mcpb` files of 0.2.0 were empty (22 bytes) because
  the packing script resolved the install directory wrongly; it now checks that each bundle holds
  `manifest.json` and `vs-gui`.

## 0.2.0 (2026-10-07)

- **Clear message without WebGL2**: when the browser has WebGL2 turned off, the 3D and Objects
  views say so and how to turn it on, instead of failing silently.

- **Packages and MCP bundles**: every published release gets self-contained packages for Linux
  (x64), Windows (x64) and macOS (Apple silicon), as an archive with all tools and their libraries
  and as an MCP bundle (`.mcpb`) for one-click installation in Claude Desktop. `cmake --install`
  installs the tools; `-DVOXELSIEVE_INSTALL_RUNTIME_DEPS=ON` adds the libraries they need.

- **Windows and macOS** (#44): VoxelSieve builds and passes its tests with MSVC on Windows (x64)
  and with Apple Clang on macOS (Apple silicon), presets `windows` and `macos`; CI runs both.
  Plugins are DLLs on Windows, and telemetry reads the counters of each system.

- **Allowed directories and cancelling over MCP**: `vs-gui [--mcp] <dir>...` reads data and
  keeps projects only inside the given directories (path parameters carry `"format": "path"` in
  their schemas and are checked, symbolic links and `..` included). MCP tool calls run on their
  own threads, so a client can cancel a running operation (`notifications/cancelled`); it stops
  at its next progress report, which imports reach often.

- **Smooth other volumes in the slice view**: another volume shown in the slice is interpolated
  between its voxels and its material edge fades in around its threshold, so a turned scan no
  longer looks like a staircase of voxels.

- **Other objects in the slice view** (ADR 0018, phase 3): the slice view shows the other objects
  of the project where they lie in the slice of the shown volume. Other volumes are blended over
  it in their object's colour with an adjustable opacity, or shown as a checkerboard; CAD models
  and other meshes appear as their cut lines in the object's colour. Which objects show and how is
  saved with the view. `view_slice` takes `objects` to draw the same for MCP clients. The slice
  and 3D views now show the data of the active object when no step is given.

- **Aligning and comparing objects** (ADR 0018, phase 2): `align_points` moves objects so that
  three or more picked points meet their partners on a target (closed-form best fit, distance
  left per pair in the result); `align_surfaces` fits the surface of one object to another's
  (robust point-to-plane ICP, optionally from the principal axes for objects far apart). Both
  are steps that apply in order on top of earlier moves, for every pair of meshes and volumes.
  `compare_objects` measures the deviation of a scanned volume from a nominal object (a CAD
  model or another scan) where both lie, without aligning on its own. The GUI's new view
  "Objects" shows all objects where they lie, each in its colour, picks point pairs by clicking
  and runs the alignments, moves and the comparison; `view_objects` renders the same scene as a
  PNG for MCP clients. Plugins need to be rebuilt (plugin API 3: `OperationContext::object` and
  the outputs of every object).

- **Several objects in one project** (ADR 0018, phase 1): a project now holds volumes and meshes
  (CAD models as STL, `add_mesh`) as objects with a pose in one global coordinate system of the
  project. `move` moves one or several objects together; moves apply in order and undo takes them
  back. Steps belong to an object and take their inputs from the chosen (active) object first.
  GUI methods `objects`, `object_add` and `object_select`, also over MCP. Open datasets share
  one brick cache budget, so a second volume does not double the memory. Older projects open
  with one object per imported dataset. Plugins need to be rebuilt (plugin API 2).

- **English throughout**: the GUI (labels, operation names, hints, 3D view presets), the
  built-in report template, the report's field names and verdicts, and the example inspection
  order are now in English; numbers in the report use a decimal point. Projects saved with German
  step titles show the current English titles. A German report is still possible with an own
  template (`--template`), except for the few phrases the report data itself carries.

- **Telemetry for every operation** (`telemetry.hpp`, ADR 0017): each step of a project records
  wall time, CPU time and busy cores, peak memory (own and mapped file pages), bytes read and
  written and page faults, per phase, with a timeline sampled every second and hints such as
  "few cores busy while waiting for the disk". The GUI shows it in the protocol and serves it
  as `step_telemetry` (also over MCP); every command-line tool prints a table of its phases and
  writes the whole record with `--telemetry <file.json>`. Everything stays local.

- **Threshold for scans of several materials**: the estimated air threshold is now the valley
  between the air peak and the next material, not Otsu's split between the two largest classes
  (ADR 0004 amendment). In the LoDoInd pipe Otsu's split lay between mortar and stones, so the
  pipe wall at the weakly lit scan ends counted as air, outside air flooded the inside of the pipe
  and the organic fillings were cut out in 8³ blocks. With air and a single material the
  threshold stays Otsu's.

- **Slice view without seams**: tiles are drawn at whole device pixels, so no faint line shows
  between neighbouring tiles, and nothing is drawn past the edge of the volume.

- **Staging lets go of the input** (`VolumeSource::releaseMemory`): once a TIFF stack is copied,
  its decoded-strip cache is emptied and the pages of the memory-mapped ZIP are dropped (and
  marked sequential while reading), so they no longer push the copy that pass 2 reads out of
  memory. With the 22 GB LoDoInd archive they had stayed resident (27.6 GB peak) and pass 2 took
  101 s instead of 22 s.

- **ZIP archives are read memory-mapped**: libzip now reads the archive from a memory mapping
  instead of through stdio, where it read 4 KiB at a time with a seek before each read (about
  11 million system calls for a 22 GB archive). The operating system now reads the file in large
  blocks; staging a cold 2.9 GB float stack took 11 s instead of 15 s on 4 cores.

- **A full disk is reported as such**: OpenVDB does not report failed writes, so a dataset written
  to a full disk failed later with "not a VDB file". Writing a grid now stops with "No space left
  on the device while writing ...".

- **Faster TIFF import** (`VolumeSource::slowRandomAccess`, `DatasetOptions::stage_slow_sources`
  and `staging_dir`, `vs-sieve --staging-dir` and `--no-staging`, ADR 0011 amendment): a TIFF
  stack is first decoded once, slice by slice on all cores, into a temporary raw file (2 bytes per
  voxel, removed at the end) that both passes then read. Before, pass 2 inflated and decoded
  every slice again for each brick it touched as soon as a brick layer did not fit into the 1 GiB
  slice cache. A float stack of 512 slices of 1250² in a ZIP now takes 41 s instead of 302 s on 4
  cores, with an identical dataset. The coarser levels are built leaf by leaf, a third faster,
  and the float value range is estimated from its 33 slices in parallel.

- **Slice view scrolls by whole slices**: a slice once started loads completely before the next
  one starts, and the view shows the nearest complete slice until the current one is there, so
  scrolling no longer leaves single tiles of other slices behind.

- **Finer 3D view close up** (`VolumeRequest`, `readVolumePreview` with a region, `/api/volume`
  with `x0..z1`, `low`, `high`): when the camera comes close, the 3D view loads the part nearest
  it at the level a pixel there needs, up to 256 voxels per axis, and blends it into the coarse
  volume. The camera can now come much closer and be moved (right or shift drag).

- **Outside air only from some sides** (`outside_air_axes`, `vs-sieve --air-from xy`, parameter
  of `import_raw` and `import_tiff`, ADR 0003 amendment): for parts that the first and last slice
  cut through, such as pipes, the flood fill no longer enters through the end slices and removes
  low-density fillings block by block.

- **Progress of the streaming sieve** (`DatasetOptions::progress`): `vs-sieve` shows per pass the
  percentage done, the time so far and the time left (one line rewritten in place on a terminal,
  a line every 10 % in logs); `import_raw` and `import_tiff` report it to the GUI.

- **Float TIFF stacks** (`TiffStackOptions::value_range`, `vs-sieve --value-range`, parameter
  `value_range` of `import_tiff`, ADR 0015): 32 and 64-bit float slices, as reconstruction
  software writes them (attenuation values, negative ones included), also with the
  floating-point predictor. They are mapped linearly onto 16-bit grey values over a given or
  estimated value range; the mapping is recorded in `index.json` (`value_mapping`) and in the
  grid metadata of a single `.vdb`, and clipped values are counted.

- **vcpkg** (ADR 0016): dependencies are declared in `vcpkg.json` and pinned by its baseline; the
  CMake presets use vcpkg's toolchain, `tools/setup-vcpkg.sh` fetches it, and CI keeps built
  packages in vcpkg's binary cache. File formats and compression come from established
  libraries: TIFF is read with libtiff, ZIP archives with libzip, PNG is written with libpng and
  PLY with tinyply; the own readers, decoders and checksums are gone. libtiff also reads float
  slices with the floating-point predictor and every compression it is built with.

- **Learned segmentation** (`voxelsieve::Model`, `segmentMaterialsWithModel`, `vs-segment
  --model`, GUI operation `segment_model`, ADR 0014): small 3D networks (U-Nets) stored as
  `.vsm` run on the CPU tile by tile with a halo and write the same material volume as the
  threshold segmentation. Training and export with PyTorch in `tools/models/`. `vs-segment
  --region` scores only a box. On Me 163, scored on volumes left out of training: Dice
  material/air 0.861 → 0.898 (V2) and 0.843 → 0.922 (V6).
- **Material segmentation** (`voxelsieve::segmentMaterials`, `vs-segment`, GUI operation
  `segment_materials`, ADR 0013): splits the part into material classes by grey value with a
  neighbourhood criterion that removes noise spikes but keeps walls one voxel thin, hysteresis and
  multi-level Otsu thresholds. Writes a material volume with volumes per class; the slice view
  shows the classes in colour. `vs-segment --truth` scores the result against labelled components
  (Dice per material). On Me 163: Dice 0.878 material/air, 0.854 light, 0.943 dense.
- **Scans in parts** (`voxelsieve::ConcatSource`, `vs-sieve <part>... --join <axis>`): several
  volumes joined along an axis are read as one.
- **Noise-robust sieve for datasets** (`DatasetOptions::min_material_voxels`, `vs-sieve
  --min-material`, parameter `min_material_voxels` of `import_raw` and `import_tiff`): an 8^3
  block counts as material only with at least n voxels above the threshold, so speckle noise in
  the air no longer keeps whole blocks. Voxel-identical to the in-memory sieve; recorded in
  `index.json`. On the Me 163 scan (512 x 3584 x 512, threshold 2500), n = 8 keeps 14 % of the
  voxels instead of 70 % and still covers 99.4 % of the blocks with structure.
- **Voxels that are not cubes** (`voxelsieve::VoxelSize`, ADR 0012): an edge length per axis, for
  scans with a coarser slice spacing, and the slice thickness when slices are thinner than their
  spacing. Volumes, positions, pore sizes, surfaces, the nominal-actual comparison, report images
  and the slice and 3D views use the pitch per axis; VDB grids carry a scale per axis. Existing
  files stay readable. `--voxel-size x,y,z`, `--slice-thickness`, and the same as parameters.
- **TIFF stacks** (`voxelsieve::TiffStackSource`, `vs-sieve`, GUI operation `import_tiff`): a
  directory of slices, a multi-page TIFF or a ZIP archive of either, read without extracting it.
  Classic TIFF and BigTIFF, strips and tiles, uncompressed, LZW, Deflate and PackBits, horizontal
  predictor; unsigned 8/16-bit samples and 32-bit labels up to 65535. Label folders next to the
  grey values are recognised and can be chosen with `--folder` (ADR 0011).

## 0.1.0 (2026-09-28)

First version: from a raw CT volume to an inspection report.

- **Sieve** (`vs-sieve`): removes only the outside air and keeps internal voids (ADR 0003). Writes
  a bricked multi-resolution VDB dataset with an overview grid, streamed in two passes over a
  memory-mapped raw file, so scans larger than RAM work (ADR 0004). Reads raw files with vendor
  headers, 8-bit samples and big-endian data. Grey values stay lossless as float (ADR 0002).
- **Projects and operations** (`voxelsieve::Project`, `voxelsieve::OperationRegistry`): every
  step is recorded with parameters, inputs, outputs and messages, can be undone and redone, and
  the project is saved after each change. Import, porosity and report are operations; more can be
  loaded as plugins (ADR 0008).
- **GUI** (`vs-gui`): browser UI with a wizard (dataset, operations, report), the step
  protocol and undo/redo, served locally; operations run while the UI stays responsive.
- **Slice view**: tiled slices along x, y and z from the matching resolution level, with pores and
  zones tinted, in the GUI and as `view_slice` for MCP. `Dataset` can load bricks on access
  (`BrickLoading::kOnAccess`) for sparse reads.
- **3D view**: WebGL2 ray casting of a coarse level as a surface, with a transfer function or
  as a maximum intensity projection. Histogram editor for the transfer function (control points
  with opacity and colour, colour maps, presets) and the surface threshold; colours for pores,
  zones, surface and background (soft light, gradient, plain); gradient lighting; a cut along x.
  Suggested renderings from the histogram when a volume is loaded.
- **Views**: the project keeps how it was shown and opens the same way; named views with a
  picture are saved in the project, shown again with a click and exported as PNG; `view_*`
  methods for MCP.
- **MCP** (`vs-gui --mcp`): the GUI API as Model Context Protocol tools for AI systems
  (`voxelsieve::Gui`, `voxelsieve::McpServer`).
- **Read API** (`voxelsieve::Dataset`): samples, regions across bricks and parallel brick
  iteration through an LRU brick cache with a memory budget.
- **Synthetic scans** (`vs-synth`): STL meshes to raw volumes with shrinkage cavities, loosened
  microstructure, noise, cupping, ring artefacts and unsharpness, and a JSON ground truth
  (ADR 0005). Sample castings with a known surface: housing, bracket and hub (`--part`).
- **Surface** (`vs-surface`, operation `surface`): the surface as a voxel mask with a few bits per
  voxel that encode the distance to it; only 8³ blocks at the surface are stored, compressed with
  zstd. Several hundred to over a thousand times smaller than the raw scan, surface accurate to a
  few hundredths of a voxel; export as mesh or VDB level set (ADR 0009).
- **Surface view**: the 3D view shows only the extracted surface as a mesh at full resolution,
  coarsened to a triangle budget (`surfaceDisplayMesh`, `/api/surface`).
- **Nominal-actual comparison** (`vs-compare`, operation `compare_cad`): aligns a CAD model (STL)
  to the scanned surface (principal axes, then a robust best fit) and measures the signed
  deviation per surface point. Writes statistics, a coloured PLY and views; the 3D view shows the
  deviation in colour (ADR 0010).
- **Report images**: the inspection report shows the part and its pores in 3D (part as glass,
  pores and loosened zones true to scale) when given a surface, and the nominal-actual comparison
  with coloured views and a deviation histogram when given a comparison. Operations can have
  optional inputs for this. The shaded views come from a CPU renderer (`voxelsieve::render`).
- **Porosity analysis** (`vs-porosity`): pores with partial-volume void volumes and zones of
  loosened microstructure against a depth-dependent material level, so cupping is not reported
  as porosity (ADR 0006). JSON, projection images and a VDB with pores and zones.
- **Inspection report** (`vs-report`): evaluation per inspection zone following the BDG P 202
  scheme, report structured after DIN EN ISO/IEC 17025 (7.8) and DIN EN ISO 15708-3, from an
  exchangeable HTML template (ADR 0007).

Known limitations are listed in the consequences of ADR 0006 and ADR 0007. Builds and CI cover
Ubuntu 24.04 only.
