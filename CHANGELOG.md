# Changelog

All notable changes to the iTerm MCP Server will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Add `escapeForAppleScript()` helper function for proper command escaping
- Escape backslashes, quotes, dollar signs, and backticks in commands

### Fixed
- Commands with special characters now execute correctly
- Prevent potential command injection issues