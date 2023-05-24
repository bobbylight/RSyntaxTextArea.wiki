
```java
 textArea.addParser(new AbstractParser() {
    @Override
    public ParseResult parse(RSyntaxDocument document, String style) {
        final DefaultParseResult rv = new DefaultParseResult(this);
        rv.addNotice(new DefaultParserNotice(this, "Message", 4));
        return rv;
    }
});
```