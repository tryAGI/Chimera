# Third-party notices

This NuGet package bundles native builds of
[CHIMERA](https://github.com/jamesondh/chimera-vocal-synth)
at upstream revision `b2e681c3b48f18f7c9ed67e2bd08e8f8539f8160`.

CHIMERA is copyrighted by Jameson Hodge and licensed under MIT; see
`licenses/CHIMERA-LICENSE` included in the package.

Native binaries are compiled by GitHub Actions from the pinned upstream source
rather than downloaded from unsigned release hosts.
The CMU pronunciation dictionary is **not** distributed: configure
`ChimeraStreamingOptions.EnglishDictionaryPath` separately.
