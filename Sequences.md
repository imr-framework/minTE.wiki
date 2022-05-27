## 2D/3D UTE
Both 2D and 3D options are RF-spoiled, partially rewound radial Gradient Recalled Echo (rGRE) sequences. 

### Radial encoding 
Both sequences use radial k-space encoding at the Nyquist limit. The k-space trajectories resemble a koosh ball and are shown below in 2D and 3D. 

<img src="https://user-images.githubusercontent.com/31249056/170719122-d3d3bf2b-0ca5-45e9-88ef-65760e943f57.png" width="300">
<img src="https://user-images.githubusercontent.com/31249056/170719130-99af1d7c-585e-490e-ba36-694807965146.png" width="300">

### Full pulse option
The pulse sequence diagram is shown below for about 2 TRs. Each full RF pulse is followed by one radial spoke. RF and ADC phase shifts are due to the use of RF spoiling. In addition, a gradient spoiler in the readout direction is used to further decrease transverse magnetization before the next excitation. 
![psd_2dute_full](https://user-images.githubusercontent.com/31249056/170720070-e353a8e1-113e-4e38-a428-0d99b6d1b969.png)

### Half pulse option
The pulse sequence diagram is shown below for about 2 TRs. Each spoke is acquired twice with the same half RF pulse but opposite slice-encoding gradients. Directly adding the two complex-valued readouts together recovers the slice profile of the original full RF pulse at the small flip angle limit.   
![psd_2dute_half](https://user-images.githubusercontent.com/31249056/170720188-d5e6fa51-ea45-4508-8d4d-d1898b7cde22.png)

The conceptual diagram below demonstrates how half-pulse excitations work. The excitation k-space is a "reversed polarity" integral of the slice selection gradient in time, derived from the small tip angle approximation [[1]](#references). The final slice profile is proportional to an integral over the RF pulse with an attached phase proportional to the k value at each time point. With the full pulse and both the slice selection and slice rewinder gradients, the following happens: the negative and positive areas of k each maps to one half of the symmetric pulse. With half-pulses, the positive-gradient excitation maps to the negative k area, while the negative-gradient excitation maps to the positive k area. In the end, an equivalent integral is achieved when data from the two excitations are added together. Note that the figure shows widened half-pulse shapes due to different time axes but the half-pulse duration is always half of the full pulse duration. In both cases, the odd symmetry of the k curve combined with the even symmetry of the RF pulse ensures that there is no position-dependent phase dispersion in the final samples. Furthermore, the half-pulse excitations do not need a refocusing lobe to re-center the excitation k-space trajectory. In summary, the half-pulse technique cuts the duration of the RF excitation by 50 percent and eliminates the refocusing gradient, but doubles total acquisition time because it needs twice the number of TRs for each spoke.

<img src="https://user-images.githubusercontent.com/31249056/170719808-f0eec6af-7c23-46ee-8736-f4a39bf8e119.png" width=600>

## CODE 
The CODE sequence uses a 3D radial k-space trajectory and the same gradient axis for excitation and readout, where the slab selection gradient polarity is opposite the readout gradient polarity [[2]](#references). Consequently, the slab direction changes with each 3D radial spoke and its thickness has to cover the field-of-view in all directions. The pulse sequence diagram is shown below for about 2 TRs. 
![psd_code](https://user-images.githubusercontent.com/31249056/170782908-a9b028cb-2a0d-42ac-9d0e-0b3cad2a578f.png)

## References
1. Nielsen, Hatsumi TC, et al. "Ultra‐short echo‐time 2D time‐of‐flight MR angiography using a half‐pulse excitation." Magnetic Resonance in Medicine: An Official Journal of the International Society for Magnetic Resonance in Medicine 41.3 (1999): 591-599.
2. Park, Jang‐Yeon, et al. "Short echo‐time 3D radial gradient‐echo MRI using concurrent dephasing and excitation." Magnetic resonance in medicine 67.2 (2012): 428-436.