We've [prepended `grunt`](testem.json) to these tests so that they will always be running against a backwards compatible JavaScript (ES5) version and we don't have to manually worry about running `grunt` each time.

## Run tests

Install NPM dependencies:
```
npm install
```
Run in CI mode (default):
```
npm test
```
Run in interactive CLI mode, which outputs URL to run in browser:
```
npm run testem
```
Run in Dev mode:
```
npm run testem-dev
```
See which launchers are available:
```
npm run testem-launchers
```

## Writings tests

For a new file, e.g. `example.js`, create a spec file in `spec/js/src/` directory, e.g. `example_spec.js`. To run these tests, you must include the automatically compiled spec file (found in `spec/js/dist`) in the desired fixture in `spec/js/fixtures`, e.g.:

```
<script src="spec/js/dist/example_spec.js"></script>
```

### Creating test pages

_[Put info here about how to create a custom .mustache fixtures for testing against]_
