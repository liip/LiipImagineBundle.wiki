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

**Before immediatly opening a new issue**, please take a moment to search the [issues history](https://github.com/liip/LiipImagineBundle/issues?q=is%3Aopen+is%3Aissue+is%3Aclosed) to rule-out that your issue has already been encountered and resolved.

**After determining your issue is unique**, we welcome you to open a [new issue request](https://github.com/liip/LiipImagineBundle/issues/new). One of the many active project contributors will be happy to provide a direct answer, or work with you to debug the specific situation to help reach a resolution.

> *Note: Provide as much context as humanly possible in your initial issue description. It is often beneficial to provide your YML/XML configuration, info about your system environment, as well as other details about your setup, and doing so will ensure your issue is resolved constructively and expediently.*

# Development

## Branches

- **[1.x](https://github.com/liip/LiipImagineBundle/tree/1.0)** (current release, *supported*)
- **[2.x](https://github.com/liip/LiipImagineBundle/tree/2.0)** (development branch, *__not__ suported*)

## Roadmap

### Active Work

- [Rewrite Sprint 1](https://github.com/liip/LiipImagineBundle/projects/1)

Information pertaining about the `2.x` roadmap will be added here shortly...
