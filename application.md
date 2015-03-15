# Explanatory application example

This should close all open questions on how the code of [JWave](https://github.com/cscheiblich/JWave) is used, what happens -- somehow -- mathematically, and why should I use wavelets!?

Anyway, the following lines are held quick n dirty in using and understanding JWave; keep in mind that there are [much better places ](http://en.wikipedia.org/wiki/Wavelet) for a broader way of understanding wavelets.

### Rather Simple 1-D Example

A simple array of length 2^p | p € N; N = 16 is created:

`double[ ] arrTime = { 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1. };`

If your input signal is not of length 2^p (2, 4, 8, 16, .. ) resample it, split it in matching arrays (blocks) of length .., 64, 128, 256, 512, .. , or use the supported [Ancient Egyptian Decompostion](https://github.com/cscheiblich/JWave/wiki/HowTo) to use the implemented wavelet transform algorithms of JWave.
 
However, a fast wavelet transform using a 20 coefficient Daubechies wavelet is constructed by:

`Transform transform = TransformBuilder.create( "Fast Wavelet Transform", "Daubechies 20" );`,

or alternatively by:

`Transform transform = new Transform( new FastWaveletTransform( new Daubechies20( ) ) );`!

The selected wavelet depends on the requested application. For example, the simple Haar wavelet has two coefficients (1.,1.) as a low pass and the matching (constructed) Haar scaling function as a high pass looks like (1.,-1.). This allows for filtering constant input signals in a loss less way. By higher order wavelets there is the possibility to filter higher order input signals loss less; related to the characteristic and the "vanishing moments" of the selected wavelet.

Anyway, the forward transform is applied by:

`double[ ] arrHilb = transform.forward( arrTime );`

Now what has happend and why?

The input was transformed in four hierarchical steps: 

`first 16/2=8 (8 low pass & 8 high pass) then 8/2=4 then 4/2=2 then 2/1=1`

By each hierachical step only the half of each array, the low pass (energy) coefficients, is given to each next step:

`time:  [ s0,       s1,   s2,   s3,  s4,  s5,  s6,  s7, s8, s9, s10, s11, s12, s13, s14, s15 ]`

`hilb1: [ l0,       l1,   l2,   l3,  l4,  l5,  l6,  l7, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

`hilb2: [ ll0,     ll1,  ll2,  ll3, hh0, hh1, hh2, hh3, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

`hilb3: [ lll0,   lll1, hhh0, hhh1, hh0, hh1, hh2, hh3, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

`hilb4: [ llll0, hhhh0, hhh0, hhh1, hh0, hh1, hh2, hh3, h0, h1,  h2,  h3,  h4,  h5,  h6,  h7 ]`

The result in Hilbert space of step 4 (hierarchy 4) is only one single low pass coefficient! The cofficient is representing the whole "energy" of the input signal (try recalculating it mathematically):

`arrHilb[ ] = { 4., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.};`

This is due to reducing the result of each step by a multiplier of 1.4142, which is the root square of 2. (1./sqrt(2.)), for supporting orthonormality instead ot orthogonality; look at [Haar Orthogonal](https://github.com/cscheiblich/JWave/blob/master/src/math/jwave/transforms/wavelets/haar/Haar1Orthogonal.java) supporting some ASCII art. Otherwise the result would look like:

`arrHilb[ ] = { 16., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.};`,

which is then exactly the sum of all coefficients of the input array and not the energy!

A over 25 year old brilliant, hand writen paper describes this mathematically: [Ephraim Feig, IBM Research, Algebraic Structure of the Discrete Cosine Transform](https://web.njit.edu/~akansu/NJITSYMP1990/FeigNJIT1STWAVELETSSYMPAPRIL301990.pdf) on the first symposium for wavelets.

However, the left 15 high pass coefficients (details) are all zero. This is due to the input array was constant -- it is just keeping no differencies and makes it a brillant example. Therefore, the rather simple example reveals already the power of wavelet applications: A loss less data compression of 93.75 % (15/16 * 100 %)!

The resut is looking the same for each used wavelet, while each orthogonal or bi-orthogonal wavelet has the ability to filter constant parts; e.g. Haar wavelet. (1.,1.) low pass and (1.,-1.) high pass can only filter constant parts, due to one vanishing moment.

By using a Duabechies 20 wavelet on real (time, audio, image, streaming, .. whatever) signals, the possiblity of reaching such high compression rates arises by the invested computation power; the wavelet has 40 coefficients that have to be calculated in each step, instead of 2 as by the Haar. Mathematically, wavelets can filter, or compress loss less, input signals up to a functional order matching their "vanising moments" (look in literature); in JWave it goes like: e. g. Symlet7 => 7th order filtering.

Due to orthogonality (so for orthonormality) of the implemented wavelets, the reverse transform allows for a located reconstruction of the low and high pass coefficients supported in Hilbert space; in each hierarchical forward step the different mother wavelet lengths (16, 8, 4, and 2) supports a localiztion.

The reconstruction or reverse transform can be applied by:

`double[ ] arrReco = transform.reverse( arrHilb );`

The result is:

`arrReco[ ] = { 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.};`

The reconstructed or the created synthetic space by this used wavelet should have an absolute error smaller than around 1e-10.

For more applications, have a look in [TransformTest.java](https://github.com/cscheiblich/JWave/blob/master/src/math/jwave/TransformTest.java).

### Often requested stepping or iteration methods

For getting all hierarchical steps as output, try using the following code:

`double[ ][ ] matDecompseHilb = transform.decompose( arrTime );`

The result is a matrix of dimension 5 x 16, keeping the follwoing results:

`time:  [    1.,    1.,    1.,    1.,   1.,     1.,    1.,    1., 1., 1., 1., 1., 1., 1., 1., 1. ]`

`hilb1: [ 1.141, 1.141, 1.141, 1.141, 1.141, 1.141, 1.141, 1.141, 0., 0., 0., 0., 0., 0., 0., 0. ]`

`hilb2: [ 2.,        2.,   2.,    2.,    0.,    0.,    0.,    0., 0., 0., 0., 0., 0., 0., 0., 0. ]`

`hilb3: [ 2.282, 2.282,    0.,    0.,    0.,    0.,    0.,    0., 0., 0., 0., 0., 0., 0., 0., 0. ]`

`hilb4: [    4.     0.,    0.,    0.,    0.,    0.,    0.,    0., 0., 0., 0., 0., 0., 0., 0., 0. ]`,

where you can take each step by reading out the selected dimension of the matrix; e.g:
`double[ ] arrHilb2 = matDecomposeHilb[ 2 ][ p ];`,

where p should be iterated by a for loop. 

By the recompose method you can reconstruct the time signal from the matrix space:

`double[ ] arrReco = transform.recompose( matDecompseHilb );`

This replace a often requested iteration of stepping transform, that supports the filter coefficients of a certain level or a certain hierarchical step; the decompose just suppports all steps of stepping or iteration methods at once!