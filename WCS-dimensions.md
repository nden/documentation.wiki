The examples I will describe  take advantage of the proposed implementation of astropy.coordinates.TransformationGraph.  The WCS object has a _pipeline attribute. 

wcs._pipeline = coordinates.transformations.TranformGraph()

To create the pipeline I can use (I’ll use as an example the ACS pipeline)

wcs.add_transform(DetectorFrame, ImageFrame, det2im_transform)
wcs.add_transform(ImageFrame, FocalFrame, im2foc_transform)
wcs.add_transform(FocalFrame, ICRS, foc2sky_transform)

The interesting part of this is how the transforms are created. 
They are instances of SeparableTransform() and In the examples 
n_inputs=2   (x, y) coordinates.

1. Example: A shift in only one dimension.

offx = models.Shift(-2)
id1 = IdentityTransform(n_inputs=2)
det2im_transform = transforms.SeparableTransform([offx, id1], n_inputs=2, n_outputs=2, inmap=[(0,), (1,)], outmap=[(0,), (1,)])

In [130]: det2im_transform(1,2)
Out[130]: (-1.0, 2.0)


The transform does a shift in x and keeps y as it is.
“inmap” and “outmap” are lists of tuples specifying the input indices.

2. Example: A shift in x and a 2D polynomial in (x, y).

shiftx = transforms.SeparableTransform([offx, id1], n_inputs=2, n_outputs=2, inmap=[(0,), (1,)], outmap=[(0,), (1,)])

poly = transforms.SeparableTransform([p2, id1], n_inputs=2, n_outputs=2, inmap=[(0,1), (1,)], outmap=[(0,1), (1,)])

(If instead of 2D polynomial we had a SIP polynomial, it can be used directly in the SummedModel below.)

im2foc_transform = models.SummedModel([shiftx, poly])
In [136]: im2foc_transform(1,2)
Out[136]: array([ 8.,  4.])

or

im2foc_transform = models.SummedModel([shiftx, sip])

shcrpix = transforms.SeparableTransform([models.Shift(-2048), models.Shift(-1024)], n_inputs=2, n_outputs=2, inmap=[(0,), (1,)], outmap=[(0,), (1,)])

cd_mat = np.array([[  1.29055158e-05,   5.95250061e-06], [  5.02263803e-06,  -1.26448442e-05]])

aft1 = models.AffineTransformation2D(matrix=cd_mat)

tan = models.Pix2Sky_TAN()

 n2c = models.RotateNative2Celestial(crval[0], crval[1], 180)

foc2sky_transform = models.SerialCompositeModel([shcrpix, aft1, tan, n2c])

In [146]: foc2sky_transform(1,2)
Out[146]: (11.967493004521277, 0.0026543351400877117)


4. Example - Add a spectral coordinate to the previous transform - focal plane to world coordinates for a spectral cube

p1 = models.Polynomial1D(2)
p1.parameters = [1,2,3]

world = transforms.SeparableTransform([foc2sky_transform, p1], n_inputs=2, n_outputs=3, inmap=[(0,1), (0,)], outmap=[(0,1), (2,)])

In [151]: world(1,2)
Out[151]: (11.967493004521277, 0.0026543351400877117, 6.0)

