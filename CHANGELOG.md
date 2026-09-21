# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Constructor dependency injection for Guzzle HTTP client (`?Client $httpClient = null`)
- Validation for `$days` parameter in `getStats()` (must be >= 1)
- Single-pass TIR/TBR/TAR calculation in `calculateStatistics()`
- PHPDoc documentation for all public methods
- Status code check before reading response body in `fetchData()`
- `DateTimeImmutable` usage for date parsing in `extractGlucoseData()` and `extractTreatmentsData()`

### Changed
- Removed redundant `getDateRange()` calls — now computed once in `getStats()` and passed to fetch methods
- Simplified test suite by removing `ReflectionClass` abuse for dependency injection
- Added edge case tests for invalid `$days` values, empty data, and HTTP error handling

## [0.1.0] - Initial

### Added
- Initial release of Nightstats library
- Glucose data fetching from Nightscout API
- Statistics calculation (mean, SD, CV, TIR, TBR, TAR)
- Ambulatory Glucose Profile (AGP) by hour
- Insulin/treatment data extraction and grouping
