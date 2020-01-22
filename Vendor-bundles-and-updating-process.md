# Vendor bundles and updating process

Vendor bundles are a collection of system presets in a single file, optionally with inheritance.

### Header fields
This is an example header section:

```
[vendor]
name = Prusa Research      # Name for GUI display purposes
config_version = 0.1.1     # This bundle version, used for updating
config_update_url = https://example.com/location/      # Location of updates (optional), see below ...
 
# Section for each model starts with `printer_model:` followed by the printer model ID
[printer_model:MK3]
name = Original Prusa i3 MK3   # Name for GUI display purposes
variants = 0.4; 0.25; 0.6      # Variant names separated by `;`
```

The versioning system used by PrusaSlicer is based on Semantic Versioning, the config_version field expects a version string formated as Major.minor.patch, optionally there may also be a pre-release string (such as "-alpha") appended.

After the header section individual preset sections follow. Each preset section's name starts with either:

printer: for printer profiles
filament: for filament profiles, or
print: for print profiles.

The colon is followed by the preset name.

If the name is enclosed with asterisks (eg. `[filament:*PLA*]`) then the preset is marked internal and is not available in the Slic3r. This is used for inheritance where common parent profiles of various end-usage profiles are hidden.

Inheritance is achieved with the `inherits` field, for example:

`inherits = *PLA*`
Additionaly, presets may be associated with a specific printer model or variant with the printer_model and printer_variant fields.

Online updating
FIXME: constraint comparison operator

Note: The updating process is entirely optional.

A bundle that is to be updated automatically by PrusaSlicerfrom the network needs a config_update_url in its [vendor] section at the top of the file.

The config_update_url URL is used as a base for constructing URLs to get a bundle index and specific bundle versions.

The index is a simple text file listing the bundle versions and specifying Slic3r compatibility constraints. Version strings are in the same Semver format as described above.

Example index file:

```
1.4
1.3 Updated print temperature
1.2 Added a newfilament profile
max_slic3r_version=1.40.0      # This is a Slic3r version constraint
1.1
1.0.2
1.0.1
1.0
0.9-alpha
```

Each line is either a bundle version number, optionally followed by a string explanation of the changes, or a Slic3r version constraint. The constraint may be either

max_slic3r_version=...  , or
min_slic3r_version=...
The constraints are inclusive, ie. max_slic3r_version=1.40.0 means PrusaSlicer version 1.40.0 or lower.  FIXME

The constraint applies to all versions below that line. This means that in the example above, PrusaSlicer version up to 1.40.0 will only update this bundle up to vesion 1.1 and then it will stick with this version. On the other hand, PrusaSlicer version 1.41.0, for example, will update to 1.4.

PrusaSlicer always downloads the index first and then decides whether to download a new bundle based on the index. It will not do anything if the index cannot be obtained or is invalid.

The index URL is constructed by appending "index.idx" to the config_update_url. In the above example, this would be "https://example.com/location/index.idx"

Slic3r consults the index file and if it determines that an update is available, it will download a new bundle from an URL constructed by appending the version string and an ".ini" extension to the config_update_url.

For example: "https://example.com/location/1.4.ini"    FIXME

Bundle indicies (as well as updated bundles) are stored in the cache subdirectory of the user data directory. Slic3r downloads indicies and update bundles (if any) into the cache in the background. On the next application startup it consults the cache and if updated bundles were previously downloaded, it offers to apply them.

For the initial bootstrapping, PrusaSlicer uses indicies and bundles that come along with its installation.