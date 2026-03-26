# Heroku buildpack for curl-impersonate

A [Heroku buildpack](https://devcenter.heroku.com/articles/buildpacks) that installs [curl-impersonate](https://github.com/lexiforest/curl-impersonate) — a modified curl binary that performs TLS handshakes identical to Chrome, bypassing bot detection systems (PerimeterX, Cloudflare) that fingerprint TLS/JA3 signatures.

Used by [scraper_kit_ruby](https://github.com/dataPlor/scraper_kit_ruby)'s `CurlEmulator` with `impersonate: true`.

## Usage

Add the buildpack to your Heroku app (before the Ruby buildpack):

```bash
heroku buildpacks:add https://github.com/dataPlor/heroku-buildpack-curl-impersonate.git
```

The binary is installed to `/app/vendor/curl-impersonate/` and the `CURL_IMPERSONATE_BIN` environment variable is set automatically at runtime.

## Configuration

Set the version via Heroku config var (defaults to `v1.5.1`):

```bash
heroku config:set CURL_IMPERSONATE_VERSION=v1.5.1
```

Available versions: https://github.com/lexiforest/curl-impersonate/releases
