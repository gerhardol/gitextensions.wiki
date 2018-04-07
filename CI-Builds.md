In addition to the official Git Extensions [releases](https://github.com/gitextensions/gitextensions/releases), there are more regular builds available to use.

These builds:

- Come straight from the continuous integration (CI) server.
- Are `.zip` files (no installer), 'portable' format.
- Are not guaranteed to even work, so use at your own risk!

There are two streams for builds:

- [`master`](https://ci.appveyor.com/project/gitextensions/gitextensions/branch/master/artifacts) contains improvements intended for the next major release (3.0), though has the highest chance of bugs. (Mono is not supported.)
- [`2.51`](https://ci.appveyor.com/project/gitextensions/gitextensions/branch/release/2.51/artifacts) contains bug fixes intended for the next incremental release. (The packages are for both Windows and Mono.)