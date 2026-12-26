# JSON Formatter and Validator

Validate JSON syntax, indent nested objects or minify a document without rewriting large integer tokens.

**[Try the live online demo](https://xnian.app/text/json-formatter/?utm_source=github&utm_medium=referral&utm_campaign=json_formatter)**

## Run locally

Requires Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open http://localhost:4321/. Use `npm run build` to generate a static site in `dist/`.

## How to use the JSON Formatter and Validator

1. **Try it.** Replace the sample with your text. Check the result before copying or downloading it.

## Frequently asked questions

### What should I check when using JSON Formatter and Validator?

Keys must use double quotes. Comments and trailing commas fail validation. Formatting keeps number tokens and key order intact. Example — [1, 2, 3] → [1,2,3]

## License

[MIT](LICENSE). Third-party npm packages retain their own licenses.
