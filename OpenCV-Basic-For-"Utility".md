## [cvtcolor](https://docs.opencv.org/2.4/modules/imgproc/doc/miscellaneous_transformations.html#cvtcolor)
- `void cvtColor(InputArray src, OutputArray dst, int code, int dstCn=0 )`
- The function converts an input image from one color space to another. 
- a transformation to-from RGB color space, the order of the channels should be specified explicitly (RGB or BGR).
- Note that the default color format in OpenCV is often referred to as RGB but it is actually BGR (the bytes are reversed).

- in case of a **non-linear transformation**, an input RGB image should be normalized to the proper value range.
  > - for example, for RGB -> L*u*v* transformation. 
  >   - For example, if you have a 32-bit floating-point image directly converted from an 8-bit image without any scaling, then it will have the 0..255 value range instead of 0..1 assumed by the function. 
  >   - before calling cvtColor , you need first to scale the image down: `img *= 1./255; cvtColor(img, img, CV_BGR2Luv);`
 