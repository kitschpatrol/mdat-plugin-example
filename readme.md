<!-- title -->

# mdat-plugin-example

<!-- /title -->

<!-- badges -->

[![NPM Package mdat-plugin-example](https://img.shields.io/npm/v/mdat-plugin-example.svg)](https://www.npmjs.com/package/mdat-plugin-example)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/mit)
[![CI](https://github.com/kitschpatrol/mdat-plugin-example/actions/workflows/ci.yml/badge.svg)](https://github.com/kitschpatrol/mdat-plugin-example/actions/workflows/ci.yml)

<!-- /badges -->

<!-- short-description -->

**Mdat rule plugin example template.**

<!-- /short-description -->

## Overview

_**This is an example plugin for the [mdat CLI tool](https://github.com/kitschpatrol/mdat), which is a simple Markdown templating system optimized for embedding dynamic content in repository readmes and the like.**_

Rule plugins are packages that export one or more mdat expansion rules.

This repository just provides a minimal example / project template for creating your own mdat plugins. See [mdat-plugin-tldraw](https://github.com/kitschpatrol/mdat-plugin-tldraw) and [mdat-plugin-cli-help](https://github.com/kitschpatrol/mdat-plugin-cli-help) for real-world examples.

If you just need a quick one-off rule specific to your project, you can define it directly in your `mdat.config.ts` file. A plugin repository is only necessary if you want to share the rule or use it across multiple projects.

_A high-level description of the plugin's functionality goes here._

## Getting started

<!-- dependencies -->

### Dependencies

- [Node.js](https://nodejs.org/) 24.16.0 or newer (specifically `^24.16.0 || >=26.3.0`)
- [mdat](https://www.npmjs.com/package/mdat) `^3.0.0` _(peer dependency)_

<!-- /dependencies -->

<!-- install({ dev: true }) -->

### Installation

Add it to your project as a development dependency:

```sh
npm install --save-dev mdat-plugin-example
```

<!-- /install -->

Register the plugin in your mdat config file, e.g. `mdat.config.ts`:

```ts
import { defineConfig } from 'mdat'
import examplePlugin from 'mdat-plugin-example'

export default defineConfig({
  ...examplePlugin,
})
```

## Usage

_A basic demonstration of the plugin's functionality goes here._

Add the comment keyword to your Markdown file:

```markdown
<!-- example -->
```

Then run the `mdat` CLI command on your Markdown file to expand the rule:

```markdown
<!-- example -->

Hello from the [mdat](https://github.com/kitschpatrol/mdat) example plugin!

<!-- /example -->
```

## Compatibility

This plugin is compatible with versions of `mdat` matching the semver range defined in `peerDependencies`.

## Maintainers

[kitschpatrol](https://github.com/kitschpatrol)

<!-- contributing -->

## Contributing

[Issues](https://github.com/kitschpatrol/mdat-plugin-example/issues) are welcome and appreciated.

Please open an issue to discuss changes before submitting a pull request. Unsolicited PRs are unlikely to be merged.

This repository uses [ksc](https://github.com/kitschpatrol/shared-config) to handle linting and formatting with the usual tools, plus [mdat](https://github.com/kitschpatrol/mdat) for readme placeholder expansion, and [chagent](https://github.com/kitschpatrol/chagent) to maintain the [changelog](changelog.md).

<!-- /contributing -->

<!-- license -->

## License

[MIT](license.txt) © [Eric Mika](https://ericmika.com)

<!-- /license -->
