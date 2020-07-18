Chisel is an extension for **Unity** that allows for _rapid_, iterative, **non destructive** level editing!

* [Click here for information on how to get started](GettingStarted.md)
* Want to help out? [We have some good first issues here](https://github.com/RadicalCSG/Chisel.Prototype/labels/good%20first%20issue)
* If you have questions be sure to ask in the discord! **[Click here for to join the official Discord server!](https://discord.gg/zttNkPQ)**

Notes:
- Chisel requires Unity 2020.2a17 or newer
- UX is still under development
- CSG algorithm is still under development
- It is *not yet* ready for production, but please feel free to try it out, or better yet, help out!

Planned Features (in random order):
* [Debug Visualizations](https://github.com/RadicalCSG/Chisel.Prototype/issues/118)
* [Double sided surfaces](https://github.com/RadicalCSG/Chisel.Prototype/issues/226)
* [Normal smoothing](https://github.com/RadicalCSG/Chisel.Prototype/issues/184)
* [Hotspot mapping](https://github.com/RadicalCSG/Chisel.Prototype/issues/173)
* [Clip Tool](https://github.com/RadicalCSG/Chisel.Prototype/issues/15)
* [Subtractive Workflow](https://github.com/RadicalCSG/Chisel.Prototype/issues/14)
* [Extrusion from existing surface](https://github.com/RadicalCSG/Chisel.Prototype/issues/19)
* [Sub-Models](https://github.com/RadicalCSG/Chisel.Prototype/issues/259)

Known issues:
* [Extrusion generator is glitchy due to problems with convex decomposition code](https://github.com/RadicalCSG/Chisel.Prototype/issues/255)
* [There are some cases where triangulation fails](https://github.com/RadicalCSG/Chisel.Prototype/issues/187)
* There are some cases where overlapping surfaces create overlapping polygon

If you find any failure cases, if possible please provide us with a reproducible scene so we can more easily fix it!

Packages overview:
* `com.chisel.core` Low-level API and functionality (based on DOTS technology)
* `com.chisel.editor` Unity Scene Editor functionality and API, tools and UI
* `com.chisel.components` Unity Monobehaviour runtime API (to allow for possible ECS replacement in future)
* `com.scene.handles.extensions` Custom scene handle extensions

The core technology is based on the algorithm explained in [this GDC 2020 talk](http://www.youtube.com/watch?v=Iqmg4gblreo)

[![GDC Video](http://img.youtube.com/vi/Iqmg4gblreo/0.jpg)](http://www.youtube.com/watch?v=Iqmg4gblreo "Geometry in Milliseconds: Real-Time Constructive Solid Geometry")
