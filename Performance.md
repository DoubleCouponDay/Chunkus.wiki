## Version 2 Performance graphs

These graphs were printed thanks to @bobscorn. The program was built in debug mode in the C_part and Rust_part. 

The results clearly show that bubble sort is not very efficient.

![Visual Studio Profiler 1](https://user-images.githubusercontent.com/7555725/194742902-c4958b65-22e0-4fd7-9156-a5b482d9e348.png)
![Visual Studio Profiler 2](https://user-images.githubusercontent.com/7555725/194742911-e7727d36-6d09-4ffd-9ddc-0d4214534a83.png)

After an adjustment to iterate_shape_boundaries ([d308e69](https://github.com/DoubleCouponDay/Chunkus/commit/d308e69441173e1e8219956090427b0d1c876247)), the find_adjacents call has been effectively wiped off the call tree and flame graph, as shown in the updated:
![Visual Studio Profiler 3](https://user-images.githubusercontent.com/25892420/194788744-e3b530af-5234-4a43-a589-63b0bd784b75.png)

![Visual Studio Profiler 4](https://user-images.githubusercontent.com/25892420/194788184-354912a5-4f33-4dd9-9eff-21150d54c634.jpeg)
For details: the do_stuff method is just a placeholder to create an image and call vectorize on it, and the free_chunkmap is significantly larger due to it now properly cleaning up all chunkmap memory (done in [4549fd6](https://github.com/DoubleCouponDay/Chunkus/commit/4549fd608f32cf1cd8d09b7cb18c61db709c5119)).