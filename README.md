# slugify-sdk

Turns text into a URL-safe slug. Zero dependencies, written in TypeScript.

## Install

```bash
npm install slugify-sdk
```

## Usage

```ts
import { slugify } from "slugify-sdk";

slugify("Héllo, World!"); // "hello-world"
```

CommonJS:

```js
const { slugify } = require("slugify-sdk");
```

## API

### `slugify(input: string): string`

- Removes accents and diacritics
- Lowercases the text
- Replaces runs of non-alphanumeric characters with a single `-`
- Trims leading and trailing dashes

## Development

```bash
npm install
npm run build
```

## License

MIT
