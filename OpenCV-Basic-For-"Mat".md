### [Vec](https://docs.opencv.org/2.4/modules/core/doc/basic_structures.html#vec)
`typedef Vec<uchar, 2> Vec2b;`    
`typedef Vec<short, 2> Vec2s;`    
`typedef Vec<int, 2> Vec2i;`    
`typedef Vec<float, 2> Vec2f;`    
`typedef Vec<double, 2> Vec2d;`    


## [Mat](https://docs.opencv.org/2.4/modules/core/doc/basic_structures.html#mat)
- Image processing algorithms are quite computational heavy. 
- Mat is basically a class with two data parts:
  > - **matrix header** 
  >   - the size of the matrix, 
  >   - the method used for storing, at which address is the matrix stored, and so on
  > - **pointer** to the matrix containing **the pixel values**.
  >   - The matrix header size is constant, however the size of the matrix itself is variable.
- Mat store **RGB as BGR**.
- Concept of ROI(range of interest)
- It is unnecessary copies of potentially large images that decreases the speed of program.
- OpenCV uses a **reference counting** system to Solve the problem. 
  > - each Mat object has its own header, however the matrix may be shared between two instance.
  > - copy operators will only copy **the headers and the pointer** to the large matrix, not the data itself.
  > - OpenCV provides the **clone() and copyTo()** functions to **copy the matrix** itself.
  > - The **assignment operator** and the **copy constructor** only copies **the header**.
- [Core API list](https://docs.opencv.org/2.4/modules/core/doc/core.html)
- What's the difference between **Mat** and **Mat3f** ?

### sample code
- access Mat's element
  > `patch1.at<cv::Vec3b>(i, j) = cv::Vec3b(255, 0, 0);`    
  > `patch2.at<cv::Vec3b>(i, j) = cv::Vec3b(0, 0, 255);`
- [cv::norm](https://docs.opencv.org/2.4/modules/core/doc/operations_on_arrays.html#norm)
  > - `cv::norm(patch1, patch2)`

### How to store the pixel values
- You can select the **color space** and the **data type** used. 
  > - The color space refers to how we combine color components in order to code a given color.
  > - The possible data type is char, float or double.