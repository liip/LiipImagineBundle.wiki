|       Travis-CI        |        Style-CI         |        Downloads        |         Release         |
|:----------------------:|:-----------------------:|:-----------------------:|:-----------------------:|
| [![Travis](https://src.run/shield/liip/LiipImagineBundle/travis.svg)](http://travis-ci.org/liip/LiipImagineBundle) | [![Style CI](https://src.run/shield/liip/LiipImagineBundle:2515323/styleci.svg)](https://styleci.io/repos/2515323) |[![Downloads](https://src.run/shield/liip/LiipImagineBundle/packagist_dt.svg)](https://packagist.org/packages/liip/imagine-bundle) | [![Latest Stable Version](https://src.run/shield/liip/LiipImagineBundle/packagist_v.svg)](https://packagist.org/packages/liip/imagine-bundle) | 

# Overview

*This bundle provides an image manipulation abstraction toolkit for [Symfony](http://symfony.com/)-based projects.* The following list offers a brief feature highlight of available functionality provided by this package:

- [Filter Sets](http://symfony.com/doc/master/bundles/LiipImagineBundle/basic-usage.html): Using any Symfony-supported configuration language (such as YML and XML), you can create *filter set* definitions that specify transformation routines. These include a set of *filters* and *post-processors*, as well as other, optional parameters.
- [Filters](http://symfony.com/doc/master/bundles/LiipImagineBundle/filters.html): Many built-in filters are provided, allowing the application of common transformations. Examples include `thumbnail`, `scale`, `crop`, `strip`, `watermark`, and many more. Additionally, [custom filters](http://symfony.com/doc/master/bundles/LiipImagineBundle/filters.html#filter-custom) are supported.
- [Post-Processors](http://symfony.com/doc/master/bundles/LiipImagineBundle/post-processors.html): This component allows for the modification of the resulting binary file created by filters. Examples include `jpegoptim`, `optipng`, `cjpeg`, and `pngquant`. Additionally, [custom post-processors](http://symfony.com/doc/master/bundles/LiipImagineBundle/post-processors.html#post-processors-custom) are supported.

## Documentation

Complete reference documentation is hosted in the [Imagine Bundle](http://symfony.com/doc/master/bundles/LiipImagineBundle/index.html) chapter of the Symfony [bundle documentation](http://symfony.com/doc/bundles/). If you discover any abnormalities within the documentation, open a [new issue](https://github.com/liip/LiipImagineBundle/issues/new) so we can correct it.

## Issues

Have you encountered an unexpected behavior or are you having trouble understanding proper configuration or usage of this package? No worries, we're glad to help! Many active project contributors frequent the issue tracker and will be happy to offer assistance.

*But, before opening a new issue*, do take a moment to search the [issues history](https://github.com/liip/LiipImagineBundle/issues?q=is%3Aopen+is%3Aissue+is%3Aclosed) to determine if someone has already encountered the same situation. Once you have determined you have come across a new situation, feel free to open a [new issue](https://github.com/liip/LiipImagineBundle/issues/new). One of the many active project contributors will attempt to aid in a resolution in a timely manner.

**Note:** *Often the first few back-and-forth messages in a newly opened issue are requests for additional information about your environment, configuration, and other details. To provide context to those responding and ultimately expedite resolution of your issue, please try to provide as much information as possible when creating a new issue. Examples of useful contextual items include: the package version used, the YML/XML configuration used, the operating system used, the web server used, the data loader and cache resolved used (if applicable), and any other information you believe may be beneficial. Doing so will aid in a speedy resolution.*

# Development

## Branches

- **[1.x](https://github.com/liip/LiipImagineBundle/tree/1.0)** (current release, *supported*)
- **[2.x](https://github.com/liip/LiipImagineBundle/tree/2.0)** (development branch, *__not__ suported*)

## Roadmap

Information pertaining to the **2.x** roadmap will be added here shortly...
