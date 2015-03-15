# Explanatory application example

A simple array of length 2^p | p € N; N = 16 is created:

`double[ ] arrTime = { 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1. };`
 
A fast wavelet transform using a 20 coefficient Duabechies wavelet is constructed:

`Transform transform = TransformBuilder.create( "Fast Wavelet Transform", "Daubechies 20" );`

The forward transform is applied:

`double[ ] arrHilb = transform.forward( arrTime );`

What has happend and why?

This result was transformed in four hierarchical steps: `16/2=8 then 8/2=4 then 4/2=2 then 2/1=1`

by each hierachical step only the half of each array, the low pass (energy) coefficients are given to the next steps:

`time:  [ s0,       s1,   s2,   s3,  s4,  s5,  s6,  s7, s8, s9, s10, s11, s12, s13, s14, s15 ]`

`hilb1: [ l0,       l1,   l2,   l3,  l4,  l5,  l6,  l7, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

`hilb2: [ ll0,     ll1,  ll2,  ll3, hh0, hh1, hh2, hh3, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

`hilb3: [ lll0,   lll1, hhh0, hhh1, hh0, hh1, hh2, hh3, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

`hilb4: [ llll0, hhhh0, hhh0, hhh1, hh0, hh1, hh2, hh3, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

For the given result in Hilbert space is is one lefting low pass coefficient, keeping the whole energy of the input signal:

`arrHilb[ ] = { 4., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.};`

However, the result is reduced, due to support orthonormality, in each step by a multiplier of 1.4142.. (1./sqrt(2.)). Otherwise the result would look like:

`arrHilb[ ] = { 16., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.};`,

which is then exactly the sum of the input array!

All 15 high pass coefficients (details) are zero, due to the fact that the input array was constant - keeping no differencies. Therefore, this rather simple exampled reveals the power of wavelet application: A loss less data compression of 93.75 % (15/16 * 100 %)!

The reverse transform allows, due to orthogonality (so for orthonormality), a located reconstruction the low and high pass coefficients supported in Hilbert space. This is due to the fact, that each hierarchical step supports by the different mother wavelet lengths (16, 8, 4, and 2) a localiztion.

The reconstruction or reverse transform can be applied by:

`double[ ] arrReco = transform.reverse( arrHilb );`

The result is:

`arrReco[ ] = { 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.};`

The reconstructed (or synthetic space for the used wavelet) should have an absolute error smaller than around 1e-10.

For more applications, have a look in TransformTest.java

For getting all hierarchical steps in, as shown above, try using the following code:

`double[ ][ ] matDecompseHilb = transform.decompose( arrTime );`

The result is a matrix of dimension 5 x 16, keeping the follwoing results:

`time:  [    1.,    1.,    1.,    1.,   1.,     1.,    1.,    1., 1., 1., 1., 1., 1., 1., 1., 1. ]`

`hilb1: [ 1.141, 1.141, 1.141, 1.141, 1.141, 1.141, 1.141, 1.141, 0., 0., 0., 0., 0., 0., 0., 0. ]`

`hilb2: [ 2.,        2.,   2.,    2.,    0.,    0.,    0.,    0., 0., 0., 0., 0., 0., 0., 0., 0. ]`

`hilb3: [ 2.282, 2.282,    0.,    0.,    0.,    0.,    0.,    0., 0., 0., 0., 0., 0., 0., 0., 0. ]`

`hilb4: [    4.     0.,    0.,    0.,    0.,    0.,    0.,    0., 0., 0., 0., 0., 0., 0., 0., 0. ]`,

where one can take each step by reading out the correlating dimension of the matrix; e.g:
`double[ ] arrHilb2 = matDecomposeHilb[ 2 ][ p ];`,

where p should be iterated by a for loop. 

By the recompose method one can reconstruct the time signal from the matrix space:

`double[ ] arrReco = transform.recompose( matDecompseHilb );`

This replace a often requested iteration of stepping transform, that supports the filter coefficients of a certain level or a certain hierarchical step; the decompose just suppports all steps!