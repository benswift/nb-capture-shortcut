# nb-capture-shortcut

An iOS Shortcut for quick voice note capture, synced to an
[nb](https://xwmx.github.io/nb/) notebook via
[Working Copy](https://workingcopy.app/).

Written in [Cherri](https://cherrilang.org/).

## How it works

1. Pull the nb repo via Working Copy
2. Dictate your note (stops on pause)
3. Append to daily file (`YYYYMMDD.md`) matching nb's daily plugin format
4. Commit and push via Working Copy

### Entry points

- **Action button** --- dictate a note
- **Safari share sheet** --- dictate a note with the current URL attached

### Note format

Action button:

```
- 14:30: Your dictated note here
```

Share sheet:

```
- 14:30: Your dictated note here
  https://example.com/article
```

## Requirements

- iOS with Shortcuts app
- [Working Copy](https://workingcopy.app/) with the nb repo cloned (named `nb`)
- [Cherri](https://cherrilang.org/) compiler (for building from source)

## Building

```sh
cherri nb-capture.cherri
```

This produces `NB Capture.shortcut` which can be imported into the Shortcuts
app.

## Configuration

To use a different repo name, edit the `repo` constant in `nb-capture.cherri`:

```cherri
const repo = "your-repo-name"
```

## Notes

- The shortcut uses Working Copy's x-callback-url scheme with `x-success`
  callbacks to chain operations
- If the daily file doesn't exist, Working Copy's write with `mode=append`
  creates it
- Dictation uses system defaults (language, stop trigger)
