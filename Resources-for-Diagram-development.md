Use the language `de.itemis.mps.editor.diagram` to create diagrams. It should be used instead of the deprecated language `jetbrains.mps.lang.editor.diagram`. A very short introduction to the language can be found in the [documentation](https://jetbrains.github.io/MPS-extensions/extensions/editor/diagrams/).

The used Java library behind the language is the deprecated library [jgraphx](https://github.com/jgraph/jgraphx). If you can't find the code in the language runtime, it probably comes from this repository.

For layouting the diagrams, the [Eclipse Layout Kernel](https://eclipse.dev/elk/) is used:

- [Playground](https://rtsys.informatik.uni-kiel.de/elklive/examples.html)
- [Reference](https://eclipse.dev/elk/reference.html)

There is a list of open issues for the language: [Diagram: Meta Issue](https://github.com/JetBrains/MPS-extensions/issues/120).
