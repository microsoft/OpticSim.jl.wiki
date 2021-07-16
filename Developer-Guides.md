# Contents

* [Versioning](#versioning)

## Versioning
We use [Semantic Versioning](https://semver.org/), i.e. MAJOR.MINOR.PATCH, where a change in the MAJOR version indicates compatibility-breaking API changes, a change in the MINOR version indicates backwards-compatible feature additions, and a change in the PATCH version indicates backwards-compatible bug fixes. A MAJOR version number of 0 indicates that the API has not yet been fully developed, so each MINOR version change can break compatibility (similar to a MAJOR version change post-1.0.0), but a PATCH version change is still backwards-compatible (similar to a MINOR version change post-1.0.0).

[JuliaRegistrator](https://github.com/JuliaRegistries/Registrator.jl) and [TagBot](https://github.com/JuliaRegistries/TagBot) are set up to automatically register new versions in the Julia Registry and to create corresponding Git tags/releases. This process is triggered by commenting `@JuliaRegistrator register()` on a commit in the main branch, as seen [here](https://github.com/microsoft/OpticSim.jl/commit/7d8b4b8d0e4d1612f50db4baf8755301693b9219#commitcomment-51039775). Note that the version number in the Project.toml must be validly incremented from the previously registered release. See ColPrac's [Guidance on Package Releases](https://github.com/SciML/ColPrac#guidance-on-package-releases) for a detailed description.