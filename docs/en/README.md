<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# json

**Parse, inspect and write JSON**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Reads JSON text into a document whose values can be examined one by one, and writes documents back as text. Errors say what is wrong and where, in Arabic or English.

## Features

- Strict parsing, with the kind and position of each error
- Numbers keep their original text, so no digits are lost
- Nesting is limited to 512 levels, so hostile input cannot exhaust the stack
- Text escaping that can also be used on its own
- Encoding, decoding and a schema derived from the declaration of a struct or an enum

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add json
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `json.parse` | `جسون.تحليل` | Parsing |
| `json.value` | `جسون.قيمة` | Documents and values |
| `json.stringify` | `جسون.إلى_نص` | Writing |
| `json.escape` | `جسون.هروب` | Escaping text |
| `json.derive` | `جسون.اشتقاق` | The `Json` derive, and what the code it writes calls |
| `json.failure` | `جسون.فشل` | Conversion to the standard error type |

## Notes

- When a key is repeated in an object, the last value is kept.
- A field type the `Json` derive cannot encode is a compile-time error at the field.
- Decoding reports the path of the field that is missing, has another type, or holds a number out of its range.

## Dependencies

Installed automatically: [fnv](https://github.com/supax0/fnv)

## License

[MIT](../../LICENSE)
