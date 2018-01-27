http://python-packaging.readthedocs.io/en/latest/dependencies.html
.gitignore 

/gitattributes 

.tavis.yml 

README.md 

requirements.txt 

setup.py 
[setuptools](http://setuptools.readthedocs.io/en/latest/setuptools.html)
Enhancement to python distutils that allows devs to more easily build and distribute python packages, especially one that have dependencies on other packages.

find_packages() takes a source directory and two lists of package name patterns to exclude and include. If omitted, the source directory defaults to the same directory as the setup script. Some projects use a src or lib directory as the root of their source tree, and those projects would of course use "src" or "lib" as the first argument to find_packages(). (And such projects also need something like package_dir={'':'src'} in their setup() arguments, but that’s just a normal distutils thing.)