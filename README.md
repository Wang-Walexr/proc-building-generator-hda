# Procedural Building Generator (Houdini HDA)

A procedural building generator built in Houdini, designed for real-time engine consumption via Houdini Engine (tested in Unreal Engine 5.5/5.7). Generates a fully parametric single building with quantized brick-scale geometry, bay-based window/door/wall distribution, and roof detailing, packaged as a single HDA with PDG-aware subnet architecture.

**Companion Unreal project:** [https://github.com/Wang-Walexr/proc-building-unreal] - shows this HDA driving a live UE5 material system (stylized brick shader) via Houdini Engine.

![Building Generator](./docs/building_generator.png)
*Building Generated snapshot from HDA*

![Building Generator Parameter UI](./docs/building_generator_parameter.png)
*Houdini Engine parameter interface for the Building Generator HDA*

## What it does

Given a footprint size, floor count, and seed, the generator produces:
- A grid-based footprint, quantized to bay-unit multiples so window/door spacing stays consistent regardless of building size
- Floor-row division via Bricker-based polygon extrusion
- Per-bay window/wall/door tagging using a seeded hash, with axis-aware wall ID assignment so bay logic reads correctly on all four building faces
- Corner reservation logic, so windows/doors never generate directly at a building corner
- Adaptive door-zone buffering, ensuring door placement leaves sensible clearance from adjacent windows
- Custom facing-axis cubic UV projection for windows and doors (built manually since the installed Houdini version lacked a dedicated cubic UV node)
- Wall UVs locked to a real-world brick unit, so materials built against that scale (e.g. brick shaders) tile correctly without manual adjustment
- Roof geometry with parapet and overhang
- Material grouping via `unreal_material` attributes, so the correct material assignment carries through automatically on import into Unreal

## Parameters

|     Parameter     |     Default     |     Description                                                        |
|-------------------|-----------------|------------------------------------------------------------------------|
|       Width       |       10        | Building footprint width, quantized to bay-unit multiples              |
|       Depth       |       8         | Building footprint depth, quantized to bay-unit multiples              |
|       Seed        |       0         | Randomizes window/door pattern per building                            |
|    Floor Count    |       3         | Number of floors generated                                             |
|    Floor Height   |       3         | Real-world height per floor (meters)                                   |
|     Brick Unit    |      0.25       | Real-world scale unit (meters) all wall UVs and geometry are locked to |
|  Window Frequency |      0.5        | Probability a given bay becomes a window vs. plain wall                |
|     Door Width    |      1.3        | Door opening width                                                     |
|     Door Height   |      2.2        | Door opening height                                                    |

## Tested integration

Verified live in a UE5.5 project via Houdini Engine (used since the installed plugin version wasn't yet compatible with UE5.7). All nine parameters confirmed working through Houdini Engine's live parameter interface, including Seed correctly reshuffling the window/door pattern in real time.

## Key technical notes

- **Float-grouping bug in corner detection**: an early version of corner-reservation logic used Attribute Promote for wall-maximum detection, which failed due to a float-grouping type mismatch, fixed by introducing an explicit integer `wallID_int` attribute.
- **Cubic UV projection**: Houdini's version in use lacked a built-in cubic projection node for the facing-axis window/door UVs, so this was built manually from scratch.
- **Brick-unit UV locking**: wall UVs are divided by a fixed `Brick_Unit` at the wrangle level, so any brick-scale material built downstream (see companion Unreal repo) can use raw UV directly with zero additional scaling.

## Usage

This HDA is intended to be consumed via Houdini Engine inside a supported host application (Unreal, Unity, Maya, etc.), not run as a standalone Houdini scene. See the companion Unreal repo for a working integration example with a full stylized material system built against this HDA's output.

## License

This project is shared for portfolio review purposes. Please don't reuse, redistribute, or repurpose this work without first reaching out. I am happy to discuss if you're interested.