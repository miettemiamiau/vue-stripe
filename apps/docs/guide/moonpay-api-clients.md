---
description: "Generate a type-safe client for the MoonPay Developer Platform API from its OpenAPI 3.1 specification."
---

# Generate API clients for MoonPay

The MoonPay Developer Platform API publishes an OpenAPI 3.1 specification at
[`https://api.moonpay.com/platform/openapi.json`](https://api.moonpay.com/platform/openapi.json).
Use it to generate a client in your preferred language. Generating a client does
not require MoonPay API credentials.

## TypeScript and JavaScript

Install the TypeScript generator as a development dependency:

```sh
npm install -D @hey-api/openapi-ts
```

Create `openapi-ts.config.ts` in your project:

```ts
import { defineConfig } from '@hey-api/openapi-ts'

export default defineConfig({
  input: 'https://api.moonpay.com/platform/openapi.json',
  output: {
    path: './src/gen'
  },
  plugins: [
    {
      name: '@hey-api/typescript',
      enums: false
    }
  ]
})
```

Generate the client with:

```sh
npx openapi-ts
```

The generated types and operations are written to `src/gen`. Review the
generated output and configure authentication in your application according to
the API operation you call. Never include a MoonPay secret API key in
browser-side code.

## Dart and Flutter

The OpenAPI Generator CLI can generate a Dart client. Install the CLI and
generate a package in your app:

```sh
npm install --global @openapitools/openapi-generator-cli

openapi-generator-cli generate \
  -i https://api.moonpay.com/platform/openapi.json \
  -g dart \
  -o ./generated/moonpay_api \
  --additional-properties=pubName=moonpay_api
```

Add the generated package as a path dependency in `pubspec.yaml`:

```yaml
dependencies:
  moonpay_api:
    path: generated/moonpay_api
```

Then run `flutter pub get` (or `dart pub get` for a Dart-only application).
The generated package README describes its client methods and authentication
configuration.

## Other languages

OpenAPI Generator supports many languages. For example, generate Kotlin,
Swift, Python, or Go clients by changing the generator name:

```sh
openapi-generator-cli generate \
  -i https://api.moonpay.com/platform/openapi.json \
  -g python \
  -o ./generated/moonpay_api
```

See the [OpenAPI Generator language list](https://openapi-generator.tech/docs/generators/)
for supported targets and their options.
