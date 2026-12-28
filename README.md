<h1 align="center">
  <img src=".github/atelier-barcode.svg" alt="Atelier Barcode">
</h1>

<p align="center">Generate SVG barcodes and QR codes in pure PHP.</p>

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3%2B-5a8dee?labelColor=14141c">
  <img alt="Version" src="https://img.shields.io/packagist/v/atelier/barcode?label=Version&labelColor=14141c&color=5a8dee">
  <img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/ateliersvg/barcode/CI.yml?branch=main&label=Tests&labelColor=14141c&color=5a8dee">
  <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-12%20%7C%2013-5a8dee?labelColor=14141c">
  <img alt="PHPStan" src="https://img.shields.io/badge/PHPStan-max-5a8dee?labelColor=14141c">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-5a8dee?labelColor=14141c">
</p>

```php
use Atelier\Barcode\QrCode;

echo QrCode::create('https://ateliersvg.com')
    ->size(240)
    ->render();
```

<p align="center">
  <img src="docs/images/qr-code.svg" width="120" alt="A QR code">
  &nbsp;&nbsp;
  <img src="docs/images/ean-13.svg" width="150" alt="An EAN-13 barcode">
  &nbsp;&nbsp;
  <img src="docs/images/data-matrix.svg" width="100" alt="A Data Matrix symbol">
</p>

**[Barcode types](#barcode-types) · [Styling](#styling) · [PNG and GIF](#png-and-gif) ·
[Modules](#modules) · [Documentation](#documentation)**

## Installation

```bash
composer require atelier/barcode
```

Requires PHP 8.3 or later.

For **PNG** output, install `ext-gd`.

## Barcode types

Use QR Code for URLs, EAN-13 for retail products and Code 128 for inventory labels.

| Type | Preview | Format | Input |
|-----------|:-------:|------|-------|
| [QR Code](docs/codes/qr-code.md) | <img src="docs/images/qr-code.svg" width="70" alt="QR Code example"> | 2D matrix | numeric, alphanumeric, or byte data |
| [Data Matrix](docs/codes/data-matrix.md) | <img src="docs/images/data-matrix.svg" width="70" alt="Data Matrix example"> | 2D matrix | extended ASCII, up to 44 chars |
| [GS1 DataMatrix](docs/codes/gs1-datamatrix.md) | <img src="docs/images/gs1-datamatrix.svg" width="70" alt="GS1 DataMatrix example"> | 2D matrix | GS1 AI pairs, single-region |
| [EAN-13](docs/codes/ean-13.md) | <img src="docs/images/ean-13.svg" width="100" alt="EAN-13 example"> | 1D linear | 12-13 digits |
| [EAN-8](docs/codes/ean-8.md) | <img src="docs/images/ean-8.svg" width="100" alt="EAN-8 example"> | 1D linear | 7-8 digits |
| [UPC-A](docs/codes/upc-a.md) | <img src="docs/images/upc-a.svg" width="100" alt="UPC-A example"> | 1D linear | 11-12 digits |
| [UPC-E](docs/codes/upc-e.md) | <img src="docs/images/upc-e.svg" width="100" alt="UPC-E example"> | 1D linear | 6-8 digits, number system 0 or 1 |
| [ISBN](docs/codes/isbn.md) | <img src="docs/images/isbn.svg" width="100" alt="ISBN example"> | 1D linear | ISBN-10 or ISBN-13 |
| [Code 128](docs/codes/code-128.md) | <img src="docs/images/code-128.svg" width="100" alt="Code 128 example"> | 1D linear | 7-bit ASCII |
| [Code 39](docs/codes/code-39.md) | <img src="docs/images/code-39.svg" width="100" alt="Code 39 example"> | 1D linear | `A-Z 0-9 space - . $ / + %` |
| [Code 93](docs/codes/code-93.md) | <img src="docs/images/code-93.svg" width="100" alt="Code 93 example"> | 1D linear | `A-Z 0-9 space - . $ / + %` |
| [GS1-128](docs/codes/gs1-128.md) | <img src="docs/images/gs1-128.svg" width="100" alt="GS1-128 example"> | 1D linear | GS1 AI pairs |
| [ITF-14](docs/codes/itf-14.md) | <img src="docs/images/itf-14.svg" width="100" alt="ITF-14 example"> | 1D linear | 13-14 digits |
| [Interleaved 2 of 5](docs/codes/interleaved-2-of-5.md) | <img src="docs/images/interleaved-2-of-5.svg" width="100" alt="Interleaved 2 of 5 example"> | 1D linear | even-length digits |
| [Codabar](docs/codes/codabar.md) | <img src="docs/images/codabar.svg" width="100" alt="Codabar example"> | 1D linear | digits, `- $ : / . +`, guards `A-D` |

## Rendering

### Styling

Set the colors and margin on any code. Use `size()` for matrix codes or `scale()` and `height()` for linear codes.

```php
use Atelier\Barcode\Ean13;

echo Ean13::create('4006381333931')
    ->scale(3)
    ->height(80)
    ->foreground('#14141c')
    ->background('transparent')
    ->render();
```

You can also set QR error correction, add a Mod 43 checksum to Code 39 or draw
bearer bars on ITF-14. See [Options](docs/options.md).

### PNG and GIF

Both bitmap renderers take a two-dimensional grid of booleans. Pass the result of `matrix()`
from QR Code, Data Matrix or GS1 DataMatrix. A linear code's `modules()` returns a single row,
which you would need to expand into a grid first.

```php
use Atelier\Barcode\QrCode;
use Atelier\Barcode\Renderer\GifRenderer;
use Atelier\Barcode\Renderer\PngRenderer;

$matrix = QrCode::create('https://ateliersvg.com')
    ->matrix();
$gif = GifRenderer::render($matrix, moduleSize: 6, margin: 4);
$png = PngRenderer::render($matrix, moduleSize: 6, margin: 4); // requires ext-gd
```

The GIF encoder runs entirely in PHP. Both renderers limit output to 40 million pixels, including margins.
Each side can measure up to 20,000 pixels for PNG or 65,535 for GIF.
See [Renderers](docs/renderers.md).

## Modules

For custom drawing, read one boolean per module. A `true` value marks a foreground square
in a matrix or a foreground strip in a linear code.

```php
use Atelier\Barcode\Code128;
use Atelier\Barcode\QrCode;

$grid = QrCode::create('hello')
    ->matrix();  // list<list<bool>>, indexed by row then column
$bars = Code128::create('hello')
    ->modules(); // list<bool>, from left to right
```

## Documentation

- [Generate your first code](docs/getting-started.md)
- [Compare barcode types](docs/codes/overview.md)
- [Configure sizes, margins and colors](docs/options.md)
- [Export SVG, PNG or GIF](docs/renderers.md)

[Full documentation](https://ateliersvg.com/barcode/)

## Contributing

[Report a bug or suggest a feature](https://github.com/ateliersvg/barcode/issues/new)
or [open a pull request](https://github.com/ateliersvg/barcode/pulls).

Run the checks before submitting a change.

```bash
composer qa
```

Please add tests for your changes and update the documentation where needed.

## License

Atelier Barcode is released under the [MIT License](LICENSE).
