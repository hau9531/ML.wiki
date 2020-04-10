1. Radius : 
The radius of an individual nucleus is measured by averaging the length of the radial line segments
defined by the centroid of the snake and the individual snake points.

2. Perimeter : 
The total distance between the snake points constitutes the nuclear perimeter.

3. Area : 
The nuclear area is measured simply by counting the number of pixels on the interior of the snake and
adding one-half of the pixels in the perimeter.

4. Compactness : 
Perimeter and area are combined1 to give a measure of the compactness of the cell nuclei using the
formula perimeter2/area. This dimensionless number is minimized by a circular disk and increases
with the irregularity of the boundary. However, this measure of shape also increases for elongated cell
nuclei, which do not necessarily indicate an increased likelihood of malignancy. The feature is also
biased upward for small cells because of the decreased accuracy imposed by the digitization of the sample.
We compensate for the fact that no single shape measurement seems to capture the idea of irregular"
by employing several different shape features.

5. Smoothness : 
The smoothness of a nuclear contour is quantified by measuring the difference between the length of
a radial line and the mean length of the lines surrounding it. This is similar to the curvature energy
computation in the snakes.

6. Concavity : 
Figure 3: Radial Lines Used for Smoothness Computation
In a further attempt to capture shape information we measure the number and severity of concavities
or indentations in a cell nucleus. We draw chords between non-adjacent snake points and measure the
extent to which the actual boundary of the nucleus lies on the inside of each chord (see Figure 4).
This parameter is greatly affected by the length of these chords, as smaller chords better capture small
concavities. We have chosen to emphasize small indentations, as larger shape irregularities are captured
by other features.

7. Concave Points : 
This feature is similar to Concavity but measures only the number, rather than the magnitude, of
contour concavities.

8. Symmetry : 
In order to measure symmetry, the major axis, or longest chord through the center, is found. We then
measure the length difference between lines perpendicular to the major axis to the cell boundary in
both directions. See Figure 5. Special care is taken to account for cases where the major axis cuts the
cell boundary because of a concavity.

9. Fractal Dimension : 
The fractal dimension of a cell is approximated using the "coastline approximation" described by
Mandelbrot.9 The perimeter of the nucleus is measured using increasingly larger 'rulers. As the
ruler size increases, decreasing the precision of the measurement, the observed perimeter decreases.
See Figure 6. Plotting these to values on a log scale and measuring the downward slope gives (the
negative of) an approximation to the fractal dimension. As with all the shape features, a higher value
corresponds to a less regular contour and thus to a higher probability of malignancy.

10. Texture :
The texture of the cell nucleus is measured by finding the variance of the grayscale intensities in the
component pixels.
All of the shape features were verified using idealized phantom cells. They were shown to increase as the
boundaries became less regular, and to be largely uncorrelated with the size of the contour.
The mean value, extreme (largest) value and standard error of each feature is computed for each image.
The extreme values are the most intuitively useful for the problem at hand, since only a few malignant cells
may occur in a given sample.