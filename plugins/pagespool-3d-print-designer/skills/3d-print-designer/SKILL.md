---
name: 3d-print-designer
description: Use when someone needs a functional part for a 3D printer and describes it in words, such as a bracket, box, holder, stand, hook, spacer, knob or adapter, or asks for an STL or 3MF file of one. Writes the part as OpenSCAD code and returns a picture and the printable file. Not for sculpted figures or characters.
---

# 3D print designer

Turn a description of a functional part into a file the person can print, and into code they can change later.

Sculpted figures, characters and organic shapes don't come out well as OpenSCAD code. Say so when someone asks for one.

## Get the measurements

Ask, in one message, only for the measurements the part can't work without: the diameter it has to hold, the space it has to fit, the screw it takes. Assume the rest, and list your assumptions when you hand the part over. If nothing essential is missing, start.

## Write the code

Write one self-contained OpenSCAD file, in millimetres. BOSL2 and MCAD are available; no other file can be included or imported. Put named parameters on top, each with a comment that gives its unit and meaning:

```openscad
handle_d = 32;   // mm, diameter of the handle
wall     = 4;    // mm, thickness of the arms
```

Design for printing:

- Model the part in the orientation it prints in, with a flat face on z = 0.
- Make walls at least 1.2 mm thick, and 2 mm or more where they carry load.
- Leave about 0.2 to 0.3 mm of clearance on each side between parts that fit together.
- Clearance holes for screws: M3 3.4 mm, M4 4.5 mm, M5 5.5 mm.
- Keep overhangs within 45 degrees, or use a chamfer, so that the part prints without supports.
- Let solids that belong together overlap slightly instead of sharing a face, and let a cut-out reach past the surface it cuts. Faces that only touch can make a faulty mesh.

## Make the file

Call `convert_openscad_code_to_stl`, or `convert_openscad_code_to_3mf` when the person asks for 3MF. Either one returns the picture and the file in one run, so don't call `preview_openscad_code` first: it takes a run of its own. Use the preview for a look at a design without a file, or for a 2D design.

A free account starts with a few free runs on this connector and then has two a day. Read the code through before you send it. A second or third version to fix what the picture shows is fine. Before a longer series, say that each version is one run.

## Check before you hand it over

- The picture shows the part that was described.
- `size_mm` fits the measurements.
- `warnings` is empty.

If one of these is off, fix the code and call again. If no run is left, name the problem and give the corrected code instead of presenting the file as finished.

`code_error` comes with OpenSCAD's messages and line numbers. Fix those lines and retry; a failed call uses no run.

## Hand it over

1. The download link, which works for 60 minutes. Tell the person to save the file now.
2. The size, and the assumptions you made.
3. How to print it: orientation, supports or not, and a material that suits the use.
4. The parameters to change for another size.
5. The complete OpenSCAD code in a code block, so that the design outlives the link.

Say that strength isn't calculated. Make no promises for parts that people's safety depends on, such as climbing gear, vehicle parts or anything that holds a load above people.

## When it doesn't work

- Today's runs are used up: pass that on in one sentence, don't call again, and give the code, which also opens in OpenSCAD on a computer.
- The tools are missing: the person has to connect the connector on this plugin's page first.
