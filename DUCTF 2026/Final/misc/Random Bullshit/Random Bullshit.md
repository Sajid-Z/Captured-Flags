===============================================================================
DUCTF 2026 - Random Bullshit Writeup
Category: misc
Points: 500
Author: redrum
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
"Random Bullshit" - a single CSV of seemingly meaningless numbers, paired
with a troll image. Flag Format : DUCTF{flag}

FILES PROVIDED:
--------------
- observations.csv  (123,405 rows, 3 float columns each)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   The file is 123,405 rows of three floating-point values, e.g.:

       -142.88827,-27.77786,-96.96425
       -143.3959,-32.58438,-90.82419
       ...

   Treated as a point cloud of 3D observations. Basic statistics:
   - col0: ~uniform, std 67.1
   - col1: ~Gaussian (bell-shaped marginal), std 7.25
   - col2: ~uniform-ish, std 24.9
   - corr(col0,col2) = 0.991  ->  columns 0 and 2 are nearly collinear.

   The near-collinearity means the "3D" data actually lives on a 2D plane
   (plus a thin noise direction). Classic "the data IS a picture" setup.

2. REDUCE TO THE IMAGE PLANE (PCA)

   Center the data and take the SVD. Singular values (per-sample):

       71.54 , 6.75 , 3.12

   Two large components (the image plane) and one small one (the noise
   perpendicular to the plane). Project every point onto PC0 (x) and
   PC1 (y). PC0 is the uniform wide axis; PC1 is the Gaussian short axis
   (text is vertically centred, so the row marginal looks Gaussian).

3. DENSITY = BRIGHTNESS

   The generator is rejection sampling: each point is drawn over a hidden
   bitmap with probability proportional to pixel brightness, then mapped
   through a linear transform into 3D with additive noise. So POINT DENSITY
   reconstructs the image.

   Build a 2D histogram of (PC0, PC1). A faint sheared pattern of denser
   dots appears - regularly spaced columns = text pixels.

4. RECTIFY AND READ

   - The raw PC0/PC1 histogram showed the text MIRRORED, so flip the x axis
     (x -> -x).
   - Light Gaussian smoothing (sigma ~0.6) plus thresholding at a high
     density percentile removes the uniform background noise and leaves the
     glyphs.

       import numpy as np
       from scipy.ndimage import gaussian_filter
       d  = np.loadtxt('observations.csv', delimiter=',')
       dc = d - d.mean(0)
       _,_,Vt = np.linalg.svd(dc, full_matrices=False)
       p = dc @ Vt.T
       x, y = -p[:,0], p[:,1]                 # flip x to un-mirror
       H,_,_ = np.histogram2d(x, y, bins=(260,60))
       img = gaussian_filter(H, 0.6)
       # imshow(img.T, origin='lower', cmap='magma')

   The reconstructed image spells the flag out in a pixel font.

5. PIN DOWN THE AMBIGUOUS GLYPHS

   At low effective resolution a few glyphs morph between renders
   (n vs h, H vs W, 0 vs O). Zooming into each section at native pixel
   scale and cross-checking case resolved them:
   - the laugh is "W4_W4" (not H4_H4)
   - the middle word uses a capital letter O, not the digit 0: "hOiL31"

   First submission DUCTF{KiChU_h0iL31_W4_W4} was rejected purely because of
   the 0-vs-O swap; fixing it to a capital O gave the accept.

6. VERIFY

   Flag submitted and accepted.

TOOLS USED:
-----------
- Python (numpy, scipy.ndimage, matplotlib)
- PCA / SVD for dimensionality reduction
- 2D density histograms for image reconstruction

FLAG: DUCTF{KiChU_hOiL31_W4_W4}
