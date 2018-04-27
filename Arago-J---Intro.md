Arago-J - Single camera photogrammetry software

Arago-J is an multi-platform stand-alone application, for acquiring planar measurements from photographs using simple tools. Measurements are made in pixel units and then scaled to metric units using one of two methods:

- An existing known-size scale in the image
- Using the camera specifications (image size and focal length) and known distance to the target for calculating the scaling factor based in a pinhole camera model

The application reads and presents the metadata inscribed in digital images EXIF information, which is useful for finding and using relevant information (geographic position, camera and image parameters, environmental information, etc).

Since scaling is based on a pinhole camera model, lens distortion in non-metric cameras is not accounted for when scaling measurements. To deal with that problem, the application includes a module to self-calibrate the camera, that calculates the calibration parameters and optionally produces undistorted images.

The application also includes a module for storing allometric expressions that can be called inside the software.

Measurement and calculation results, and image metadata can be exported as a csv file and work sessions can be saved.






