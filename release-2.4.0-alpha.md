# ![PrusaSlicer](https://github.com/prusa3d/PrusaSlicer/raw/master/resources/icons/PrusaSlicer_128px.png) PrusaSlicer 2.4.0-alpha1

## Summary

This is the first alpha release of PrusaSlicer 2.4.0, introducing ..., ... new 3rd party printer profiles and many more new features, improvements and bugfixes.

To let you enjoy the alpha without worries, the alpha builds save their profiles into PrusaSlicer-alpha directory, so you may use the alpha side by side with the current release without ruining your production configuration.

Complete description of improvements and changes with respect to the current [PrusaSlicer 2.3.2 release](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.3.2) follows.

## Multi material segmentation by painting #3535

In PrusaSlicer 2.3.0 we have introduced paint-on supports and seams. Seeing the painting tools in PrusaSlicer, many customers asked for similar tools to help with multi-materal printing. Indeed, preparing models for multi-material FDM prints used to be a laborious and time consuming process. With this release of PrusaSlicer, it is no more and coloring an object for multi-material printing requires just a handful of bucket fill and brush stroke operations.

The editing tool offers the following tools:
1) Painting tool is similar to the old support or seam painting tool. 
2) Segmentation tool seed fills a region below the mouse cursor up to sharp edge, where the sharp edge threshold is adjustable at the gizmo panel.
3) Bucket fill tool to replace a patch of one color with another color.

Lze si pro levé a pravé tlačítko myši zvolit konkrétní extruder. Při vybírání extrůderů je zobrazeno jeho jméno (číslo) a barva. Defaultně se kreslí tou barvou, kterou má extruder, ale vedle comboboxu to jde změnit na libovolnou. Takhle změněná barva má trvání do zavření a do 3MF souboru se neukládají, potom jsou načteny výchozí barvy extrůderů.
Shift + Levé tlačítko myši, nezávisle na volbě extruderu nastavuje defaultní barvu.
Seed fill tam je taky změněný, teďka už nemá tak kostrbaté ovládání. Jen se vypíná/zapíná a mění úhel. Zatím je vizualizovaný fixní zelenou barvou a aplikuje se až kliknutím. Podle tlačítka myši se aplikuje barva.
mmu_segmented_region_max_width

Once the object is painted, the object surface is segmented into patches of same material and the patches are extended inwards. The regions painted at the top resp. bottom surfaces are extended by the number of "top_solid_layers" resp. "bottom_solid_layers", while the regions painted at the side walls are expanded inwards up to maximum "mmu_segmented_region_max_width".

Please note that thin features are not printable with FDM technolgy, thus for example painting a thin wall with two distinct colors will not make the thin wall printable. Such thin non-printable regions created during segmentation are thus detected and merged with the neighboring region, changing its color. PrusaSlicer will print thinner features with "detect thin walls" enabled, thus one is advised to try to enable "detect thin walls" if painting over thin features.

## FDM support improvements

FDM supports were redesigned:

1) PrusaSlicer newly offers printing bridges and 1st object layers over supports with the default layer thickness. The bridging behavior is configurable with a new "thick_bridges" boolean option. If enabled, the old Slic3r bridging strategy is applied, while if disabled, bridging is performed in a similar fashion to the other FDM slicers, leading to better bottom quality over supports. With "thick_bridges" disabled, the behavior of "bridge_flow_ratio" changes: Instead of modifying cross section of a rounded extrusion while keeping the gap between the extrusion threads constant, extrusion spacing is maintained while modifying the extrusion width and / or height to reach the prescribed extrusion ratio.

2) New "snug" shape of the support columns. By default, PrusaSlicer projects support columns into a regular grid for stability. Supports projected into a regular grid have a well defined minimum area, however they tend to leak out of regions they support along the object walls down to the print bed. We newly implement "snug" supports, which maintain the shape of the supported overhangs, thus avoiding the leaks with the trade-off of possibly lower support stability #555 #740 #902 #1346 #1993 #2708 #3083 #4783 #6240.

The support shape is configured with a new "support_material_style" config field, which accepts two values: "grid" (the old behavior) vs. "snug" (the new shape). The "snug" supports accept a new parameter "support_material_closing_radius", which controls merging close support islands and simplification of the support column shape. We borrowed a function smooth_outward() from Cura written by @BagelOrb to robustly simplify support island contours during merging of multiple support overhang islands.

3) If "support on build plate only" is enabled, the support columns are newly trimmed to not land on top of an object. However this may make the column too small to be stable #915 #1340 #3980 #4199.

4) Support enforcers newly take precedence over "supports on build plate only" and over "don't support bridges". This applies to both the enforcer and blocker modifier meshes and paint-on supports. Also the fact that the enforcers take precedence over blockers is indicated by sorting the enforcer meshes below the blocker modifiers at the side panel (the volume lower in the list always takes precedence over a volume upper in the list) #1870 #1997 #2801 #3741 #3831 #5105 #5748.

3) A new configuration value "support_material_bottom_contact_distance" has been added to complement "support_material_contact_distance". If "support_material_bottom_contact_distance", it is used to define separation gap between the object top surfaces and bottom of support towers, while "support_material_contact_distance" is used to define the gap between the support and object bottom surfaces. If "support_material_bottom_contact_distance" is left set to zero, the old "support_material_contact_distance" is used to define both distances.

4) Similarly, a new configuration value "support_material_bottom_interface_layers" has been added to complement "support_material_interface_layers". If "support_material_bottom_interface_layers", it is used to define number of dense support interface layers between the object top surfaces and bottom of support towers, while "support_material_interface_layers" is used to define number of dense support interface layers between the support and object bottom surfaces. If "support_material_bottom_interface_layers" is left set to "same as top" (value -1), the old "support_material_interface_layers" is used to define both. If "support_material_interface_layers" is set to zero, then neither top nor bottom support interface layers are being created #4288.

5) The support 1st layer density and expansion is newly configurable with "raft_first_layer_density" and "raft_first_layer_expansion", allowing to disable support 1st layer expansion completely. While the two configuration values start with "raft_", they are applied to the 1st support layer even if the raft is disabled #3772.

7) The support interface pattern is newly configurable with "support_material_interface_pattern" to "default", "rectilinear" and "concentric". Default is concentric for soluble interfaces and rectilinear for non-soluble support interfaces. We expect this settings to be useful for printing with soluble interfaces: While the concentric pattern may produce smoother surfaces at sides of an object, rectilinear support interface may produce nicer horizontal surfaces #1197.

8) Improved soluble support interfaces over non-soluble support base columns (#5823). Printing a soluble interface directly over non-soluble sparse support is not a good idea. Soluble support material often does not stick properly to the non-soluble material and the soluble material may not bridge the gaps between sparse support lines. Based on #5903 by @spiky2021, PrusaSlicer newly extrudes half of the support interface layers with the support base material, so that the dense soluble support interface material is extruded over a dense base interface material layer. While the soluble interface pattern is now configurable with "support_material_interface_pattern", the non-soluble dense interface is always extruded with rectilinear pattern, which bridges better over the sparse support.

9) The FDM sparse zig-zag infill algorithm was redesigned to support dense support interface layers reliably #2969 #4295 #4951, #6058.

10) Brim is newly calculated around the object, not around the 1st layer of the support and supports are printed over the brim on other layers #713 #1156 #3395 #3396.

FDM supports gizmo 'autoset by angle' improvements: cd1322ce3ffbdc3b3b34bc9ab619f6f3b233b179
    - Extra dialog for autosetting by angle in FDM supports gizmo was removed
    - Highlighting facets by angle is now controlled by a slider in the main gizmo dialog
    - User is allowed to paint even when using the slope highlighter
    - The button to turn highlighted facets to blockers was removed, it made no sense
    - Highlighted facets are now rendered in light blue

PrusaSlicer is based on the pioneering work of Alessandro Ranelucci and the RepRap community on the Slic3r project. Alessandro made his first public source code's first commit is from 2011-09-01, thus the PrusaSlicer based on Slic3r is now nearly 9 years old and a lot has changed since then indeed. The 3D printers are no more a rarity, ABS is not the only filament, motion systems are accurate and extruders are no more leaky. Thus adjustments to the slicing algorithms are called for.

Slic3r's strategies of FDM supports and object over support differ from the other FDM slicers. Namely, Slic3r was designed to make use of the FDM bridging capabilities to circumvent the necessity of supports. And printing bridges with ABS was not that easy: The bridges were reliable only if extruding thick strands. Combining the thick bridges with supports required the 1st layer objects being printed thicker than the other layers, leading to ugly object undersides.

All the other FDM slicers evolved differently: The first layer over supports is printed with the same flow as the other layers, thus the first layer over supports looks nicer as long as the strands bridged reliably or supported by a support interface. For support materials that do not bride reliably, dense support is required for high quality of objects over supports.


The following support generator issues were fixed:

- Fixed spilling of the FDM supports using the old "grid" support style due to some numerical inaccuracy issues #5209 #6067.
- Reduced leakage of the FDM supports using the old "grid" support style through object holes. The leakage was significatly with thin walled objects. Newly the supports are only allowed to fill a grid cell, never to expand into a neighboring support grid cells, and the risk of leakage through thin walls was reduced by over-sampling the support grid #5054.
- Fixed excessive cooling slow down over supports. Cooling was incorrectly calculated from the time to print a support layer when the support layer was printed at its own Z height. PrusaSlicer may print a support layer at its own Z height not synchronized with any other object print Z height to guarantee the support contact Z distance. As the cooling slow down was incorrectly applied to each layer independently, a support only layer and the successive objet layer were slowed down unnecessarily. Newly PrusaSlicer applies a cooling slow down logic to all support layers together with the object layer being supported #984.
- Fixed paint-on supports on horizontal surfaces, where the painted regions were assigned incorrectly to one layer below or one layer above the painted regions due to numerical issues #5948.
- Fixed excessive 1st layer support raft expansion. PrusaSlicer used to fill the holes in the 1st layer support raft on purpose to improve adhesion, however this behavior was found too aggressive. Filling the holes in the support 1st layer is disabled now while the user may newly apply a higher raft_expansion if one wants a stronger 1st layer adhesion #430.
- Fixed leakage of 1st layer support raft through thin object walls during the 1st layer support raft expansion. The 1st layer support raft is newly expanded carefully with multiple steps to avoid the leakage #2245.
- Fixed unnecessary support interafaces created by aggressively merging concentric support interfaces #4570.
- Re-enabled "Enforce support for first N layers" even if "Generate supports" is disabled #470.

## FDM Raft enhancements #1277 #2823 #3425 #6053

The raft newly supports separate configuration of "raft_contact_z_distance". Indeed, we want the "raft_contact_z_distance" to be smaller than "contact_z_distance", as we value the quality of the 1st object layer over raft interface and it is easy to remove raft with a blade. Also the "raft_expansion" is newly configurable.

First object layer above the raft interface is no more printed with a bridging flow, but a normal flow. This produces much nicer bottom object surface.

The raft rework is based on #6003 thanks @nemart69 for contribution.

## FDM brim and first layer

The following properties of the FDM support generator changed:
- The "first_layer_heigth" parameter was made global to the print, it is no more object specific. We consider the 1st layer height to be a property of the print. Also the skirt and brim has always been shared among multiple objects, thus allowing different 1st layer height for different objects was questionable from the start.
- Because now first_layer_height is now print specific, the "first_layer_height" no more supports relative values wrt. object layer height. "first_layer_height" defined relative to the object layer height is converted to an absolute value when importing a config file or a project file.

Added a single perimeter to the first layer of support or raft.
Fixes [Request] Add optional perimeter to raft #756
Fixes First support layer does not stick to bed #2101

New parameters raft_first_layer_density and raft_first_layer_expansion
to influence the 1st layer of raft or support.
Fixes Allow to disable raft under support structures. #3772
Fixes raft is larger than necessary #2568
Fixes Supports on the build plate should have a solid bottom interface for better adhesion #1165

Changed the 1st layer infill to rectilinear even for soluble materials.
Fixes first layer of support for multi filament support oddly spaced #1445
Fixes Full Soluble Materials interfacing into Models + Soluble material noise on Bed #684


Reworked brims 73c9f939e07916350bb0a70eeb4fee28da7dad9d #2680 #1033 #286
Brim doesn't consider Elefant Foot Compensation #3870

## Negative volumes, modifier & extruder override rules

PrusaSlicer newly supports "negative volumes" to subtract pieces of geometry from a model #4920. While there was a way to achieve a similar effect by setting zero number of top / bottom layers, zero perimeters and no infill in earliner versions of PrusaSlicer, the new "negative volumes" are much easier to use and they are processed faster and the old workaround produced artifacts as in #5095.

PrusaSlicer newly clips the volumes and applies the modifiers in the order they are presented at the side panel, latter volume clipping the former one, latter modifier overriding the former modifier or volume. The attributes are newly collected in the following order: 
1) Global parameters
2) Object parameters
3) Volume parameters
4) Layer range parameters
5) Modifier parameters
6) Extruder ID by Multi-material painting

This is a breaking change, where in earlier PrusaSlicer versions modifier parameters were applied over object parameters, ignoring parameters of volumes, layer range modifiers and other modifier meshes with which they overlap #5986. This was particularly painful for multi-material prints, where an application of a modifier mesh to set an infill rate resetted the extruder ID to the object default one #2657 #3012 #6091. Also newly a "Default" extruder assigned to a modifier mesh or a layer range modifier does not change the extruder of the underlying geometry.

Mutual clipping of multi-material volumes newly respects the order at the object list while in the earlier PrusaSlicer versions the volumes were first grouped by an extruder ID and then clipped #3272 #3318 #4114 #5831. Please note that the clipping order was changed as well: The latter volume newly clips the former volume. This is a breaking change, however we believe it is worth it as the new order is natural especially for the chaining of modifier attributes.

Following bugs were fixed during the refactoring:
- Modifiers applied over an object with contour simplification (parameter 'resolution') produced gaps inside the object along the modifier boundary #6451 thanks @supermerill for pointing out the issue.

## Fuzzy skin #2010

We have ported the popular Fuzzy Skin feature of Cura into PrusaSlicer, thanks to the Cura team for keeping Cura open source. The Fuzzy Skin feature in PrusaSlicer works the same as in Cura: Fuzzification is applied to external perimeters only, hole perimeters may or may not be fuzzified. The perimeter is being resampled with a random step size and each new sample point is being shifted inside or outside of the perimeter by a random length. This simple algorithm produces surprisingly nice results suitable for tool handles or just to give the print surface a new interesting look or to hide print imprecisions.

## Multi-material wipe tower

- Soluble filament is known to not bind to other materials well. Thus for the wipe tower stability, PrusaSlicer newly does not use soluble filament for wipe tower perimeters or wipe tower sparse infill #1948.
- Soluble filament is known to not bridge well. Thus PrusaSlicer newly never wipes a soluble filament over a sparse wipe tower, but it prints a dense layer of non-soluble filament at the layer below for the soluble filament to stick to #2818.
- Wipe tower first layer is newly printed with non-soluble material if possible by reordering the 1st layer extrusions to start with the soluble material, thus the soluble material will not be purged at the 1st layer #3953.
- Fixed an issue where the travel speed was not used when moving from a custom tool change position to the wipe tower #5483.
- Wipe tower 1st layer is newly extruded with first_layer_speed.
- Improved placement of extruder priming regions on circular beds #6459.
- Before moving to the wipe tower, filament is newly retracted using a normal retraction length, while it was retracted using the tool change retraction length before.
- Wipe tower brim width is newly adjustable.

## Support for [3DLabPrint](https://3dlabprint.com/) airplane models

PrusaSlicer newly supports slicing of 3DLabPrint airplane models. These 3DLabPrint models were designed to be sliced with Simplify3D with a single perimeter and no infill to produce a single perimeter wing surface reinforced by single perimeter ribs. From the solid geometry point of view, these models contain overlapping bodies, thus they are not valid solid models. After the model is sliced, polygons in each layer are merged and further processed with a [Clipper](http://angusj.com/delphi/clipper.php) library by most of the FDM slicers, including PrusaSlicer, Cura and most likely by the closed source Simplify3D as well, however the slicers differ in what [fill rule](http://www.angusj.com/delphi/clipper/documentation/Docs/Units/ClipperLib/Types/PolyFillType.htm) they apply by default. Simplify3D always uses the Even-Odd fill rule, while Cura and PrusaSlicer use the Positive fill rule by default. To allow slicing the 3DLabPrint models, PrusaSlicer implements a new "Slicing Mode" option, allowing one to switch between the "Positive" (default) and "Even / Odd" rule. Yet another new "Slicing Mode" option "Close Holes" will make PrusaSlicer to fil in all internal structures #3062 #3708.

## Sequential print

ENABLE_SEQUENTIAL_LIMITS  75677ba810040ab583ad6b2e19a3a4e9ac90745a

Fix aligned seam when sequential printing is enabled  bd2cbea202b459cfdfa17389dfa27b9b033f3954
Fix of #5437 - Make it clear on the G-code slider that color change is not supported for sequential print a49d34c6f30df5d0d21a1ec6b3e932028c777334

## G-code generator, firmware flavors

### Support of modern Marlin firmware

Prusa's MK2 and MK3 printers are based on a heavily modified legacy Marlin running on an 8-bit Atmel microcontroller, while the Prusa3D Mini printer and our upcoming 3D printer models are based on Marlin 2 running on a 32bit ARM platform. Until now, PrusaSlicer produced G-code for the legacy Marlin firmware only. We newly split the Marlin firmware flavor to 'Marlin (legacy)' and 'Marlin 2' to be able to support new Marlin 2 features, above all the more fine grained acceleration control, separating the acceleration while traveling from acceleration while extruding #1089 #1994 #6457.

With the 'Marlin (legacy)' firmware flavor active, M204 Pa Rb Ta is emitted at the G-code preamble, where a, b are the values from machine limits, while M204 S... is emited for feature type dependent acceleration settings.
With the 'Marlin 2' firmware flavor active, M204 Pa Rb Tc is emitted at the G-code preamble, where a, b, c are the values from machine limits, while M204 P... is emited for feature type dependent acceleration settings, not overriding the travel acceleration.

### Other new features
- Added new parameter to enable / disable gap fill. Until now one was able to disable gap fill by setting gap fill speed to zero, which was counter intuitive #2956 #5999 thanks @xorza.
- One may newly set the travel speed for the Z axis independently from travel speed in other axes. The new "travel_speed_z" configuration value defaults to zero, meaning that the "travel_speed" shall be used instead, thus being backward compatible with the old profiles and project files #2945 #3995 #6365 #6369 thanks @martinbudden.
- RepRapFirmware specific: Use "M204 P" instead of "M204 S" to control acceleration #5740 thanks @rsobik.
- PrusaSlicer newly generates M73 code with the remaining times to the next color change or pause print event. The remaining time G-code M73 has been extended with two new remainig times: Cxx and Dxx for normal vs. stealth (silent) printer mode.
- Added macro processing of color_change_gcode, pause_print_gcode and template_custom_gcode custom G-codes when emitting them into the output G-code. #5782
- Added a new placeholder for custom toolchange gcode (toolchange_z), which contains Z coordinate of the tool change at the top of a wipe tower, while layer_z contains the Z coordinate of the last object layer printed. The two Z coordinates differ in case the wipe tower was generated without sparse layers #3834.
- G-code post-processor is newly executed before the G-code is copied to the target location. Indeed, running a post-processing script on SD card is not a good idea #6000 thanks @xorza.

### The following G-code generator bugs were fixed:
- PrusaSlicer emits various annotations for its own use, namely to augment the G-code for viewing. For example, layer height could not be guessed from the G-code reliably for bridges or for layers over supports, thus PrusaSlicer emits ";HEIGHT:xxx" when the current layer height changes. There is a risk however, that the user may enter the same annotation into some of the custom G-code block thus confusing the G-code viewer. The PrusaSlicer newly checks for the reserved comments in custom G-codes and isses a warning both when such a G-code comment is entered into custom G-code parameter and when a G-code is produced using such a questionable custom G-code block #5538.
Fixed unnecessary travels after calling the avoid crossing perimeters when the wipe is enabled.    
- Fixed an issue in "avoid crossing perimeters" with the extruder wipe enabled, where there were unnecessary travels produced in the opposite direction of the wipe travel 8f293f0cb560b80b6ace68d1febdb026b379097f.
- ?? #6095 - Fixed toolpaths generation 613f961b9fab7fb5515644d49585fd3447079e5a
- Fixed a bug in fan speed ramp up formula #5893.
- Fixed initialization of the random number generator for the custom G-code macro processor https://github.com/prusa3d/PrusaSlicer/pull/5219#issuecomment-794515454.
- Fixed first layer slow down in case the "autospeed" feature was enabled. Fix merged from upstream slic3r, thanks @alranel #5829.
- Fixed hang-up with very low infill rates due to rounding to zero followed by a division by zero #5910.
- Reworked the skirt generator to generate skirt just at non-empty layers (layers that actually extruder object or support) and to respect minimum layer height. Skirt generator stops at the first layer where those two conditions cannot be met simultaneously. #5652.
- Fixed unnecessary splitting of solid fill surfaces. This was a regression issue introduced in PrusaSlicer 2.3.0 during the implementation of infill anchoring #4437 #5988.
- Fixed application of painted seams in case the painted triangles were strictly vertical.
- Fixed "Iron all surfaces" feature #5703.

## G-code viewer improvements

The following new features were implmented for the G-code viewer:
- The G-code newly supports visualization of seams #6755. 
- The G-code viewer also newly supports visualization of the G-code snippet centered around the active G-code line. The G-code snippet is shown once the extruder position is moved using the horizontal slider.
- A current G-code line number is now shown now at the horizontal slider instead of an index of a move #5611.
- Extrusions produced by the custom start G-code were not visualized as extrusions, but as travel lines. They are newly displayed correctly as custom extrusions and they are visualized as if extruded at the 1st layer independent of their Z position and extrusion height.
- The G-code may be newly colored by the temperature of the active extruder #4402 #6106 thanks @combolek.
- The printing time of the first layer is newly available at the G-code legend.
- Filament used (length and weight) per extruder and per Color Change interval is newly shown at the G-code legend #2825.
- The G-code legend may not fit small screens, thus it has newly been made scrollable.

The following bugs were fixed:
- The used filament weight and cost are newly correctly shown for PrusaSlicer generated G-codes by the stand-alone G-code viewer by parsing the filament density and cost from the G-code config section.
- Prusa's own G-codes Tc, Tx and T? specific to Multi Material Upgrade (MMU) no more produce warnings to the console #6006.
- PrusaSlicer generated G-codes are now imported correctly even if the G-code is prefixed with an additional header, for exmaple generated by ArcWelder #6117.
- Extended the G-code processor to read G28 (move to origin) #5843.
- Improved compatibility with newer Simplify3D G-codes by extracting the print bed size from their G-code.
- Similar to the Marlin 2 firmware, RepRapFirmware expects M204 P instead of M204 S to set the acceleration while extruding #5599 #5740 thanks @rsobik.
- Multi-material specific: If Fix of #6232 - Layer preview number scale and print time problem. 995512f2807d1e026533c814f6fabf655a7610ab
    Problem description:
    When "Print Settings -> Multiple Extruders -> No sparse layer" is enabled, then "Smart" Wipe Tower is used for wiping.
    As a result, each layer with tool changes is splited for min 3 parts: first tool, wiping, second tool ...
    But vertical slider wasn't respect to this case.

## SLA improvements

Tamas SLA auto orientation rework with UI to select old / new
SLA Fix slow cancellation of rasterization step fixes #6253
Fix normal direction when exporting STL (#6406) 978b3594926cfcd7f0dfe343999f43abbde526b1

Bugs fixed regarding SLA mode:
- SLA preview - Do not show full object when slider is at 1st layer c54ce89883294661c4d050cbfa85f1a17e4c3077

Trimming after hollowing in SLA mode e57eca0289e2f5e3e6bb2f6d6fa53e0fc48987c3 82954ba7152dc05f76445614e17ed97edbe0091e
SLA Drill holes one by one and display warning of any of them fails 4b9de0398fae01b45cdfc739f8a6c91533357672 .. 3e5e0206512eb8a953ee26478d967baa3116d651

Show a notification when attempting to slice during SLA support points editing 3fd36f08e0a239fa58dcbdfcdf4c0e4281ff215b
    This should also fix #5736 and a similar crash when deleting an object during manual editing (which was introduced between 2.2.0 and 2.3.0)
Show an error notification when attempting to save 3MF while editing SLA support points
    The notification disappears when it is no longer valid. 70573484c29fc7f80a634a4eedbbb9c1d495c23e
Also, backspace on macOS in SLA gizmo now deletes points and not the whole object, which was quite unexpected. b30a6d588390ec50b60828e4560dd252b9155993

## Project state

Fix of #6212 - Cannot select "New Project" after deleting models in saved project, continuing overwrites old project
ENABLE_PROJECT_DIRTY_STATE ENABLE_PROJECT_DIRTY_STATE_DEBUG_WINDOW
Unsaved changes in 3DF file are lost without warning when Closing PS program (Win10 x64) #5998

Changed logic to avoid saving a project while a gizmo is in editing mode  1d4f7a8870db9535f5394b2e53e56bcaf8b02347

Miniz - 64bit, streaming, faster storing, not limited to 2GB uncompressed
    Fix of Repair with Netfabb does not work on builds after 2.3.0 release (Windows 10) #6193
    This is more a workaround than a fix: Windows 10 3D model fixing API refuses
    to load a zip64 encoded 3MF. We need to get in touch with Microsoft on that
    issue, for now the 3MFs generated for the Windows 10 3D model fixing API
    will be limited to 4GB. Saving a bigger 3MF will fail.
	Lukas H f50046b31bc2b8c7ef36e21778cf5e889e945d7f 671c2ace17cc01d3959ef11973805fb756a4fbfa 02a0955a5f7ac1b65d1b1c801252bf746dd808b5

#6473 - Update titlebar when opening a project file by double-clicking the file icon 123c5af34743e5a639f862936ae4af46689fecda


## Moving the object below the print bed #1513

We are newly allowing an object to be moved below the print bed to print just the part of the object above the print bed. Arguably this was already doable with the "Cut" tool, but the new way is much simpler to use and very handy for example if one just needs to flatten the bottom of an uneven object to be printable without a raft. We do not allow the object to be lifted above the print bed: Elevated objects are not printable without a raft and supports. If an object is not flat, raft shall be enabled for the object by the user. 

An object is either on the print bed or below the print bed. If an object is on the print bed, the software behaves as before: After rotating and scaling, the object Z position is adjusted to touch the print bed. On the other hand, if an object is partially below the print bed, scaling and rotation does not change object's Z position as long as the object is not elevated above the print bed. If an object is elevated above the print bed, it is again lowered to touch the print bed. There is also a new button "Drop to bed" at the object manipulation panel to move the object back to the print bed, however the same action may be done just by elevating the object above the print bed with the move gizmo and letting it drop back to the print bed.

If the object is partially below the print bed, a white contour is drawn along the object - print bed intersection to indicate where the object will be trimmed. When manipulating the object with a move / rotate / scale gizmos or when hovering over the object with a mouse cursor, the white intersection contour is drawn not clipped by the object to make it easier to flatten an uneven bottom of an object.

Moving objects below print bed is not allowed in SLA mode for now as it would make the placement of SLA supports confusing. Thus when switching from an FDM printer to a SLA printer, all objects below the print bed are being lifted to touch the print bed.

## Automatic Color Print for signs

After slicing a sign object, a notification is newly shown in the G-code viewer informing that the object looks like a sign and that one may want to use the Color Print feature to manually switch the filament. If one agrees with the suggestion by clicking on the notification hyperlink, the color change events are inserted into the vertical scroll bar.

This feature was proposed by @richrap, thanks for the suggestion.
Implemented Auto Color Print ad55756257365c5ca40f66f49506b4823ff607be RichRap Implemented suggestion of the auto color change, if model looks like sign 5f6253390fef6f3cfe0f19422723a811e081d5df 1569dad5de053920328fc9888afdadcfb62df0aa

## Shape Gallery

We have implemented a Shape Gallery offering both system shapes distributed with PrusaSlicer installation and user shapes installed into user's configuration directory. The Shape Gallery could be used to insert a shape on the plater, as an additional part of an object or as a modifier similarly to how a built in shape (cube, cylinder, sphere) has been inserted by earlier PrusaSlicers. The Shape Gallery could be used for example to emboss a recycling code to the bottom of an object #4349, for loading Mickeymouse brims to augment brims etc. STL and OBJ files may be loaded by the "Add" button or by drag & dropping into the Gallery window. A thumbnail is generated for a user shape automatically, which is saved as an PNG image file, however the user may want to replace the generated thumbnail image with her/his own.

## Upload progress

Many of our users run a small or not so small print farm, thus they may use a single PrusaSlicer session to slice and upload G-codes to multiple 3D printers in succession. To better support this workflow, we implemented the following improvements:
- The existing "Print Host Upload Queue" dialog newly supports sorting by columns and a file size column has been added.
- Size and position of the "Print Host Uplad Queue" dialog is newly persistent.
- A notification is popped up in the 3D view for each upload task initiated showing an upload progress. Thus in most cases one will not need to open the old "Print Host Upload Queue" dialog at all.

## Mesh simplification 

quadric edge collapse

## Other UI improvements

- PrusaSlicer newly displays the decimal separators according to user's locales, while a dot was displayed before. ??? Locales 5a1441f9b7b9bb6d35b97ad9cbc25a94c2700d7b to 429eda5666498f1b685397cfa07fbbfa5ba259ac and later
- "Split to objects" feature newly supports splitting a multi-volume object into multiple objects, while this feature used to split just a single volume into multiple objects before. If the object has multiple volumes, its volumes are assigned each to its own object. First after the object has a single volume only, "Split to objects" will split a volume into multiple disconnected objects if possible.
- Show info about custom supports and seam variable layer height in ObjectList Settings should be above the new info items, info items are selectable
- FPS visualization with hotkey ??
- Scott Mudge Add border to filament color in combo box to improve visibility of light filaments. 1fff5a624ceaa80bfb278fea9015618366f3d79b
- Compare two profiles Added menu item "Window->Compare presets" to compare more than one type 4cdcfe600598b5cb725fa346be6b7aa9e8bd7906
- Added hot keys "1-9" for assigning an extruder number to an object or a volume with the keyboard focus at the object list, "0" assigns the "default" extruder. Similarly, a new hotkey "p" toggles the "printable" flag of the selected objects or volumes. #6216.
- The "Printable" menu item is newly available for multiple object selection as well 3a5360651de2b8af4a3d46b89c884222e1963f5d.
- OSX specific: Enabled the platform standard "Cmd+M" hot key to minimize the application. The "3DConnexion legacy set sensitivity dialog" hot key was changed to "Cmd+Shift+M" on OSX.
- The background of the XYZ fields in the "Object manipulation panel" may newly be colored with the color of the gizmo axes (red, green, blue). Configurable in Preferences by "Use colors for axes values" in Manipulation panel, disabled by default #4931.
- Once the user paints support enforcers and supports are not yet enabled, a notification is newly shown suggesting to enable supports by clicking on a hyperlink.
- Fixed minor text alignment issue in G-code viewer vertical scroll bar #6182.
ObjectList: Smart update of the min height in respect to the items count. Min 7 items and max 15 items
Move text color selection from ButtonsDescription to Preferences dialog (related to #5489) 6effa3032231088a0da5d882666c4ac7451b9223

## Other new features and improvements
- Linux specific, also applies to Linux on Chrome OS: Desktop integration support (conditionally compiled) allows one to install desktop integration files (PrusaSlicer.desktop, PrusaSlicer-gcodeviewer.desktop and the icons) into user's desktop. The desktop integration is offered by the installation wizard and dekstop integration may also be installed / deinstalled manually from the Configuration menu. Manual desktop integration is quite useful if one experiments with multiple AppImages of different PrusaSlicer versions, the last one for which the desktop installation is performed wins.

## Bugs fixed

## UI bugs fixed
- OSX specific: Fixed handling of spin controls at the Purging Volumes dialog, the spin control values were sometimes not accepted #6056.
- Multi-material specific: Fixed crashing after decreasing number of printer extruders and accessing object popup menu #6094.
- Fixed inconsistency when copying an object, which is marked as not to be printed #5619.
- Linux / GTK specific: Fixed asserts emited by the Platter preset combo boxes #5510.
- Linux / GTK specific: Fixed assert in installation wizard, on filament selection page #5152.
- Multi-material specific: After deleting all but the last volume from an object, the object's default extruder is newly initialized with the extruder of the last volume remaining 03dee860713a6161479c401cc1fc4b46ef6697c2. This has not been done before leading to the object being sliced with the extruder of the volume, while just the color of the object's extruder was shown in the object list.
- Linux / GTK specific: Fixed the "view" combo box at the bottom of the screen, which centered the active item around the mouse cursor, thus often pushing most of the combo box items out of the screen. This is an unfortunate behavior of GTK Choice control, which we have now replaced with a Combo Box control #6110.
- Fixed installation wizard issue newly introduced in wxWidgets 3.1.4, where the spin controls to define nozzle and filament diameters did not accept commas. Worked around by replacing these spin controls with text inputs.
- Linux / GTK specific: Fixed surprising opening of an edit field when one pressed a letter key with the object list focused b87c03fc0937b27431833b4de0ebb013d9b49fa8.
- Fixed rare crash when deleting last obejct from plater 0c7095d807efd960fb779a26b2647ec6e1e45c02.
- ??? Unify Delete/Backspace behaviour in gizmos with the rest of slicer. b30a6d588390ec50b60828e4560dd252b9155993
- Windows specific: Fixed focus issue after closing a "parameter validation error" message box and returning the focus to the parameter page 3c37aed2f8c52634fdc9e74a8f59f4cc505d8c3c.
- Linux / GTK3 specific: Fixed insufficient height of combo boxes on the plater side panel #5163 #5505.
- Fixed copy / paste of multiple objects with different attributes assigned (for example with different infill rate) leading to "Unsupported Selection" error #5517.
- Fixed extrusion width validation logic in case the extrusion width was specified wrt. layer #4631.

## Other bug fixes
- Windows specific: ASUS and MSI install applications, which use libraries from [Nahimic](https://www.nahimic.com/). These Nahimic libraries are then injected into our PrusaSlicer on start-up and they lead to a crash of PrusaSlicer on start-up on some dual screen setups. We were not able to fix the issue as we were not able to get our hands on such a system, thus we implemented detection of black listed DLLs being injected into PrusaSlicer, we report them and advise to disable those services. Also the black listed DLLs injected into PrusaSlicer are being shown by the System Info dialog #2142 #2522 #3689 #4793 #5091 #5573.
- Linux specific: Fixed invocation of PrusaSlicer by referencing prusa-slicer binary with a $PATH variable or symlink #5542 #5751.
- Fixed command line slicing with no printer technology (FDM or SLA) specified. Slicer should slice in FDM mode when no printer_technology is provided. This was broken between 2.2.0 and 2.3.0 (1bffc2b), where 2.3.0 sliced in SLA mode by default, but saved the output as .gcode #5029.
- Fixed crash in arrangement when the polygons to be arranged contained duplicate points #5749.
- Fixed parsing of --scale-to-fit command line parameter, reworked the scaling algorithm, which has been broken since PrusaSlicer 2.0. Also added a new command line parameter '--ensure-on-bed', which is 'true' by default: When an object is placed on the print bed, it is being aligned in Z to sit on the print bed, which corresponds to what the PrusaSlicer would do when an object is imported into the UI #5772.
- Fixed crash when splitting models from command line using the '--split' command line parameter and empty meshes are created during the splitting #5979 #5991 thanks @combolek.
- Initialization of PrintConfig derived classes was not thread safe #6475, thanks @supermerill for pointing out that issue.
- Fixed deadlock when canceling the slicing while gcode is creating thumbnails #6476, thanks @supermerill for pointing out the issue.

## New 3rd party printer profiles

Updated MK2 & MK3 textures 57a73c576933091f7c4fc0aab9f9e50fe04a05b5
creality Pascal de bruijn
Anycubic Kossel texture #5747
Updated print temperature for Das Filament PLA #5693
Added gCreate gMax printer profiles, thanks @gordo3di

## Localization
- Dictionaries for CZ, DE, ES, FR, IT and PL were updated by Prusa Research.
Contributors are welcome, please check the [localization guide](https://github.com/prusa3d/PrusaSlicer/blob/master/doc/Localization_guide.md)


## Architecture, infrastructure

- We removed libglut dependency, which is one little step forward to deprecate legacy OpenGL.
- We updated ImGUI to version 1.75.
- Windows specific: Enabling /utf-8 on MSVC should fix compilation errors on Chinese Windows #5583.
- Windows specific: Visual Studio newly supports Address Sanitizer. PrusaSlicer newly supports ASAN builds on Windows using the -DSLIC3R_ASAN=on CMake switch the same way as on Posix platforms.
- We have fixed huge number of compiler warnings. We are striving to keep our builds warning free on all major platforms.
- OSX specific: We increased the minimum required OSX version from 10.9 to 10.10 due to an update of wxWidgets, that does not compile on OSX 10.9.
- CMakeLists was updated to require MINIMUM_BOOST_VERSION 1.66.0 due to Base64 dependency #3375 #5508 thanks @pmjdebruijn.
- When compiling wxWidgets as a static dependency, wxMediaCtrl support is no more compiled in as we don't need it and wxMediaCtrl requires unexpected compile dependencies on Linux #5815 #6160.
- Linux / GTK sepcific: Fixed compilation against wxWidgets 3.0 #5752 thanks @sebastianha.
- Updated boost version from 1.70.0 to 1.75.0 due to an issue with newest Xcode / clang incorrectly reporting that it supports __cpp_lib_uncaught_exceptions while it does not if targeting older platforms. This issue has been worked around first in boost 1.74.0.
- Fixed boost dependency URL as the original host's lifetime has ended #6349 thanks @krisrok.

## Documentation

#5042 cpinamtz Make clearer Linux instructions
#6047 the line `brew install cmake git gettext` wasn't visible due to formatting error Alexander Bougakov <Bougakov
Note regarding absolute paths Felicia Hummel (#6111)
Updated localization guide aa19870c5410e4cff3caa567524b211d8250a5ad
Ray Ackley  Update How to build - Windows.md #3743 

	

## Known issues

## What is in the working

## Where you can help


## Presets

- Fixed a loophole in PrusaSlicer, where the user was allowed to save his own profile name under the name of a system profile alias (aka symbolic name). For example, user was able to save the "0.2mm QUALITY @MK3" profile as "0.2mm QUALITY" user profile, which is the symbolic name of the system profile #5638.
- Fixed crash when loading a config bundle as a config with a multi-material profile active where different filament profiles were selected. Fix of prusa 2.3.0 crash with 0.25 nozzle #5825 Importing a config bundle as a config file was broken for multi material FDM printers, where a different filament was active for each extruder. 5294a48ee8bdbf808ed4b9570778657b3c2e15ab
- Fixed reload from disk after a project is loaded from a 3MF. Reload from disk worked for a fresh project, but for a project loaded from 3MF the "reload from disk" feature did not reload a geometry at the same position and scale #5541.
- Reload from disk was not available for geometries imported from a 3MF or AMF format (for example if the 3MF or AMF was exported from SolidWorks) #5071.
- Fixed storing of "pause print" custom G-code message into a project file. The "pause print" message was correctly emitted into G-code for a fresh project, but not after the project was loaded from 3MF #5888.
- Fixed activation of printer specific "default" print / filament / sla print / sla material profiles after the first printer ever is installed by the Configuration Wizard.
- Fixed storing / loading of the list of Printer profiles associated with a Physical Printer profile. Printer profile names containing semicolons or leading / trailing spaces were not handled correctly #5503.
- Implemented automatic conversion from meters to millimeters on loading of extremely small objects, which most likley were exported in meters. Also new menu items were added to convert from / to meters manually #4521.
