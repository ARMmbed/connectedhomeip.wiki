## How to define the head of a GN project

Heads of GN projects are defined with a `.gn` file. When GN is run it looks at the current and parents directory to find a `.gn` files that indicates the root of the project.

That `.gn` file must contain a `buildconfig` that points to the global project build config. That build config sets the default toolchain.

To get more help: `gn help dotfile`.  