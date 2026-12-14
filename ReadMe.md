# Lucas Saunière

**What can a star image tell us about the telescope that took it?**

In my PhD at Aix-Marseille Université and CPPM, I worked on this question for Euclid’s near-infrared instrument, NISP. A point spread function (PSF) describes how a telescope images a point source. I use optical simulations and machine learning to infer the wavefront aberrations that shape those images.

## From simulated stars to Euclid flight data

1. **Simulate the optics.** [PSFCraft](https://github.com/LucasSauniere/PSFCraft) generates synthetic PSFs with configurable telescope apertures and Zernike wavefront aberrations.
2. **Estimate aberrations on simulations.** [PSFZerNet](https://github.com/LucasSauniere/PSFZerNet) is my first machine-learning prototype for predicting Zernike coefficients from PSF images.
3. **Work with noisy images.** [SPREAD](https://github.com/LucasSauniere/SPREAD) combines convolutional neural networks and diffusion models for aberration estimation and PSF reconstruction.
4. **Analyze flight observations.** [Euclid Defocus](https://github.com/LucasSauniere/Euclid_Defocus_SPREAD) extracts stellar PSFs from NISP commissioning exposures, prepares inputs for SPREAD, and compares focus estimates across detectors.

[Academic website](https://lucassauniere.github.io/) · [PhD defense and resources](https://github.com/LucasSauniere/phd) · [LinkedIn](https://www.linkedin.com/in/lucas-sauniere-27a40b173/)
