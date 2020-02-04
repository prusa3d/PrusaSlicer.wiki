# Simplified documentation of the Macro Language of Slic3r PE
_**Note**: This language is only available in Slic3r PE and is **not** compatible with Slic3r conditional expressions._

_**Note 2**: This is not the official documentation of the Slic3r PE macro language. It has been derived from the source and by trial and error. It might not be accurate._

## Allowed constructs

Slic3r PE allows the following types of macro constructs in the custom GCode sections:
1. Conditional evaluation:

`{if <condition_1>}<GCode_condition_1>[{elsif <condition_2>}<GCode_condition_2>][{else}<GCode_else>]{endif}`

2. Expression evaluation:

`{<expression>}`

3. Legacy placeholder syntax:
`[variable]` or `[variable_index]`

Inside either construct, Slic3r configuration variables can be accessed by their names (e.g. `layer_z`) and elements of vector variables can be accessed by using square braces (e.g. `temperature[0]` refers to the temperature of the first extruder).

Multidimensional vectors can currently be only accessed as a simple vector variables resulting in a string value (e.g. if the `extruder_offset` placeholder holds a value of 0x0,nx0 it can only be accessed as `extruder_variable[1]` resulting in [n,0] string value -- can be posted in g-code but can not be used in arithmetic operations).

Strings are identified by double quotes `"string"` and regular expressions by slashes `/regex/`. Strings are not parsed recursively, i.e. curly and square brackets inside strings will appear in the output. This allows constructs such as `{"[text in square brackets]"}`.

## Allowed operators

The following operators are allowed:
1. Comparison (`<, >, ==, !=, <>, <=, >=`). Example: `{if layer_height == 0.2};Do something{endif}`
1. Boolean logic (`and, or, not`, or, equivalently, `&&, ||, !`). Example `{if layer_height > 0.1 and first_layer_temperature[0] > 220};Do something{endif}`
1. Arithmetics (`+, -, *, /, %`). Example: `M104 S{first_layer_temperature[0]*2/3}` (Note that first_layer_temperature is a vector)
1. Ternary operator (`<condition>? <cond_true>:<cond_false>`). This seems to need to be enclosed in parentheses to work. Example: `M104 S{(first_layer_temperature[0]>220 ? 230 : 200)}`. This expression sets the extruder temperature to either 230 or 200 depending on whether the first layer needs to be above 220°.
1. Regular expression matching (`=~ (matching), !~ (not matching)`). Regular expressions are enclosed in slashes `/`. Example: `{if printer_notes=~/.*PRINTER_VENDOR_PRUSA3D.*/};Printer is Prusa{endif}`

## Allowed functions

1. `min(a, b)`, `max(a, b)`
1. `int(a)`

## Useful variables to be used inside the custom scripts and in the output file name template

All the variables available as Slic3r placeholders can be used (see a [list of placeholders](https://github.com/prusa3d/PrusaSlicer/wiki/Slic3r-placeholders-(a-copy-of-the-mauk.cc-page)))

Also the variables are printed out on the command line (run prusa-slicer with the `--help-fff` resp. `--help-sla` for FFF resp. SLA parameters), and at the tool tips of the fields at the preset pages.

The output file name template supports the following variables:
* All the variables offered by the print / filament / SLA print / SLA material / printer profiles.
* Print statistics for the FFF technology: "print_time", "normal_print_time", "silent_print_time", "used_filament", "extruded_volume", "total_cost", "total_weight", "total_wipe_tower_cost", "total_wipe_tower_filament", and it supports the 
* Print statistics for the SLA technology: "print_time", "total_cost", "total_weight", "objects_used_material", "support_used_material".

### Scalar variables
These values are scalar and can be directly referenced.

* printer_notes (string)
* layer_z (only available in layer change GCode)
* layer_num (only available in layer change GCode)

Some variables are defined by complex formulas. For example, the `perimeter_extrusion_width` if left to zero takes the value of `extrusion_width` if non zero, otherwise a default `perimeter_extrusion_width` is calculated for the current `layer_height`. These substitutions are only done for the new syntax expressions (enclosed in curly braces `{}`), while the expressions written using the old placeholder syntax (enclosed in square braces `[]`) are interpreted verbatim.

### Vector (array variables)
These variables are arrays and need to be accessed.

* temperature
* first_layer_temperature
* bed_temperature (note that this is a vector, even though only one value makes sense: bed_temperature[0])
* first_layer_bed_temperature (same as above!)

### Multidimensional vector
These variables can only be accessed as simple vectors and can not be used in arithmetic expressions.

* extruder_offset
* bed_shape

## Examples

### Continuous decrease of nozzle temperature

One may use the "Before layer change" custom G-code to slowly decrease hot end temperatures. First, one may use the if/elsif/else expression:
```
{if layer_z < 10}M104 S265
{elsif layer_z <17}M104 S260
{elsif layer_z < 24}M104 S255
{elsif layer_z < 31}M104 S250
{elsif layer_z < 38}M104 S245
{elsif layer_z < 45}M104 S240
{endif}
```

The same result may be achieved by a shorter if/else/endif expression together with linear interpolation:

```M104 S{if layer_z < 10}265{elsif layer_z > 45}240{else}265+(240-265)*(layer_z-10.0)/(45-10){endif}```

Or one may use the ternary operator:

```M104 S{(layer_z < 10) ? 265 : (layer_z > 45) ? 240 : 265+(240-265)*(layer_z-10.0)/(45-10)}```

### Faster heat up with weak bed heaters before print

If you have a bed that takes a very long time to get up to temperature you can shave off a little bit of waiting time by using "Start G-code" to heat up the bed to the destination temperature minus 5 degrees and then starting to warm up the hot end while the bed continues to heat to the target value:

```
M190 S{first_layer_bed_temperature[0] - 5}  ; wait for bed temperature - 5
M140 S[first_layer_bed_temperature]         ; continue bed heating using legacy [<variable>] syntax
M109 S[first_layer_temperature]             ; wait for nozzle temperature
```
