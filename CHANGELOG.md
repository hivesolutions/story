# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Python release candidate removed from the continuous integration pipeline
* Latest version of the checkout action in the CI workflows
* Python 3.13, 3.14 and 3.15 in the continuous integration pipeline
* Releases built on Python 3.15
* Titles in the steps of the CI workflows
* Line endings of the files normalized to LF

### Fixed

*

## [0.1.2] - 2026-01-08

### Added

* Add AGENTS.md with comprehensive development guidelines and release procedures
* Add CLAUDE.md for Claude Code AI agent integration
* Add CHANGELOG.md for tracking project changes

### Changed

* Update deploy workflow to use Python 3.12 instead of Python 2.7
* Add pytest support in deploy workflow for modern Python testing
* Update package name from `story_python` to `story-python` in setup.py
* Add setuptools upgrade step in deploy workflow
