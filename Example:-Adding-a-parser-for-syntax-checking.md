Overview steps:

1. Create an implementation of the [`Parser`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/Parser.html) interface. To make it easy, use [`AbstractParser`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/AbstractParser.html) as a base class.
1. Then you'll need to write the `parse()` method, which returns a [`ParseResult`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/ParseResult.html). To make it easy, use [`DefaultParseResult`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/DefaultParseResult.html) as a base class.
1. The `ParseResult` should contain some [`ParserNotice`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/ParserNotice.html)s. If you use [`DefaultParserNotice`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/DefaultParserNotice.html) as a base class, then you just need to specify a line number and a message.
1. Call [`addParser`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#addParser(org.fife.ui.rsyntaxtextarea.parser.Parser)) on the text area.

Example code:

```java
class ExampleParser extends AbstractParser {
    @Override
    public ParseResult parse(RSyntaxDocument document, String style) {
        DefaultParseResult result = new DefaultParseResult(this);
        result.addNotice(new DefaultParserNotice(this, "Message", 4));
        return result;
    }
}
textArea.addParser(new ExampleParser());
```

A red squiggle underline will appear on line 4:

![image](https://github.com/bobbylight/RSyntaxTextArea/assets/9056906/b687966d-52d7-40d3-8e93-32c429ef63bc)


And a tooltip will appear when you move your mouse over the line:

![image](https://github.com/bobbylight/RSyntaxTextArea/assets/9056906/95184818-b3d8-457f-ba34-e76bf243e936)


