# uiw icons for PHP

The [uiw icons](https://icon-sets.iconify.design/uiw/) icon set from [Iconify](https://iconify.design), as a PHP enum with every icon name, plus the set's Iconify JSON data.

> [!IMPORTANT]
> This package is generated automatically by [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets) from the [`iconify/json`](https://github.com/iconify/icon-sets) package. Do not edit it by hand. Open issues and pull requests in [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets).

Browse the icons at [icon-sets.iconify.design/uiw](https://icon-sets.iconify.design/uiw/).

## Installation

```bash
composer require iconify-set/uiw
```

## Usage

Each icon is a case of the string-backed `IconifySet\Uiw` enum. The case value is the full Iconify icon name.

```php
use IconifySet\Uiw;

$icon = Uiw::Cut;

// 'uiw:cut', the full Iconify icon name
$icon->value;

// Uiw::Cut
Uiw::from('uiw:cut');

// null
Uiw::tryFrom('uiw:not-an-icon');
```

Case names are the icon names in StudlyCase: `account-check` becomes `AccountCheck`. A part of a name that starts with a digit gets a `_` in front, so `1-2-3` becomes `_1_2_3`. The names `class` and `namespace` also get a `_` in front: `_Class` and `_Namespace`. Icon aliases have their own cases, so the enum can have more cases than the icon count below.

Cases for icons that Iconify has hidden are marked `@deprecated`. They still render, but Iconify no longer lists them.

## Using it with Laravel Iconify API

This package works on its own. The enum and the JSON data need no other package.

To render these icons in a Laravel app, install it alongside [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api). That package serves Iconify icons from your Laravel app to Iconify's on-demand icon components, and renders icons inline as SVG in Blade views and PHP. It reads the icon data from this package, so your app does not need Iconify's npm icon sets. See its README for setup.

## Icon set details

| | |
|---|---|
| Iconify prefix | `uiw` |
| Icons | 214 |
| Deprecated icons | 0 (hidden by Iconify, still rendered) |
| Author | [liwen0526](https://github.com/uiwjs/icons) |
| License | [MIT](https://github.com/uiwjs/icons/blob/master/LICENSE) (`MIT`) |
| Category | UI Other / Mixed Grid |
| Upstream version | 2.6.10 |
| Grid height | 20px |
| Colors | Monotone (uses `currentColor`) |

## Included files

| Path | Contents |
|---|---|
| `src/Uiw.php` | The `IconifySet\Uiw` enum |
| `icons.json` | The full Iconify JSON for the set: icons, aliases and SVG bodies |
| `info.json` | The set's prefix and info, as in the npm package |

## License

The icons are made by [liwen0526](https://github.com/uiwjs/icons) and licensed under [MIT](https://github.com/uiwjs/icons/blob/master/LICENSE) (`MIT`). The same license applies to this package.
