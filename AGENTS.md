# AGENTS.md

## Setup
- `bundle install` — install dependencies

## Test & lint
- `bundle exec rake spec` — run the RSpec test suite (~5s)
- `bundle exec rubocop` — lint
- Run the battery after dependency changes

## Conventions
- Tests use WebMock; network access is disabled in the test suite (`WebMock.disable_net_connect!`). Stub HTTP requests with `stub_request` instead of hitting real endpoints.
- Fixtures live in `spec/fixtures/`; regenerate with `curl -si $URL > spec/fixtures/$FILE`.
- CLI commands use `dry-cli` (see `lib/obs_deploy/cli/commands/`).
- SSH commands are sent via `cheetah` (see `lib/obs_deploy/ssh.rb`, `SSH#run`).
- Ruby 3.1+ (see `.rubocop.yml` `TargetRubyVersion`).
