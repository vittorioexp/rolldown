# Minification implementation

Rolldown minifies JavaScript after chunks have been rendered and after `renderChunk` hooks have
run. `GenerateStage::minify_chunks` parses each rendered chunk into a fresh Oxc AST, runs the Oxc
minifier, prints it, and collapses the new source map with the chunk's existing map.

## Property-name mangling

Property names shared by separately emitted chunks must use one mapping. Assigning names inside
each chunk independently is incorrect because local property frequencies can choose different
output names for the same original property.

When `minify.mangleProps` is enabled, Rolldown therefore uses Oxc's three-phase
`PropertyMangler` API:

1. Parse every rendered ECMAScript chunk and collect property occurrences into one mangler.
2. Assign one mapping for the complete output graph.
3. During the existing parallel minification pass, rewrite each freshly parsed chunk exactly
   once with that mapping before compression.

The collection pass is skipped entirely when property mangling is disabled. Enabling it adds one
extra parse of each ECMAScript output chunk; the normal per-chunk parse remains responsible for
rewriting, compression, code generation, and source maps.

An input cache can pin or reserve mappings across builds. Rolldown does not currently add the
generated cache to its Rollup-compatible output result, so builds that require stable mappings
across different output graphs must supply the relevant entries themselves.

Property mangling intentionally operates on the final JavaScript syntax. Transformer spans and
property-key provenance belong to earlier module ASTs and must not cross the print-and-reparse
boundary. Options such as quoted-property mangling therefore apply to the JavaScript emitted by
TypeScript and other transforms, as well as code added by render hooks.
