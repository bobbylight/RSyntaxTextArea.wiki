### Overview

The RSyntaxTextArea library includes a [FoldParserManager class](https://github.com/bobbylight/RSyntaxTextArea/blob/master/src/org/fife/ui/rsyntaxtextarea/folding/FoldParserManager.java).  The `FoldParserManager` is a singleton that maps identifiers for syntax styles (e.g. from [SyntaxConstants](https://github.com/bobbylight/RSyntaxTextArea/blob/master/src/org/fife/ui/rsyntaxtextarea/SyntaxConstants.java) to [FoldParser](https://github.com/bobbylight/RSyntaxTextArea/blob/master/src/org/fife/ui/rsyntaxtextarea/folding/FoldParser.java)s).  To add or modify code folding logic for a language, simply call `FoldParserManager.get().addFoldParserMapping()` with the appropriate arguments.

### Another section

TODO