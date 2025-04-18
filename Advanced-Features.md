For developers who would love to contribute, first of all let me say thanks on behalf of the whole team :heart: 

We are very open to the idea of others replicating and even continoung this project, and we hope if any does, it brings as if not more joy to you than it did to us.

# Alsa tests
There are some extra tests just for the input alsa code, these can be found in tests/alsa
They are not linked to Cmake/ Ctest as they require an input device for the test to run/ atleast they do not use a mocking framework rn.

# init.sh
init.sh installs all the required packages, but also edits your bash rc to do a couple things.
when you open bash the websockets, alsa and choordinator exectuable all get setup and ran in turn making for a perfect use everytime you startup your pi.
however you do not want to run init.sh twice, as the bashrc would have these files added numerous times. 
If you have a better solution to this please do add it :)

# compiling
the ./compile.sh scripts puts it all into ./build
this is to avoud cluterung the route directory, so with this the choordinator exectuable is ./build/src/main

# ci/cd
if you want to check your code works without setting up your pi, just push to main and let the CI do the work for you :sunglasses:, compiling, linting and testing :trophy:  

