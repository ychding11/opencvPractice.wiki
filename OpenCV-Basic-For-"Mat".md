## Mat
- Mat is basically a class with two data parts:
  > - the matrix header 
  >   - the size of the matrix, 
  >   - the method used for storing, at which address is the matrix stored, and so on
  > - a pointer to the matrix containing **the pixel values** (taking any dimensionality depending on the method chosen for storing) . 
  >   - The matrix header size is constant, however the size of the matrix itself is variable.
- Mat store **RGB as BGR**.
- Image processing algorithms are quite computational heavy. 
- It is unnecessary copies of potentially large images that decreases the speed of program by making.
- OpenCV uses a **reference counting** system to Solve the problem. 
  > - each Mat object has its own header, however the matrix may be shared between two instance.
  > - copy operators will only copy **the headers and the pointer** to the large matrix, not the data itself.
  > - OpenCV provides the **clone() and copyTo()** functions to **copy the matrix** itself.
  > - The **assignment operator** and the **copy constructor** only copies **the header**.

### How to store the pixel values
- You can select the **color space** and the **data type** used. 
  > - The color space refers to how we combine color components in order to code a given color.
  > - The possible data type is char, float or double.