# The "algorithm" used by rawtohdri

The algorithm rawtohdri uses for stacking hdris is very simple and exploits the fact digital sensors are innately linear through most of their exposure range. In fact,  rawtohdri relies on having linear input, making no attempt at tone curve discovery and linearization itself.  As they reach the upper limits of their latitude, most digital sensors begin to go slightly non-linear and eventually clip. The trick to making an HDRI from a raw is to keep only well exposed pixels and throw away over or under-exposed and non-linear pixels from the bracketed set.  Once the "good" pixels have been isolated in each image, they can be combined into a final result. 

The processing pipeline of rawtohdri is no-compromise in terms of quality. It extracts every usable bit of precision possible from the raw files and uses it to build the HDRI. dcraw is a good for this, as it produces proper 16bit unsigned int output files, compared to Photoshop, which only produces 15 bit output. (only half the precision of dcraw!) Once raw processing is complete the images are immediately promoted to floating point and all subsequent operations are done in linear floating point. 

rawtohdri uses basic luminance masking to find the best pixels from each exposure. The images are all adjusted into the same exposure space in floating point (basically, all the images are normalized to seem as if they are the same exposure in linear light floating point), and the "over" merge operation is used to combine the good pixels from each exposure into a single result, successively "overing" the best pixels on inferior dark pixels.

That's pretty much it. The only other detail about how rawtohdri works is its correctly tracking the "center" exposure. That is to say: The 18% gray of the "center" exposure becomes the 18% gray of the output HDRI. The metadata from the "center" image can then be copied over to the output HDRI and still be meaningful. Between the HDRI and the metadata, there is a literal record of the light values at the time the bracket set was photographed.

Rather than try to describe the details any further with math or pseudo-code, I will show you a cleaned up version of the Nuke script I used to rapid-prototype my ideas. The script and sample files can also be downloaded here:

[https://github.com/IBL-tools/raw-to-hdri/releases/download/v0.2.0/stack_in_nuke_v2.zip](https://github.com/IBL-tools/raw-to-hdri/releases/download/v0.2.0/stack_in_nuke_v2.zip)

Here is what the Nuke node graph looks like:

![](https://cloud.githubusercontent.com/assets/3895772/7605771/11590c1c-f910-11e4-97f8-cea4511fbfbe.png)

The rawtohdri source code documents exactly what it's doing if you want more detail than the above description. The inner-loop is trivially small. Only a few lines of code.

Though not currently supported, one nice side effect of the masking technique is it can be manually overridden to paint out unwanted stuff in any single image of the bracket set, provided there is coverage in another exposure to fill the area. (for example moving people) The region of the final HDRI may suffer a slight quality hit depending on which exposure bracket has holes blown in it of course.

At some point I may attempt to expand the algorithms used by rawtohdri to provide automatic "ghost removal" using difference mattes or some other method. For now any motion between bracketed images is going to most likely create ghosts.