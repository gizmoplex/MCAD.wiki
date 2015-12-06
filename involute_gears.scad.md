# Modules

## gear()

### Description
Generates an involute spur gear centered at the origin lying on the XY plane.

### Parameters
* **number_of_teeth** - The number of teeth on the gear.  The default value is 15.
* **circular_pitch** - The distance on the circumference of the pitch circle between corresponding points of adjacent teeth.  The default value is undefined.
* **diametral_pitch** - Ratio of the number of teeth to the pitch diameter.  The default value is undefined.
* **pressure_angle** - The angle (in degrees) between the common normal at the point of tooth contact and the common tangent to the pitch circles. It is also the angle between the line of action and the common tangent.  The default value is 28.
* **clearance** - The distance between the root circle of a gear and the addendum circle of its mate.  The default value is undefined in which case a value calculated as.25/diametral_pitch is used.
* **gear_thickness** - The thickness of the gear.  The default value is 5.
* **rim_thickness** - The thickness of the outer rim of the gear including the teeth.  The default value is undefined in which case a value calculated as 1.5 * gear_thickness is used.
* **rim_width** - The width of the outer rim of the gear as measured from the root circle.  The default value is undefined in which case a value calculated as .1 * root_radius is used.
* **hub_thickness** - The thickness of the hub in the center of the gear.  The default value is undefined in which case a value calculated as 2 * gear_thickness is used.
* **hub_diameter** - The diameter of the hub in the center of the gear.  The default value is undefined in which case a value calculated as .3 * root_radius is used.
* **bore_diameter** - The diameter of the bore in the center of the gear.  The default value is undefined in which case a value calculated as .1 * root_radius radius is used.
* **circles** - The number of circle cutouts around the center hub.
* **backlash** - A distance to reduce the tooth width by along the pitch circle to allow for manufacturing tolerances.  The default value is 0.
* **twist** - The number of degrees the gear is rotated as it is extruded.  This is for making helical gears.
* **involute_facets** - The number of facets used to generate the involute curve on one side of a tooth.  The default value is 0 in which case a value of $fn/4 is used.  If $fn is also 0 (the default), a value of 5 is used.
* **flat** - When true, the gear shape is not extruded.  Although infinitely thin it will be rendered with a thickness of 1.  Otherwise, the gear is rendered normally.  The default value is false.

### Notes
1. Either the circular_pitch or diametral_pitch must be specified to generate a gear.
2. In order for two gears to mesh properly they must have the same pitch and pressure angle.  Their centers must also be positioned such that their pitch circles are tangent.

![](./images/gear.png)