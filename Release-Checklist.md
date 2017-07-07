### Before a new release
- clear the bug queue, move everything which will not be part of the release
to a new milestone.
- Make sure the builds are green across all platforms we monitor: linux, windows, 
macosx. 
- Do an asv comparison against previous releases to catch perf regressions.
- Review Experimental features from previous releases and see what's
ready to mark as stable. Update docstring/docs as necessary and document in
release notes. Make sure Experimental features are documented as such 
in the release notes/docs.
- Clean up release.rst and whatsnew.rst, make sure no all needed commits are documented.
run a spellcheck. 
- Run a full doc build and make sure everything is clean: 
  `./make.py clean; ./make.py; ./make.py zip_html;  ./make.py latex_forced`
  Check the output, check whatsnew and release.rst for formatting errors.
- run ``build_dist.sh``, uninstall cython and make a test install of the tarball to ensure
cython is not required for installation from tarball/pypi (now also part of travis scripts, but check).
- Open a pre-release issue and mention related parties. Send a headsup to pandas-dev.
  This should be at least a few days to a week before the release.

### Updating pandas-website
- clone the repo: ``https://github.com/pandas-dev/pandas-website.git``
- update the ``.rst`` files and ``_themes/pydata/layout.html`` when adding a new version
- commit and push
- on the ``pydata.org`` server (can also push/pull from the server):
  * go to ``/www/pandas``
  * pull the repo
  * build the docs: ``python make.py``
  * refresh the server: ``python upload.py`` (it should update almost immediately)

### Release candidate
- Make an empty commit: `git commit --allow-empty -m 'RLS: v0.18.0rc2'`
- Tag the commit using an annotated tag. `git tag -a v0.18.0rc2 -m "Version 0.18.0rc2"`
- Build locally to test the tag
- Push the RLS commit and tags: ``git push upstream master --follow-tags`` (or the appropriate maintenance branch for minor releases, instead of master)
- ``build_dist.sh`` & generate windows binaries. / generate conda packages
- Create a new github release: https://github.com/pandas-dev/pandas/releases, and upload
- Send out a release candidate announcement similar to below (except for the python-announce list)
- Samples:
  * [0.18rc2](https://groups.google.com/forum/#!topic/pydata/XiyF7kpozqk)
  * [0.18rc1](https://groups.google.com/forum/#!topic/pydata/izaTcjLmY1g)
  * [0.17rc2](https://groups.google.com/forum/#!topic/pydata/k03SQiBG3jc)
  * [0.17rc1](https://groups.google.com/forum/#!topic/pydata/xeJWmewJboA)
  * [0.16rc1](https://groups.google.com/forum/#!topic/pydata/IahnI8gYD8o)
  * [0.15rc1](https://groups.google.com/forum/#!topic/pydata/36tu9MYhYmA)
  * [0.14rc1](http://groups.google.com/forum/#!topic/pydata/Bx8oiSAZwOc)
  * [0.13rc1](http://groups.google.com/forum/#!searchin/pydata/pandas00.13.00release/pydata/OHutLByJvK0/_Y6pD66eefwJ)
  * [scipy 0.14rc](http://numpy-discussion.10968.n7.nabble.com/ANN-Scipy-0-14-0-release-candidate-1-td37231.html)
  * [numpy 1.6rc](http://groups.google.com/forum/#!topic/numpy/AT3nOQAK5l4)

### When releasing
- Call a hold on master in the pre-release issue before you start.

#### Update documentation
- Get commits since last release:  
  `git log v0.18.1.. --format='%an#%s' | grep -v Merge > commits`
- Include a summary by contributor in release notes (`release.rst`):  
  `cat commits | gawk -F '#' '{ print "- " $1 }' | sort | uniq`
- Run [release_stats.sh](https://github.com/pandas-dev/pandas/blob/master/release_stats.sh) to get number of contributors and commits.
- In release notes/whatsnew, update release date.
- Update release notes (`release.rst` with highlights of whatsnew).

#### Tagging
- Make an empty commit: `git commit --allow-empty -m "RLS: v0.18.2"`
- Tag using an annotated tag. `git tag -a v0.18.2 -m "Version 0.18.2"`
- Test (see below) before pushing the tag!

#### Testing
Create an actual conda package for the build; install into a clean environment, and use
``pd.test()``. If anything comes up as failing then this should be addressed. Note that 
if you are tagged at this point (so this runs as the ``release``), and you have to fix
something then delete the tag and start over (DO NOT delete the tag if you have pushed!!!!!).

You can also 'simulate' the release run by: ``pd.test(raise_warnings='release')``.

```
# build a conda package
conda build ./conda.recipe --numpy 1.11 --python 2.7 -q --output

# fresh conda env
conda create -n pandas_0.18.2_test python=2.7 pandas nose

# build and install into that env
conda install -n pandas_0.18.2_test pandas --use-local

# switch to that env & test
source activate pandas_0.18.2_test
import pandas as pd
pd.test()
```
- verify testing on windows
- Double check everything. Once you push the commit there's no changing history.

#### Push tag / github release
- Push the commits ``git push https://github.com/pandas-dev/pandas.git master``
- Push the tag! ``git push --tags https://github.com/pandas-dev/pandas.git master``. 
- This will cause a new release on [github](https://github.com/pandas-dev/pandas/releases), which will cause folks (grokhle) to create the windows binaries.
- Inform conda that their is a new release.
- Edit the github release to have the ANN message, then publish it. You may have to re-edit to have the correct doc pointers (to release docs)

### Build Source Distributions

- Create with ``build_dist.sh`` (this does ``python setup.py sdist --formats=gztar``, but ensures you have a clean repo)
- Upload the source .tar.gz to the Github release, and use this URL for conda-forge packages, rather than the one automatically created by Github. The Github may have its SHA changed if the release page is edited.

#### Start Binary Builds

- **Windows wheels**
  - Built automatically when the release is published to Github (takes a couple of hours)
  - Download from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pandas)

- **Mac & manylinux wheels**
  - Rerun the travis build to create the mac/manylinux wheels [here](https://travis-ci.org/MacPython/pandas-wheels) and [here](https://github.com/MacPython/pandas-wheels/pull/14/commits/abf18f2daa1bfdf40221c8bd3062586a62e6cceb) for an example
  - Download mac/manylinux wheels from [here](http://wheels.scipy.org/); Note that our *daily* dev builds are also hosted [here](http://8b8c47f30575e674b56d-47bd50c35cd79bd838daf386af554a83.r59.cf2.rackcdn.com/)

- **`conda-forge` packages**:
  - Create conda-forge packages for the new release
  - PR to https://github.com/conda-forge/pandas-feedstock with an update of the version string/build number/sha256 string (see eg https://github.com/conda-forge/pandas-feedstock/commit/48e3d6760f49666588d8ba7e398822465fca6716)
  - Get the SHA256 by downloading the released `.tar.gz` and running `openssl dgst -sha256`
  - Ensure that the build number is reset to 0
  - Don't forget to check if you need to rerender: `conda update conda-smithy` and `conda smithy rerender`


#### Upload distributions to PyPI
  - Only upload to PyPI when Mac, Linux, and Windows wheels are all available.
  - Copy the source distributions ``.tar.g`` and all of the Mac, Linux, and Windows wheels into a folder (e.g. `dist`)
  - Upload to PyPI with ``twine upload dist/*``
  - Hide the release until ready to announce (make sure to Unhide the prior release)
  - Original reference to this process [here](https://groups.google.com/forum/#!topic/pydata/Bx8oiSAZwOc)

#### Update the docs

- Upload new docs to website server, archive a copy of the new version in the appropriate dir.
- See https://github.com/pandas-dev/pandas/wiki/Building-and-uploading-the-official-documentation how to upload the docs.
- Make sure the pdf and zipped HTML links on the documentation front page are available.
  - Check that the version string are correct. 
  - check that the pdf bookmarks are correct (latex requires multiple passes).

#### Update pandas-website

Update pandas-website with blurbs and links, push to GH, upload to website server.

- clone ``pandas-website``
- update ``_static\pydata\layout.html`` to include the new versions
- update ``index.rst`` to highlite the new release
- commit and push

Update online:

- login ``pandas.pydata.org``
- pull in the changes
- build the docs ``python make.py html``
- restart web service ``python upload.py`` from ``~/www``

You can also build locally and push:

- ``python make.py``
- ``python upload.py``

#### The announcement
- Make sure everything is in place
  - pypi binaries for windows, mac wheels, source
  - docs built and published
  - website updated
- Send an ANN to the mailing list. include links to both release notes and whatsnew.
- Include highlights, important changes and and preview upcoming features in the next release.
- Specify expected date for next release.
- Include links to pypi, binaries, docs, whatsnew and full release notes.
- Include a Thanks section
- Samples here: 
  * [0.19.0](https://groups.google.com/forum/#!topic/pydata/czhBNkQZGFA)
  * [0.18.1](https://groups.google.com/forum/#!topic/pydata/VCvVVI0dKOM)
  * [0.18.0](https://groups.google.com/forum/#!topic/pydata/VXPVa4QVVMI)
  * [0.17.1](https://groups.google.com/forum/#!topic/pydata/dyZsC4SiolQ)
  * [0.17.0](https://groups.google.com/forum/#!topic/pydata/2nUh2UenY_o)
  * [0.16.2](https://groups.google.com/forum/#!topic/pydata/slgCenzHrZU)
  * [0.16.1](https://groups.google.com/forum/#!topic/pydata/rc9sZV81RtU)
  * [0.16.0](https://groups.google.com/forum/#!topic/pydata/4KKZFpxS_4o)
  * [0.15.2](https://groups.google.com/forum/#!topic/pydata/A48I-Mu6RUk)
  * [0.15.1](https://groups.google.com/forum/#!topic/pydata/NDY11PDTL9w)
  * [0.15.0](https://groups.google.com/forum/#!topic/pydata/6tG903k02KU)
  * [0.14.1](https://groups.google.com/forum/#!topic/pydata/kTDutuXEBs0)
  * [0.14.0](https://groups.google.com/forum/#!topic/pydata/wHM435aVjUw)
  * [0.13.1](https://groups.google.com/forum/#!topic/pydata/bp8bioTbDWM)
  * [0.13.0](https://groups.google.com/forum/#!searchin/pydata/ANN/pydata/7RT82JwDmbg/Pdw3MssGN3gJ)
  * [0.11.0](https://groups.google.com/forum/#!searchin/pydata/pandas$20release/pydata/g-8q58WZNvs/La7b5FvPP04J)
- send announcements to pydata@googlegroups.com, numpy-discussion@scipy.org, python-announce-list@python.org, scipy-user@scipy.org, pandas-dev@python.org


#### Finish
- Close the Milestone on github

#### Start the new cycle

When finishing a major release we have a few extra steps to ensure that
the development version is always ahead of the backports version.

- Create a backports branch off the release commmit, e.g. `git checkout -b 0.20.x`
- Push that to upstream: `git push -u upstream 0.20.x`
- Switch back to master and make a new commit to start the next cycle
    - `git checkout master`
    - `git commit --allow-empty -m 'DEV: Start 0.21 cycle'`
    - `git tag -a v0.21.0.dev0 -m 'Version 0.21.0 start'`
    - `git push upstream master --follow-tags`
- Ensure that a whatsnew file is available for the next major and minor releases

### Release engineering 
- Before a major release, we do an RC. 
- after the RC there is a feature freeze in effect.
- When a major version is release, a cooldown period is in effect. No breaking changes
allowed until a bugfix release is out or the team decides to skip doing it. (Wait minimum two-three
 weeks after major release to gather critical bug reports).
- Review shipped versions of big dependencies (numpy, scipy, etc) for the big distros,
adjust env versions of travis to make sure we have coverage for the common env users
run pandas in.