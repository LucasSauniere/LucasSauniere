# Lucas Saunière

**What can a star image tell us about the telescope that took it?**

In my PhD at Aix-Marseille Université and CPPM, I worked on this question for Euclid’s near-infrared instrument, NISP. A point spread function (PSF) describes how a telescope images a point source. I use optical simulations and machine learning to infer the wavefront aberrations that shape those images.

## From simulated stars to Euclid flight data

1. **Simulate the optics.** [PSFCraft](https://github.com/LucasSauniere/PSFCraft) generates synthetic PSFs with configurable telescope apertures and Zernike wavefront aberrations.
2. **Estimate aberrations on simulations.** [PSFZerNet](https://github.com/LucasSauniere/PSFZerNet) is my first machine-learning prototype for predicting Zernike coefficients from PSF images.
3. **Work with noisy images.** [SPREAD](https://github.com/LucasSauniere/SPREAD) combines convolutional neural networks and diffusion models for aberration estimation and PSF reconstruction.
4. **Measure focus in flight.** I built [Euclid Defocus](https://github.com/LucasSauniere/Euclid_Defocus_SPREAD) to cross-match stellar detections with Gaia, extract PSFs from Euclid NISP commissioning exposures, and analyze SPREAD’s predictions across detectors.

[Academic website](https://lucassauniere.github.io/) · [PhD defense and resources](https://github.com/LucasSauniere/phd) · [LinkedIn](https://www.linkedin.com/in/lucas-sauniere-27a40b173/)

## Try the software

- [PSFCraft quick start](https://github.com/LucasSauniere/PSFCraft#quick-start) generates a synthetic PSF and shows what changes when you add wavefront aberrations. Install it from [PyPI](https://pypi.org/project/psfcraft/).
- [Euclid Defocus pipeline guide](https://github.com/LucasSauniere/Euclid_Defocus_SPREAD/blob/main/docs/CLI.md) walks through the flight-data analysis. A full run requires access to commissioning data and an external predictor.

## Skills and tools

- **Optics and space instrumentation.** Fourier optics, PSF simulation with POPPY, Zernike wavefront models, and in-flight focus measurements.
- **Astronomical data processing.** I’ve worked with Euclid and Gaia data. My experience includes FITS image reduction, detector calibration, astrometry, source extraction, photometry, and spectroscopy.
- **Machine learning.** I develop models in PyTorch and run training on CUDA GPUs using Slurm and `tmux`. My earlier models used TensorFlow and Keras. I’m learning JAX.
- **Python software.** I build and document research packages and command-line workflows.

<details>
<summary>Full tools and technologies list</summary>

**Scientific computing and visualization**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![R](https://img.shields.io/badge/r-%23276DC3.svg?style=for-the-badge&logo=r&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge&logo=plotly&logoColor=white)

**Machine learning**

![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![mlflow](https://img.shields.io/badge/mlflow-%23d9ead3.svg?style=for-the-badge&logo=mlflow&logoColor=blue)

**Development and documentation**

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![GitLab](https://img.shields.io/badge/gitlab-%23181717.svg?style=for-the-badge&logo=gitlab&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![OpenStack](https://img.shields.io/badge/Openstack-%23f01742.svg?style=for-the-badge&logo=openstack&logoColor=white) ![Windows Terminal](https://img.shields.io/badge/Windows%20Terminal-%234D4D4D.svg?style=for-the-badge&logo=windows-terminal&logoColor=white) ![YAML](https://img.shields.io/badge/yaml-%23ffffff.svg?style=for-the-badge&logo=yaml&logoColor=151515) ![LaTeX](https://img.shields.io/badge/latex-%23008080.svg?style=for-the-badge&logo=latex&logoColor=white) ![Markdown](https://img.shields.io/badge/markdown-%23000000.svg?style=for-the-badge&logo=markdown&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=for-the-badge&logo=notion&logoColor=white)

**Graphics and photo editing**

![Adobe](https://img.shields.io/badge/adobe-%23FF0000.svg?style=for-the-badge&logo=adobe&logoColor=white) ![Adobe Illustrator](https://img.shields.io/badge/adobe%20illustrator-%23FF9A00.svg?style=for-the-badge&logo=adobe%20illustrator&logoColor=white) ![Adobe Lightroom](https://img.shields.io/badge/Adobe%20Lightroom-31A8FF.svg?style=for-the-badge&logo=Adobe%20Lightroom&logoColor=white) ![Adobe Photoshop](https://img.shields.io/badge/adobe%20photoshop-%2331A8FF.svg?style=for-the-badge&logo=adobe%20photoshop&logoColor=white) ![Gimp](https://img.shields.io/badge/Gimp-657D8B?style=for-the-badge&logo=gimp&logoColor=FFFFFF) ![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white)

</details>
