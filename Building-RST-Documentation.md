*__Note:__ The following guide assumes a Debian/Ubuntu-derivative operating system. You may need to amend the instructions and example commands for your system if running an alternate flavor of Linux. Non-Linux operating systems are not officially supported at this time.*

# Dependencies

The following system packages are required:
- python-sphinx
- python-pip
- make
- sphinx-php

The first two dependencies provide the required [Python documentation generator](http://www.sphinx-doc.org/) executable and [package manager](https://pypi.python.org/pypi/pip). The `make` build tool is required to take advantage of the provided Symfony build script.

```
sudo apt install python-sphinx python-pip make
```

The last dependency is a [fabpot](https://github.com/fabpot)-maintained Python extension required for PHP-specific Sphinx extensions:

```
sudo pip install git+https://github.com/fabpot/sphinx-php.git 
```

# Building

## 1. Clone Imagine Bundle

To begin, first clone [this repository](https://github.com/liip/LiipImagineBundle) and enter the repository root directory.

```
git clone https://github.com/liip/LiipImagineBundle.git && cd LiipImagineBundle
```

## 2. Clone Symfony Documentation

Next, clone the official [Symfony documentation](https://github.com/symfony/symfony-docs) repository and enter this repository root directory.

```
git clone https://github.com/symfony/symfony-docs && cd symfony-docs
```

## 3. Sym-link Imagine Docs

Create a symbolic link to the Imagine Bundle documentation directory from within the Symfony documentation repository.

```
ln -s ../Resources/doc/ liip-imagine-bundle
```

## 4. Compile the Docs

Now we're ready to compile the documentation! Enter the `_build` directory and execute `make`.

```
cd _build
make html
```

## 5. View Resulting HTML

Assuming you do not receive any compilation errors, you can view the Imagine Bundle HTML documentation using your browser of choice. The below example uses Chrome:

```
google-chrome html/liip-imagine-bundle/index.html
```