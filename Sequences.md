## 2D/3D UTE
Both 2D and 3D options are RF-spoiled, partially rewound radial Gradient Recalled Echo (rGRE) sequences. 

### Radial encoding 
Both sequences use radial k-space encoding at the Nyquist limit. The k-space trajectories resemble a koosh ball and are shown below in 2D and 3D. 

<img src="https://user-images.githubusercontent.com/31249056/170719122-d3d3bf2b-0ca5-45e9-88ef-65760e943f57.png" width="300">
<img src="https://user-images.githubusercontent.com/31249056/170719130-99af1d7c-585e-490e-ba36-694807965146.png" width="300">

### Full pulse option
The pulse sequence diagram is shown below. 
![psd_2dute_full](https://user-images.githubusercontent.com/31249056/170720070-e353a8e1-113e-4e38-a428-0d99b6d1b969.png)

### Half pulse option
![psd_2dute_half](https://user-images.githubusercontent.com/31249056/170720188-d5e6fa51-ea45-4508-8d4d-d1898b7cde22.png)


The conceptual diagram below demonstrates how half-pulse excitations work. Excitation k-space is a function of gradient and time, derived from the small tip angle approximation [[2]]. The 
<img src="https://user-images.githubusercontent.com/31249056/170719808-f0eec6af-7c23-46ee-8736-f4a39bf8e119.png" width=600>

## CODE 


The CODE sequence uses [[1]]




## References
1. Park, Jang‐Yeon, et al. "Short echo‐time 3D radial gradient‐echo MRI using concurrent dephasing and excitation." Magnetic resonance in medicine 67.2 (2012): 428-436.
2.