# Validation

A **Zod-inspired schema validation library** written in [Salam](https://salamlang.ir), with an interactive signup-form playground built on Salam's Layout DSL and the `shadcn` design system.

Schemas are built with immutable, chainable builders. Validation returns structured results with bilingual (English / Persian) error messages. The library handles Persian and Arabic digits and Iranian formats such as mobile numbers and national codes.

## Highlights

- **Immutable fluent builders:** Every chained call returns a new schema, so a base schema can be safely reused and extended.
- **Bilingual errors (`en` / `fa`):** Every rule has built-in English and Persian messages, and `.Msg(en, fa)` overrides them.
- **Persian and Arabic digit support:** `۰-۹` and `٠-٩` are converted to ASCII digits before numeric, mobile and national-code checks.
- **Iranian national code:** Checks length, rejects repeated-digit codes (such as `1111111111`) and verifies the official mod-11 check digit.
- **Iranian mobile numbers:** `IranMobile()` validates the `09xxxxxxxxx` format.
- **Structured error reports:** Each issue carries a field `path`, a machine-readable `code` and a localized `message`.
- **Interactive playground:** Edit a signup form, validate it live, switch language and load presets.
- **API docs page (`/docs`):** A short reference inside the app.

## Quick example

```salam
// Schemas are immutable: `base` is unchanged by the chain below
base         := z.String().Required()
email_schema := base.Trim().Email()

res := email_schema.SafeParse("  ali@salam.ir  ", "email", "en")
// res.ok    == true
// res.value == "ali@salam.ir"

// Persian digits work out of the box
mobile := z.String().Required().IranMobile()
mobile.SafeParse("۰۹۱۲۳۴۵۶۷۸۹", "mobile", "fa").ok   // true

// Custom bilingual message
bio := z.String().Min(4).Msg("Too short!", "خیلی کوتاه است!")
bio.SafeParse("hi", "bio", "fa").issues[0].message    // "خیلی کوتاه است!"
```

`SafeParse(value, path, locale)` takes the raw input, the field name used in error paths, and the locale (`"en"` or `"fa"`). It returns a `ParseResult` with `ok`, `value` and `issues`.

## API

### `String()`

| Method | Description |
|--------|-------------|
| `.Trim()` | Trim whitespace before validating |
| `.Required()` | Must not be empty |
| `.Min(n)` / `.Max(n)` | Length bounds |
| `.Email()` | Valid email address |
| `.Url()` | Valid `http` / `https` URL |
| `.IranMobile()` | Iranian mobile number (`09xxxxxxxxx`), accepts Persian digits |
| `.NationalCode()` | Iranian national code with checksum, accepts Persian digits |
| `.HasUpper()` | At least one uppercase letter |
| `.HasDigit()` | At least one digit |
| `.Equals(target)` | Must equal another value, for example password confirmation |
| `.Msg(en, fa)` | Custom error message for the rule just added |

### `Number()`

| Method | Description |
|--------|-------------|
| `.Required()` | Must not be empty |
| `.Positive()` | Must be greater than zero |
| `.Min(n)` / `.Max(n)` | Value bounds |
| `.Msg(en, fa)` | Custom error message |

Numeric input is parsed from a string and accepts Persian and Arabic digits.

### Result types

```
ValidationIssue { path, code, message }
ParseResult     { ok, value, issues }
FormReport      { ok, issues }          // multi-field results
```

`ValidateSignupPayload(...)` validates a whole form (name, email, mobile, national code, age, password, confirmation) in one call and collects every failing field, not just the first.

## Project structure

```
main.salam                  App shell: header + router outlet
salam.toml                  Package config (SPA, history router, shadcn design)
stores/
  z.salam                   The library: schemas, helpers, signup validation, demo state
components/
  app_header.salam          Title, navigation, EN/FA switch, theme toggle
  signup_form.salam         The playground form
  validated_input.salam     Input with inline field error
  validation_output.salam   Live report of issues
pages/
  index.salam               Interactive playground (route: /)
  docs.salam                API reference (route: /docs)
  _404.salam                Not-found page
tests/
  zod_test.salam            Unit tests for the library
```

## Getting started

You need the [Salam](https://salamlang.ir) toolchain (`>= 0.7.6`).

```bash
# Run the unit tests
salam test

# Start the playground locally
salam serve

# Build the static web bundle (index.html / index.css / index.js)
salam build --platform=web
```

## Testing

`tests/zod_test.salam` has 7 tests covering:

1. Schema immutability and trimming
2. String `Min` / `Max` and `Url`
3. Iranian mobile numbers, including Persian digits
4. National code checksum, repeated digits and wrong length
5. Number bounds, Persian digits and invalid input
6. Custom bilingual messages
7. Full signup payload validation, both a valid payload and one that collects multiple errors

## Deployment

`salam build --platform=web` produces a static bundle. Because the router uses history mode, the server must send every unknown path to `index.html`. The build writes an Apache `.htaccess` that does this. For other servers (nginx, Netlify, Vercel and so on), add the equivalent SPA fallback rule.

The generated `index.html`, `index.css`, `index.js` and `.htaccess` are build outputs and are git-ignored. Run the build to regenerate them.

## Tech

- **Language:** Salam
- **UI:** Salam Layout DSL, `shadcn` design system
- **Target:** Web (static SPA)
