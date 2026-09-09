In chambered cephalopod shells, the chambers are not simply isolated empty spaces. They are connected by a narrow tube called the siphuncle.

The siphuncle passes through the chambered part of the shell and links the chambers together. In living chambered cephalopods, this structure is biologically important because it allows the animal to regulate gas and fluid within the chambers. In the model, it provides a simplified internal feature that helps make the chambered shell architecture more recognisable.

## A Simplified Tube Model

The current implementation treats the siphuncle as a small tube running through the chambered region of the shell.

It is not intended to be anatomically exact. Instead, it captures the basic visual and architectural idea:

- The siphuncle lies inside the shell
- It passes through the chambered region
- It threads from chamber to chamber
- It is offset from the centre of the chamber
- It stops near the boundary between the chambered shell and the living body chamber

This makes it especially useful for nautilus-like and ammonite-like presets where internal chamber structure is visible.

## Using the Existing Shell Mesh

Like the septum builder, the siphuncle builder begins with the completed shell mesh.

The shell mesh is already organised as a sequence of aperture rings. Each ring represents a growth stage.

For each selected growth stage, the model extracts the corresponding aperture ring and estimates its centre:

```
x(c) = mean( x(ring) )
y(c) = mean( y(ring) )
z(c) = mean( z(ring) )
```

These centres provide a rough internal path through the shell.

## Limiting the Siphuncle to the Chambered Region

The siphuncle should not usually continue all the way to the final open mouth of the shell.

The newest part of the shell is treated as the living body chamber, while the older part contains the internal chambers.

The parameter:

```
siphuncle_end_fraction
```

controls where the siphuncle stops along the growth path.

For example, a value of 0.98 means the siphuncle continues through almost all of the shell but stops just before the final aperture region.

This controls the endpoint rather than detecting the living body chamber automatically. The chosen fraction and camera angle determine whether the tube end is visible through the aperture.

## Path Sampling and Chamber Spacing

The builder first selects growth indices at approximately `chamber_spacing` intervals, when that parameter is supplied. These spacing anchors determine the stopping position, together with `siphuncle_end_fraction` and `include_terminal_ring`.

It then generates a tube ring at **every shell growth sample up to that endpoint**, including the samples between anchors. Chamber spacing therefore controls endpoint selection, not the resolution of the tube along its path.

In simplified terms, there are multiple tube sections between chamber positions:

<pre>
septum    septum    septum    septum
  |         |         |         |
  O-o-o-o-o-O-o-o-o-o-O-o-o-o-o-O
           siphuncle tube
</pre>

Previously, only the widely spaced anchors supplied tube sections. Joining them with straight faces produced visible polygonal bends, particularly in helical shells such as Turrilites. Using the intervening shell samples follows the existing curved path without fitting a separate spline.

The builder does not cut holes in septa or solve for exact intersections with their curved surfaces.

## Offsetting the Tube

Real siphuncles do not necessarily pass through the exact centre of each chamber.

The model therefore offsets the siphuncle position away from the chamber centre.

For coiled shells, a local radius is estimated in the XY plane from the aperture ring:

```
r(local) = mean( sqrt( (x - x(c))^2 + (y - y(c))^2) )
```

The siphuncle centre is then placed at:

```
x(s) = x(c) + o r(local) * cos(theta)
y(s) = y(c) + o r(local) * sin(theta)
z(s) = z(c)
```

where o is the siphuncle_offset parameter.

This keeps the siphuncle rotating with the shell growth path while moving it away from the geometric centre of the chamber. When `fixed_offset_angle` is supplied, it replaces theta in these offset calculations.

Orthocones and cyrtocones use a separate placement rule based on the aperture's YZ extents, allowing for the tube radius when calculating the offset. These existing centre-placement rules are unchanged by the improved tube construction.

## Building the Tube

The builder computes the full sequence of centres and radii before generating the tube. It estimates a local tangent from neighbouring path segments, then creates each circular section in a plane perpendicular to that tangent:

```
point = centre + radius * (cos(phi) * width_axis + sin(phi) * height_axis)
```

Here, `width_axis` and `height_axis` are perpendicular unit vectors spanning the cross-section, and phi runs around the circle.

The axes are carried along the path using a rotation-minimising (parallel-transport) frame. This keeps neighbouring rings consistently oriented and avoids sudden frame changes near vertical tangents. The same construction is used for straight, curved and coiled growth modes.

Previously, coiled shells used rings fixed in the global XZ plane. Those sections became oblique to the turning path and could flatten or distort the tube. The moving frames keep the sections perpendicular to the path instead.

Neighbouring rings are then stitched together to form a continuous triangular tube mesh.

The parameter `tube_points` controls the number of vertices **around** each section. Increasing it rounds the circumference; it does not increase sampling **along** the path. Longitudinal resolution comes from the shell growth samples.

`siphuncle_radius` and the existing taper settings determine the radius at each position. With tapering disabled, the base radius is retained; with tapering enabled, the radius scales relative to local shell size, subject to any positive minimum and maximum constraints.

Each triangle retains its original shell growth index in `face_growth_index`, preserving partial-growth rendering and animation. The returned mesh format is unchanged.

## Terminal Ring

When the siphuncle is aligned with chamber spacing, the final chosen chamber interval may not land exactly at the intended stopping point.

With `include_terminal_ring: true`, the spacing-anchor selection includes the growth index selected by `siphuncle_end_fraction`. With it disabled, selection can stop at the last spacing anchor before that index. Dense sampling fills the path only as far as the selected endpoint, preserving this distinction.

When chamber spacing is omitted, all samples through the end-fraction index are used regardless of the terminal-ring flag. A terminal ring is a final cross-section, **not an end cap**: tube ends remain open.

## Validation and Limitations

The frame builder requires at least two finite, distinct consecutive centres. It rejects coincident consecutive centres and abrupt path reversals rather than producing degenerate geometry. Tube sections require at least three circumference vertices.

Dense sampling increases mesh size. For example, the Turrilites preset used during validation increased from 136 to 945 tube rings. No new preset parameters are required, but saved meshes must be regenerated to use the new geometry in the Morphospace Explorer.

The existing offset and radius rules do not guarantee shell containment or prevent neighbouring turns from intersecting if the tube is too thick. The model remains a simplified geometric representation.

For visible internal structures, set `septa_opacity` and `siphuncle_opacity` above zero in the relevant plotting options. This also applies to opaque shell views: zero opacity hides the structures even where the aperture would otherwise reveal them.

## Summary

The siphuncle builder creates a simplified internal tube by:

- Extracting aperture ring centres from the shell mesh
- Selecting growth stages within the chambered region
- Selecting the endpoint using chamber spacing and terminal-ring settings
- Sampling every shell growth stage through that endpoint
- Offsetting the tube from the chamber centre
- Creating perpendicular circular sections with smoothly transported frames
- Stitching neighbouring tube rings into a continuous mesh

Together with the septa, the siphuncle turns the shell from a simple external surface into a recognisable chambered cephalopod architecture.
