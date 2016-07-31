> Note: This page is incomplete, and needs attention!

Each status consists of the following:

- `name` - string: Internal name used by Grid to identify the status
- `description` - string: User-friendly name displayed in Grid's menus
- `priority` - number: Priority level of the status, from 0 (lowest) to 99 (highest)
- `color` - table: Color values (`r`ed, `g`reen, `b`lue, and optionally `a`lpha) for the status
- `text` - string: What to show for the status on text-type indicators
- `value` - number, optional: Used as the current value for statusbar indicators
- `maxValue` - number, optional: Used to set the maximum value of a statusbar indicators
- `texture` - string, optional: Path to an image texture for the status