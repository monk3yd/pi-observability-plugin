# Changelog

All notable changes to this fork will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- **Handle `before_agent_start` without `event.prompt` (fixes subagent / custom-message turns)**: when an extension wakes the agent with a custom message via `pi.sendMessage(..., { triggerTurn: true })` (such as async subagent completion delivering results back to the parent session), Pi fires `before_agent_start` with `messageType: "custom"` and `event.prompt === undefined`. In `v0.1.2` this threw a `TypeError` on `undefined.length`, and on upstream `main` (`237e61c3`, after `#32` removed `truncateText`) it still passed `undefined` into `resolveTurnNumber` and the traced `userText`. Prompt resolution now goes through a pure helper that uses `event.prompt` when it is a string, falls back to rendering `event.message?.content` (preserving image markers), and defaults safely to `""` when neither is present.

## [0.1.2]

Upstream baseline (`langfuse/pi-observability-plugin` `v0.1.2`).
