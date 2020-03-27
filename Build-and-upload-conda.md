# Conda

### Build

To build the conda package, you need to have conda-build installed (```conda install conda-build```). Then, use the command ```conda build conda-recipes -c conda-forge``` from root directory of the package. Read through the build log, there is the path to the package. Save this as you will need it to upload the package.

### Upload

To upload the pyfwfr package to the repo, you need write access. Contact the package maintainers if you believe you should have access. Once you have access, install the Anaconda client (```conda install anaconda-client```).
Then:
```
anaconda login
anaconda upload --user artemis-analytics <path to package>
```