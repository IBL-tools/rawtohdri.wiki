	rawtohdri Version:  0.2.0 Copyright 2011 Aaron Estrada bin.echo@gmail.com
	
	Usage: stacker [OPTION]  INPUT_RAW_DIR 
	
	raw2hdri batch-processes bracketed camera RAW files into exr format HDR
	images. It works with any raw file format dcraw supports. The only required
	argument is INPUT_RAW_DIR, in which case the default behavior is to dump the
	resulting HDRIs in the INPUT_RAW_DIR with the file name hdrout_%04d.exr . 
	The output images may alternately be nested in a dir named exr inside the
	input dir using the -n flag.  The size of the bracket steps may be set with
	the -e flag ( Default = ev 3 ). raw2hdri assumes bracketed images are ordered
	darkest exposure to brightest. 
	
	Options:
	
	-x, --chunk=NUM Number of images per HDR stack      ( Default = 3 )
	-e, --ev=BRACKET_EV     ( Default = 3 )
	-c, --center=CENTER_BRACKET  ( Default = 2 ) ( second exposure )
	-n, --nest      Nest output images in dir named "exr" in input dir
	-o, --out-basename=OUTPUT_IMAGES_BASENAME  ( Default = hdrout_%04d.exr )
	-d, --out-dir=OUTPUT_IMAGES_DIR            ( Default = input_images_dir )
	-l, --lo=LOWCLIP_VALUE   (Default 0.70)
	-H, --hi=HICLIP_VALUE    (Default 0.80)
	-h, --help   Use the long form --help for more detailed help & examples.
	-v, --verbose  Turn on verbose output in Workers
