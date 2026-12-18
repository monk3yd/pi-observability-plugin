# Changelog

All notable changes to this fork will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- **Handle `before_agent_start` without `event.prompt`**: custom-message runs (`pi.sendMessage` with `triggerTurn`) start an agent run without a string `event.prompt`. Resolve the traced prompt through a pure helper that uses `event.prompt` when it is a string and falls back to rendering the event's message content (including image markers), preventing `undefined` from reaching turn-number lookup or traced user text.

## [0.1.2]

Upstream baseline (`langfuse/pi-observability-plugin` `v0.1.2`).
