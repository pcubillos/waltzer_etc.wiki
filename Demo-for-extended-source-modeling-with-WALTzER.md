# Demo to model extended sources with WALTzER

### Index

- [Power-law Sources](#generate-power-law-sources)
- [Cross-dispersion Profile](#integrate-a-2d-source)
- [WALTzER 2D data](#compute-waltzer-2d-data-cross-dispersion-vs-spectral)
- [WALTzER Simulations](#simulate-waltzer-spectra)

## Generate power-law sources

```python
# def power_law_source():
import waltzer_etc.extended as wex 
import matplotlib.pyplot as plt 
plt.ion()

# A power-law-source
radius = 4.0 
pow_law_index = 0.5 
band = 'vis'
# Select the wide, medium, or narrow end of the slit, and an offset w.r.t. that position
slit_pos = 'narrow'
offset = (0, 0)
source_2d, xd_arcsec, d_arcsec, xd_loc, disp_loc = wex.power_law_source(
    radius, pow_law_index, band, slit_pos, offset,
)
# Show 2D source
ax = wex.display_2d_source(source_2d, xd_loc, disp_loc, radius)
plt.savefig('power_law_source.png', dpi=300)
```
<img width="600" alt="fig_power_law_source" src="https://github.com/user-attachments/assets/471c62e9-1ff9-4879-8d95-fb5614db34fc" />


```python
# Set the power-law index to zero for a solid source with no emission outside radius
radius = 4.0 
pow_law_index = 0.0 
band = 'vis'
slit_pos = 'medium'
offset = (0, 0)
source_2d, xd_arcsec, d_arcsec, xd_loc, disp_loc = wex.power_law_source(
    radius, pow_law_index, band, slit_pos, offset,
)
ax = wex.display_2d_source(source_2d)
plt.savefig('power_law_source_flat.png', dpi=300)
```
<img width="600" alt="fig_power_law_source_solid" src="https://github.com/user-attachments/assets/8e429819-0a3d-412e-a8e0-77a020c43ba0" />

## Integrate a 2D source

This script shows how the source profile looks when integrated along the dispersion axis:

```python
from waltzer_etc import Detector
import waltzer_etc.extended as wex 
import numpy as np
import matplotlib.pyplot as plt 
plt.ion()

radius = 5.0 
pow_law_index = 0.6 
det = Detector('vis')
slit_pos = 'medium'
offset = (0, 0)
source_2d, xd_arcsec, disp_arcsec, xd_loc, disp_loc = wex.power_law_source(
    radius, pow_law_index, det.band, slit_pos, offset,
)
ax = wex.display_2d_source(source_2d, xd_loc, disp_loc, radius)

source_1d, cross_disp, slit_area = wex.dispersion_integral(
    source_2d, xd_arcsec, disp_arcsec, det,
)
# Pseudo-normalization by slit-width
width0 = slit_area[np.searchsorted(cross_disp, xd_loc)]
width_scale = width0 / slit_area

fs = 12
fig = plt.figure(5)
plt.clf()
fig.set_size_inches(5.75, 5.5)
plt.subplots_adjust(0.11, 0.1, 0.98, 0.95, hspace=0.45)
ax = plt.subplot(211)
plt.plot(cross_disp, source_1d, c='royalblue')
plt.axvline(xd_loc, dashes=(6,1), color='xkcd:goldenrod')
plt.ylim(bottom=0.0)
plt.ylabel('Flux (mJy)', fontsize=fs)
plt.xlabel('Cross-dispersion (arcsec)', fontsize=fs)
ax.set_title("'Jumps' due to changes in slit width")
ax.tick_params(direction='in', which='both', labelsize=fs-1)

ax = plt.subplot(212)
plt.plot(cross_disp, source_1d * width_scale, c='xkcd:green')
plt.axvline(xd_loc, dashes=(6,1), color='xkcd:goldenrod')
plt.xlabel('Cross-dispersion (arcsec)', fontsize=fs)
plt.ylabel('Flux (mJy)', fontsize=fs)
ax.set_title("Flux scaled by with of the slit")
plt.savefig('fig_waltzer_source_profile.png', dpi=300)
```

<img width="600" alt="fig_waltzer_source_profile" src="https://github.com/user-attachments/assets/6f9e33e3-2e5c-4355-b844-962c3bbd59c4" />


## Compute WALTzER 2D data (cross-dispersion vs spectral)

TBD

## Simulate WALTzER spectra

TBD