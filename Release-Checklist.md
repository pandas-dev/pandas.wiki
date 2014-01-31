### Before a new release
- Send a headsup to pandas-dev at least a few days beforehand to give all insterested
parties time to raise issues. Similarly, open a pre-release issue and solicit 
concerns/issues from commiters and friends of the project about tagging the release
within a few days.
- Make sure whatsnew and release.rst are synchronized and cover
the changes made during the release cycle.
- clear the bug queue, move everything which will not be part of the release
to a new milestone.
- Make sure the builds are green across all platforms we monitor: linux, windows, 
sparc (debian), and freebsd. Although the latter platforms have a small user base,
they're invaluable in flagging incorrect assumptions made in code.
- Make sure a fresh (clear caches) build of the docs succeeds.
- Do a vbench comparison against previous releases to catch perf regressions.
- Review Experimental features from previous releases and see what's
ready to mark as stable. Update docstring/docs as necessary and document in
release notes. Make sure Experimental features are documented as such 
in the release notes/docs.
- Prior to a final release an RC should have been released and announced, followed
by a suitable period (min. two weeks) for bug reports to come in. Once the bug rate
drops off, release the next RC or ship the final.
- Commit a PEP8 storm. At release is the most reasonable time to do it and
some ocassional anti-entropy helps.
- If there are vetted new feature PRs queued for the next major release, add an "Upcoming Features"
section to the ANN and "what's new", including GH PR number to encourage users to test 
master and give feedback early.

### When releasing:
- run `python setup.py sdist`, uninstall cython and make a test install of the tarball to ensure
cython is not required for installation from tarball/pypi (now also part of travis scripts, but check).
- In `setup.py` update the version strings as needed and set ISRELEASED.
- In release notes/whatsnew, update release date and run a spell check.
- tag the commit using an annotated tag. follow established pattern for tags.
Rememeber to push the tag along with the commit. Make sure you don't push unintended tags.
- Follow the release commit immediately with a commit that sets ISRELEASED=False,
and sets up a new empty doc/v0.x.y.z for the next expected version.
- Upload windows binaries to GH releases under the tag.
- Update the website and front page (https://github.com/pydata/pandas-website), rotate docs, etc'.
- Make sure pdf and zipped HTML are available through the website links.
  - Check that the version string are correct. (only running setup.py updates `pandas/version.py`)
  - check that the pdf bookmarks are correct (latex requires multiple passes).
- Send an ANN to the mailing list. include links to both release notes and whatsnew.
- Send an async request to pandas-dev to get the binaries/tarball up on pypi. Follow up.

### After a release
- Once the first RC is released, a feature-freeze is in effect until the final is released,
bug fixes and harmless cleanups only.
- Immediately after a final release a cooldown period (min. two weeks) is in effect, giving 
the users who didn't respond to the RC call-to-test time to report show-stopper bugs.
- If during the cooldown period major regressions are reported, prepare for a 0.x.1 release.
This ensures that a stable version is available to users during the next release cycle.
send a mail to pandas-dev to update all contributors.
- Once the cool down period is over, start merging PRs pending for the new cycle.
- Review shipped versions of big dependencies (numpy, scipy, etc) for the big distros,
adjust env versions of travis to make sure we have coverage for the common env users
run pandas in.


