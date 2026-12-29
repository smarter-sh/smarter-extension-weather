# Changelog

## [0.2.3](https://github.com/smarter-sh/smarter-extension-weather/compare/v0.2.2...v0.2.3) (2026-12-29)

### Bug Fixes

* import the Extension api from its current path ([93dcd15](https://github.com/smarter-sh/smarter-extension-weather/commit/93dcd157aefe0995ca342106f318c16982535d56))

## [0.2.2](https://github.com/smarter-sh/smarter-extension-weather/compare/v0.2.1...v0.2.2) (2026-10-28)

### Performance

* cache forecasts for an hour ([08461a3](https://github.com/smarter-sh/smarter-extension-weather/commit/08461a357e2252c345652fe32d9265f45053f658))

## [0.2.1](https://github.com/smarter-sh/smarter-extension-weather/compare/v0.2.0...v0.2.1) (2026-10-16)

### Bug Fixes

* downgrade openmeteo-request version pin ([350ae08](https://github.com/smarter-sh/smarter-extension-weather/commit/350ae08439cc1c31914c5c388acd010f4fb389d1))

## [0.2.0](https://github.com/smarter-sh/smarter-extension-weather/compare/v0.1.0...v0.2.0) (2026-10-15)

### Features

* current conditions, local times and units ([51ec052](https://github.com/smarter-sh/smarter-extension-weather/commit/51ec052a5ffb8515b0ceff337d744b1ad5cd0e10))

### Bug Fixes

* force a new release ([8fccc9d](https://github.com/smarter-sh/smarter-extension-weather/commit/8fccc9dd543391096c5dc1305cc82791db9c5150))

## 0.2.0

- `get_weather` returns the current conditions, as well as the forecast.
- The forecast starts at the current hour, rather than at midnight UTC.
- Times are in the location's own timezone, which the result names.
- The result names the unit of each measurement, e.g. `km/h` or `mph`.
- No longer depends on pandas.

## 0.1.0

- The `get_weather` tool, ported from Smarter's former built-in `get_current_weather` function to
  the Smarter Extension protocol.
