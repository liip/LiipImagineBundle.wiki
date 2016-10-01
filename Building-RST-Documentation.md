*__Note:__ The following guide assumes a Debian/Ubuntu-derivative operating system. You may need to amend the instructions and example commands for your system if running an alternate flavor of Linux. Non-Linux operating systems are not officially supported at this time.*

# Dependencies

The following system packages are required:
- python-sphinx
- python-pip
- sphinx-php

The first two dependencies provide the required [Python documentation generator](http://www.sphinx-doc.org/) executable and [package manager](https://pypi.python.org/pypi/pip):

```
sudo apt install python-sphinx python-pip
```

The last dependency is a [fabpot](https://github.com/fabpot)-maintained Python extension required for PHP-specific Sphinx extensions:

```
sudo pip install git+https://github.com/fabpot/sphinx-php.git 
```

# Building

To build the RST documentation, the files from this project need to be copied and built inside a copy of [symfony/symfony-docs](https://github.com/symfony/symfony-docs).

```
git clone https://github.com/symfony/symfony-docs
```