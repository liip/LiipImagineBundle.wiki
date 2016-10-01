# Dependencies & Setup

## Assumptions

The following guide assumes a Debian/Ubuntu-derivative. Make the required changes for your specific OS if needed.

## Dependencies

The following system packages are required:
- python-sphinx
- python-pip
- sphinx-php

The first two dependencies can be installed using `apt`:

```
sudo apt install python-sphinx
```

The second requirement is maintained by `fabbot` on Git and must be manually installed:

```
sudo pip install git+https://github.com/fabpot/sphinx-php.git 
```