```text
Usage: rawtohdri <input_dir> [options]

Options:
  -x, --chunk <int>           Number of bracketed shots per HDR image (default: 3)
  -e, --ev <float>            EV spacing between shots (default: 3.0)
  -c, --center <int>          Index (1-based) of the center exposure for metadata (default: 2)
  -n, --nest                  Create a sub-directory 'exr/' under input_dir for output
  -o, --output-basename <str> Prefix for output EXR files (default: "hdrout_")
  -d, --output-dir <path>     Directory to write output files (default: input_dir)
  -l, --lo <float>            Luma threshold for lower blend boundary (default: 0.7)
  -H, --hi <float>            Luma threshold for upper blend boundary (default: 0.8)
  -v, --verbose               Enable verbose logging
  --rotate <int>              Rotate image: 0, 90, 180, 270 (default: 0, native sensor)
  --float                     Save EXR in FLOAT (32-bit) precision instead of HALF (16-bit)
  --zip                       Save EXR with ZIP (16-scanline block) instead of ZIPS (single-scanline)
  -h, --help                  Show this help text
```