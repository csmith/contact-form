# Changelog

## 2.3.1 - 2026-12-11

- Fix submissions hanging forever when the SMTP server stops responding
- Update to Go 1.27.5 (GO-2026-7051, CVE-2026-97044)
- Dependency updates

## 2.3.0 - 2026-11-12

- Update to Go 1.27.4
- Correct some example documentation, remove unused fields from templates
- Form submissions are now limited to 64KiB
- Fix potential panic when an unparseable form is submitted

## 2.2.2 - 2026-10-31

- Fixed messages allowed by the OOPSpam `allow` policy being sent with the
  message body in the `Reply-to` header and the reply-to address as the body.

## 2.2.1 - 2026-10-20

### Bug fixes

- Updated to Go 1.27.3 and a new container base image, which no longer trust
  the compromised eMudhra intermediate CA

### Other changes

- The container image now uses `ghcr.io/greboid/dockerbase/nonroot` instead of
  `gcr.io/distroless/base:nonroot`

## 2.2.0 - 2025-09-11

- Added support for spam checking via OOPSpam

## 2.1.1 - 2025-08-13

### Bug fixes

- Fixed errors when attempting to solve captchas. This was a result of switching
  the CSRF implementation in v2.1.0; the old implementation implicitly parsed
  forms, the new one didn't, and the captcha behaviour relied on this.

### Other changes

- Dependency updates
- Improved a couple of log lines

## 2.1.0 - 2025-05-18

### Major changes

- CSRF protection now relies on the `Sec-Fetch-Site` header sent by all modern
  browsers.
  - CSRF cookies are no longer used
  - `{{.csrfField}}` is no longer required in templates
    - it will evaluate to an empty string for compatibility with existing templates
  - Connecting to a development version on `localhost` now works without code modifications
  - Removes dependency on gorilla/csrf

### Other changes

- Added more extensive logging. This can be customised using the `log.level` and
  `log.format` flags (or equivalent env vars)
  - At `DEBUG` level (disabled by default), e-mail addresses will appear in logs
- The HTTP server is now shutdown correctly, allowing clients to finish requests
  that are in-flight
- Minor dependency updates

## 2.0.0 - 2024-07-16

### Breaking changes

- Templates are now stored and read from a `templates` subdirectory
- Static files in the `static` subdirectory are now served at `/static/`
- The default CSS used in the templates is no longer inlined and duplicated and
  is now in `static/style.css` (this makes it much easier to override just the
  page style if you want to customise it!)

### Other changes

- Minor dependency version updates
- Replaced gorilla/mux with Go's built in http.ServeMux

## 1.0.1 - 2023-02-13

- Minor dependency updates

## 1.0.0 - 2021-09-01

_Initial release._