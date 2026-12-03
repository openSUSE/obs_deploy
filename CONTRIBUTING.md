# Contributing to OBS Deploy

Thanks for your interest in contributing! Bug reports and pull requests are welcome on GitHub at https://github.com/openSUSE/obs_deploy.

## Development setup

After checking out the repo, run `bin/setup` to install dependencies. Then run `bin/console` for an interactive prompt that allows you to experiment with the code.

To install this gem onto your local machine, run `bundle exec rake install`.

## Run tests

```
bundle exec rake spec
```

Tests use [RSpec](https://rspec.info/) and live in `spec/`. The suite runs in a few seconds.

HTTP requests are stubbed with [WebMock](https://github.com/bblimke/webmock); network access is disabled in the test suite. Use `stub_request` to stub HTTP calls in new tests.

Fixtures live in `spec/fixtures/`. To regenerate a fixture: `curl -si $URL > spec/fixtures/$FILE`.

## Lint and format

```
bundle exec rubocop
```

The project uses [RuboCop](https://rubocop.org/) with configuration in `.rubocop.yml`.

## Development environment

To run `obs_deploy` from the source tree:

```
ruby -Ilib bin/obs_deploy -v
```

To run against an OBS appliance in VirtualBox using Docker:

```
make docker-dev
```

This builds the Docker image from `Dockerfile.dev` and drops you into a container with your SSH keys mounted read-only. See the README for details on bridged networking setup.

## Write tests

- Test files go in `spec/` and follow the `_spec.rb` naming convention.
- Unit tests for a class live next to the source file name, e.g. `lib/obs_deploy/zypper.rb` → `spec/zypper_spec.rb`.
- CLI command tests live in `spec/cli/commands/`.
- Stub external HTTP with WebMock; do not make real network calls in tests.

## Pull request process

1. Open a pull request against the `master` branch.
2. CI (CircleCI) must pass — it runs RuboCop and the RSpec suite.
3. Include tests for any new functionality or bug fix.
4. Reference any issue your PR fixes using `fixes #<issue-number>` in the PR description.
