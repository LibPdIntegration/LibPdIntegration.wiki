As LibPdIntegration relies on separate libpd binaries for each platform you're targeting, if you are targeting a platform that is not included in this repository, you will need to build your own copy of libpd.

The necessary steps may vary from platform to platform, but there are 2 steps that you will need to carry out for any platform you target:

1. Checkout libpd from [here](https://github.com/libpd/libpd) (note that you will have to use git for this; downloading a zip from github will miss out necessary files).
2. Pass in `MULTI=true` to the Makefile. This will ensure multi-instance support is included. Without this you will only be able to run a single instance of LibPdIntegration in your Unity project.