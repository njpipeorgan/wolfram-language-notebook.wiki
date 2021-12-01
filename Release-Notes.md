## 0.0.4
- Fix an issue that prevents computation kernel from launching when the path to `wolframscript` contains spaces.
- `command` field in kernel configurations is now viewed as a whole command, instead of a command with arguments.

## 0.0.3
- Local kernels now use "ports" configuration correctly
- The outputs during kernel connection are shown in "Output" panel, which is made visible on connection failure.

## 0.0.2

- Fix an issue that prevents rendering in `GridBox`
- `GridBox` supports `SpanFromAbove`, `SpanFromLeft`, and `Frame->All/True`
- Fix incorrect matching of double brackets

## 0.0.1

The initial release.