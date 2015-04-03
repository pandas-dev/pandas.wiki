GitHub uses the `CONTRIBUTING.md` file to display contributing guidelines in the pull request interface.

The original source file for the contributing guidelines is a reStructuredText file in the pandas documentation. To generate `CONTRIBUTING.md`, we used [pandoc](http://johnmacfarlane.net/pandoc/) with the following command:

    pandoc doc/source/contributing.rst -t markdown > CONTRIBUTING.md