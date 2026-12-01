
# Real-to-Sim Twin Project Submission

## Project Overview

This project develops a digital twin using computer vision, 3D reconstruction, material estimation, inverse rendering, and physics simulation.

I initially used my own pink eraser for Stages 1, 2, and 3. However, limited camera coverage resulted in only 5.82% texture chart coverage in Stage 4.

Therefore, I switched to the course reference dataset, OmniObject3D boxed_beverage_001, using the reference fallback mechanism. My original work was preserved in the backup folders.

The remaining stages were completed using the reference dataset, and Stage 6 validation passed successfully.

## Google Drive Project Folder

All project outputs, original capture files, backup folders, reconstruction results, USD assets, textures, and pipeline recordings are available in the following Google Drive folder:

https://drive.google.com/drive/folders/1uI10gReJbfRU4ZyzOxYx-ksLm_B7p6C6?usp=sharing

The folder is shared with Viewer permission for anyone with the link.

## Shortfalls

### 1. Appearance Reconstruction - Stages 3, 4, and 6

For the reference object, the Gaussian splat achieved 27.56 dB PSNR and 0.048 LPIPS on held-out views, while the gain-matched textured mesh achieved 17.99 dB PSNR and 0.280 LPIPS.

This shows that the textured mesh loses some visual details compared with the Gaussian splat.

Inverse rendering improved the relit appearance to 21.51 dB PSNR and 0.129 LPIPS. However, differences in visual appearance remained.

### 2. Sliding Behavior - Stages 5 and 6

The assumed reference sliding angle was 26.5 degrees, while the simulated object first slid at 35 degrees.

The difference was 8.5 degrees.

At 34 degrees, the simulated object moved only 1.58 mm in one second, below the 5 mm sliding threshold.

The reference physical parameters were assumed rather than independently measured. Therefore, the simulation results do not establish agreement with an actual physical ramp experiment.

### 3. Material Behavior - Stages 4 and 6

The second-light evaluation could not be performed because the reference dataset did not include a second-light photo.

Therefore, the reconstructed material appearance has not been independently verified under different lighting.

The simulator also used a scalar roughness fallback because roughness textures were not supported.

## Additional Limitation of My Original Object

The pink eraser reconstruction had an unseen-at-box fraction of 25.42%, indicating incomplete surface observations.

The limited camera coverage contributed to insufficient texture coverage in Stage 4, which motivated the use of the reference fallback.

## Physical Measurement Comparison

The original pink eraser is no longer available for physical measurements. Therefore, its physical properties could not be independently verified.

| Physical Property | Original Pink Eraser | Reference Carton |
|---|---|---|
| Mass | Not available | 285 g |
| Width | Not available | 68.4 mm |
| Depth | Not available | 45.8 mm |
| Height | Not available | 115 mm |
| Average sliding angle | Not available | 26.5 degrees |
| Average balance point | Not available | 57.5 mm |

The reference sliding angle values were 26.0, 27.5, 26.5, 25.5, and 27.0 degrees.

The reference balance-point values were 57.0, 58.0, and 57.5 mm.

The reference dimensions were derived from the scan, while the mass, sliding angles, and balance-point values were assumed reference parameters.

The original pink eraser video and reconstruction outputs have been preserved in the backup folders. However, a direct physical comparison could not be completed.

## Conclusion

All seven notebook stages reported successful validation, with the reference fallback used at Stage 4. The final exported reference digital twin is structurally valid and loads successfully in the simulator.

The project demonstrates the complete reconstruction and simulation pipeline while identifying limitations in geometry reconstruction, visual appearance, material estimation, and physical behavior.
