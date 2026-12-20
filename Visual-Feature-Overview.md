RSyntaxTextArea has a large amount of ways to customize both its appearance and functionality. Because this is a rather large project, this page provides a visual overview of many of the cool features RSTA provides.  That way you don't have to trawl through the API to discover them all.

*NOTE: This is a work in progress.*

## Contents

- **[Syntax Highlighting & Languages](#syntax-highlighting--languages)**: [Syntax Highlighting](#syntax-highlighting), [Secondary Language Highlighting](#secondary-language-highlighting), [Code Folding](#code-folding)
- **[Navigating Code](#navigating-code)**: [Bracket Matching](#bracket-matching), [Matched Bracket Popup](#matched-bracket-popup), [Marking Occurrences of the current token](#marking-occurrences-of-the-current-token), [Hyperlinks](#hyperlinks), [Ctrl+Click on Any Token](#ctrlclick-on-any-token)
- **[Editing](#editing)**: [Automatically Close Curly Braces](#automatically-close-curly-braces), [Automatically Close XML Tags](#automatically-close-xml-tags), [Code Templates](#code-templates), [Paste History](#paste-history)
- **[Syntax Checking](#syntax-checking)**: [Parsers (Syntax Checking)](#parsers-syntax-checking), [ErrorStrip](#errorstrip)
- **[Gutter](#gutter)**: [Bookmarking Lines](#bookmarking-lines), [Gutter Icons & Line Highlights](#gutter-icons--line-highlights), [Active Line Range Rendering](#active-line-range-rendering)
- **[Appearance](#appearance)**: [Theming](#theming), [Visible Whitespace](#visible-whitespace), [Margin Line](#margin-line), [Tab Lines](#tab-lines), [Background Images](#background-images)
- **[Files & Clipboard](#files--clipboard)**: [File Loading/Saving](#file-loadingsaving), [Paste as Styled Text](#paste-as-styled-text)

## Syntax Highlighting & Languages

### Syntax Highlighting
RSTA knows how to syntax highlight [48 programming languages](https://github.com/bobbylight/RSyntaxTextArea/tree/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/modes) (and growing!), and is the main reason most folks use this library. Further, if the language you want to render isn't supported, you can implement your own syntax highlighting engine.
<br><sup>
*Related API: [setSyntaxEditingStyle(String)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setSyntaxEditingStyle(java.lang.String))*</sup>

<p align="center">
<kbd>
<img width="551" alt="image" src="https://user-images.githubusercontent.com/1631766/190922380-3c00799f-12e8-48ee-bb01-bbf8ce0890b4.png">
</kbd>
</p>

### Secondary Language Highlighting
For languages where "secondary languages" appear (e.g. JavaScript in HTML), the secondary languages can be rendered with a different background color to easily spot them.  This is particularly useful in generated, or otherwise dense, code.  This feature is enabled by default.
<br><sup>
*Related API:
[RSyntaxTextArea.setHighlightSecondaryLanguages(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setHighlightSecondaryLanguages(boolean))*</sup>

<p align="center">
<kbd>
<img width="535" alt="image" src="https://user-images.githubusercontent.com/1631766/190929961-f427d7b4-ce9a-4342-9379-fd54650f565a.png">
</kbd>
</p>

### Code Folding
Code folding is supported for 32 languages (and growing)!  To enable code folding in RSTA, call `setCodeFoldingEnabled(true)`.
<br><sup>
*Related API:
[setCodeFoldingEnabled(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setCodeFoldingEnabled(boolean))*</sup>

<p align="center">
<kbd>
<img width="394" alt="image" src="https://user-images.githubusercontent.com/1631766/190922444-4faba871-6147-4bd6-b3a3-aecead5d14fd.png">
</kbd>
</p>

## Navigating Code

### Bracket Matching
RSTA will highlight the "matched bracket" if the caret is on a paired bracket.  This works for all languages where curly braces, square brackets, and/or parens are semantically significant. This feature is enabled by default.
<br><sup>
*Related API: [setBracketMatchingEnabled(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setBracketMatchingEnabled(boolean)),
[setPaintMatchedBracketPair(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setPaintMatchedBracketPair(boolean))*</sup>

<p align="center">
<kbd>
<img width="353" alt="image" src="https://user-images.githubusercontent.com/1631766/190922712-01e6d340-3dfa-4638-91bb-f3970a720f0d.png">
</kbd>
</p>

### Matched Bracket Popup
When the caret is on a closing bracket, and the paired opening bracket is off-screen, a tool tip will show the line containing the matched bracket to provide helpful context about the current code block. This feature is enabled by default.
<br><sup>*Related API: setShowMatchedBracketPopup(boolean)*</sup>

<p align="center">
<kbd>
<img width="375" height="101" alt="image" src="https://github.com/user-attachments/assets/9194dcfd-5818-470a-bdf0-f3e7d7e0fa8e" />
</kbd>
</p>

### Marking Occurrences of the current token
All occurrences of the token at the caret position will be marked in the file.  This occurs after a slight delay to avoid possible performance reasons in large files, but that delay is configurable.  Note the types of tokens that RSTA will mark occurrences of depends on the programming language being rendered, e.g. typically variable names and identifiers will use this feature.
<br><sup>
*Related API:
[setMarkOccurrences(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setMarkOccurrences(boolean)),
setMarkOccurrencesDelay(int)*</sup>

<p align="center">
<kbd>
<img width="650" alt="image" src="https://user-images.githubusercontent.com/1631766/190922783-70b2d67d-2143-4ad5-bc3b-a86c7f848545.png">
</kbd>
</p>

### Hyperlinks
Many languages automatically identify hyperlinks in comments.  Ctrl+clicking them (or Cmd+clicking on Macs) will open the URL in a browser. This feature is enabled by default.
<br><sup>
*Related API:
[setHyperlinksEnabled(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setHyperlinksEnabled(boolean)),
[setLinkScanningMask(int)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setLinkScanningMask(int)),
[setHyperlinkForeground(Color)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setHyperlinkForeground(java.awt.Color))*</sup>

<p align="center">
<kbd>
<img width="595" alt="image" src="https://user-images.githubusercontent.com/1631766/190922830-75042168-0f3e-43ef-aea0-f70960bea0a5.png">
</kbd>
</p>

### Ctrl+Click on Any Token
Beyond URLs in comments, you can make *any* token clickable: an identifier that should jump to its declaration, a file path or class name that should open in your application, and so on.  Install a `LinkGenerator`, and RSTA will ask it about the token under the mouse whenever `Ctrl` (`Cmd` on Macs) is held down.  If it returns a `LinkGeneratorResult`, the token is underlined like a hyperlink, and clicking it calls the result's `execute()` method.  For example, the built-in `SelectRegionLinkGeneratorResult` selects a range of text, which is all you need for "go to declaration" within the same file.  If `execute()` returns a `HyperlinkEvent`, it is sent to the text area's `HyperlinkListener`s.
<br><sup>
*Related API:
[setLinkGenerator(LinkGenerator)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setLinkGenerator(org.fife.ui.rsyntaxtextarea.LinkGenerator)),
[LinkGeneratorResult](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/LinkGeneratorResult.html),
[SelectRegionLinkGeneratorResult](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/SelectRegionLinkGeneratorResult.html)*</sup>

```java
textArea.setLinkGenerator((ta, offs) -> {
    Token t = ta.modelToToken(offs);
    if (t != null && t.getType() == TokenTypes.IDENTIFIER) {
        int declOffs = findDeclaration(t.getLexeme()); // Your own lookup
        if (declOffs > -1) {
            return new SelectRegionLinkGeneratorResult(ta, t.getOffset(),
                declOffs, declOffs + t.length());
        }
    }
    return null; // Not a link
});
```

<p align="center">
<kbd>
<img width="595" alt="ctrl-click-link" src="https://github.com/user-attachments/assets/b315db80-c7ef-4c52-9011-b200b78db766" />
</kbd>
</p>

## Editing

### Automatically Close Curly Braces
For languages that use curly braces to denote code blocks, the "closing" curly brace will be automatically inserted when Enter is pressed, if necessary. This feature is enabled by default.
<br><sup>
*Related API: [setCloseCurlyBraces(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setCloseCurlyBraces(boolean))*</sup>

### Automatically Close XML Tags
XML, MXML, and BBCode will all automatically insert the closing markup tag when `</` is typed in the editor.  If you don't want this feature, you can turn it off by calling e.g. [XMLTokenMaker.setCompleteCloseTags()](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/modes/XMLTokenMaker.java#L555) (and identically-named methods for other `TokenMaker` implementations for other languages).
<br><sup>
*Related API:
[XMLTokenMaker.setCompleteCloseTags(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/modes/XMLTokenMaker.html#setCompleteCloseTags(boolean))
and related methods on sister classes*</sup>

Note this feature can also be enabled in [`HTMLTokenMaker`](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/modes/HTMLTokenMaker.html), but is disabled by default as many HTML tags are self-closing, and this feature isn't smart enough to know when that is the case.

### Code Templates
Code templates allow you to define shortcuts for commonly-typed code, for example, `psvm` for `public static void main` in Java.  For more information on this feature, see [Example: Code Templates](https://github.com/bobbylight/RSyntaxTextArea/wiki/Example:-Code-Templates).  Also note that, if you need more flexibility, the sister [AutoComplete library](https://github.com/bobbylight/AutoComplete) provides a much more powerful means of code completion.
<br><sup>
*Related API:
[setTemplatesEnabled(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setTemplatesEnabled(boolean)),
[saveTemplates()](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#saveTemplates())*</sup>

### Paste History
Pressing `Ctrl + Shift + V` (`Cmd + Shift + V` on Macs) will display a "Clipboard History" popup, allowing you to select from the most recent 10 or so items in your copy/paste buffer.  This is useful e.g. when you're doing a lot of manual moving around of code.
<br><sup>*Related API: n/a*</sup>

<p align="center">
<kbd>
<img width="314" alt="image" src="https://user-images.githubusercontent.com/1631766/190922655-0ed7f37a-8d05-47fa-88a0-fe7dc5f6e594.png">
</kbd>
</p>

## Syntax Checking

### Parsers (Syntax Checking)
Parsers let you analyze the document as it's edited and report problems.  Each problem (a `ParserNotice`) is rendered as a squiggle underline in the editor, with its message shown in a tool tip, and also appears in the `ErrorStrip` if you use one.  Parsing happens on a background thread a short delay after the user stops typing, so large files stay responsive.  This is how you add compiler errors, linting, or spell checking (the sister [SpellChecker library](https://github.com/bobbylight/SpellChecker) is a parser) to the editor.

To write your own, extend `AbstractParser` and return a `DefaultParseResult` populated with `DefaultParserNotice`s.  Notices can be errors, warnings or informational, and can have their own color and tool tip.  RSTA also ships with two ready-made parsers: `TaskTagParser`, which flags `TODO`, `FIXME` and `HACK` in comments, and `XmlParser`, which reports XML well-formedness (and, optionally, DTD validation) errors.  For a full walkthrough, see [Example: Adding a parser for syntax checking](https://github.com/bobbylight/RSyntaxTextArea/wiki/Example:-Adding-a-parser-for-syntax-checking).
<br><sup>
*Related API:
[addParser(Parser)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#addParser(org.fife.ui.rsyntaxtextarea.parser.Parser)),
[setParserDelay(int)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setParserDelay(int)),
[forceReparsing(Parser)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#forceReparsing(org.fife.ui.rsyntaxtextarea.parser.Parser)),
[AbstractParser](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/AbstractParser.html),
[DefaultParserNotice](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/parser/DefaultParserNotice.html)*</sup>

```java
textArea.addParser(new TaskTagParser());
```

<p align="center">
<kbd>
<img width="560" alt="image" src="https://github.com/user-attachments/assets/95086e29-c389-48eb-b5dd-cdbc422b57a7">
</kbd>
</p>

### ErrorStrip
An `ErrorStrip` is a thin component that sits next to the editor's vertical scroll bar and gives an overview of the whole file.  It shows a marker for every parser notice at or above a configurable level (warnings and errors by default), for marked occurrences of the token at the caret, and for "Mark All" search results, plus a marker for the caret's current line.  Hovering over a marker shows its message, and clicking it jumps to that line.  Its colors are part of the installed Theme.
<br><sup>
*Related API:
[ErrorStrip(RSyntaxTextArea)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/ErrorStrip.html),
[setLevelThreshold(ParserNotice.Level)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/ErrorStrip.html#setLevelThreshold(org.fife.ui.rsyntaxtextarea.parser.ParserNotice.Level)),
[setShowMarkedOccurrences(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/ErrorStrip.html#setShowMarkedOccurrences(boolean)),
[setShowMarkAll(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/ErrorStrip.html#setShowMarkAll(boolean))*</sup>

```java
RTextScrollPane scrollPane = new RTextScrollPane(textArea);
ErrorStrip errorStrip = new ErrorStrip(textArea);
JPanel panel = new JPanel(new BorderLayout());
panel.add(scrollPane);
panel.add(errorStrip, BorderLayout.LINE_END);
```

<p align="center">
<kbd>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/2fa7dcd2-7bf4-4a6d-bd0d-f1f695d082e4">
</kbd>
</p>

## Gutter

### Bookmarking Lines
This is a feature commonly found in IDE's.  Press `Ctrl + F2` (`Cmd + F2` on Macs) to toggle whether a specific line in an open file has a bookmark, then use `F2`/`Shift + F2` to automatically skip to the next or prior bookmark.  Note if you want to use this feature, you need to manually enable it, and also supply your own icon (to ensure it looks good with the overall theme of your application):
<br><sup>
*Related API:
[Gutter.setBookmarkingEnabled(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/Gutter.html#setBookmarkingEnabled(boolean)),
[Gutter.setBookmarkIcon(Icon)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/Gutter.html#setBookmarkIcon(javax.swing.Icon))*</sup>

```java
RSyntaxTextArea textArea = new RSyntaxTextArea(...);
textArea.setSyntaxEditingStyle(SYNTAX_STYLE_JAVA);
scrollPane = new RTextScrollPane(textArea, true);
// Enable bookmarking:
Gutter gutter = scrollPane.getGutter();
gutter.setBookmarkingEnabled(true);
URL url = getClass().getResource("bookmark.png");
gutter.setBookmarkIcon(new ImageIcon(url));
```

<p align="center">
<kbd>
<img width="460" alt="image" src="https://user-images.githubusercontent.com/1631766/190922941-aeddd5b0-5242-4f7c-8c9b-fe4a21fb2d77.png">
</kbd>
</p>

### Gutter Icons & Line Highlights
These two features are independent, but are often used together, e.g. to show breakpoints and the current line of execution in a debugger.  **Gutter icons** can be added to any line, with an optional tool tip, and are shown in an icon column to the left of the line numbers.  **Line highlights** paint a line's background in any color, across every row of the line if word wrap is enabled.  Both follow their line as text is inserted or removed above it, and both return a tag you use to remove them later.
<br><sup>
*Related API:
[RTextScrollPane.setIconRowHeaderEnabled(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/RTextScrollPane.html#setIconRowHeaderEnabled(boolean)),
[Gutter.addLineTrackingIcon(int, Icon, String)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/Gutter.html#addLineTrackingIcon(int,javax.swing.Icon,java.lang.String)),
[Gutter.removeTrackingIcon(GutterIconInfo)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/Gutter.html#removeTrackingIcon(org.fife.ui.rtextarea.GutterIconInfo)),
[addLineHighlight(int, Color)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/RTextArea.html#addLineHighlight(int,java.awt.Color)),
[removeLineHighlight(Object)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/RTextArea.html#removeLineHighlight(java.lang.Object))*</sup>

```java
RTextScrollPane scrollPane = new RTextScrollPane(textArea);
scrollPane.setIconRowHeaderEnabled(true);
Gutter gutter = scrollPane.getGutter();

// Line numbers are 0-based
GutterIconInfo breakpoint = gutter.addLineTrackingIcon(41, breakpointIcon, "Breakpoint");
Object currentLine = textArea.addLineHighlight(41, new Color(255, 255, 170));

// Later...
gutter.removeTrackingIcon(breakpoint);
textArea.removeLineHighlight(currentLine);
```

<p align="center">
<kbd>
<img width="560" alt="image" src="https://github.com/user-attachments/assets/515af5e8-90d5-4161-b993-7b77a4febf92">
</kbd>
</p>

### Active Line Range Rendering
Some languages, particularly those that use curly braces to denote code blocks, can have special rendering in the Gutter to indicate the scope/code block the caret is currently in. RSTA doesn't compute this range itself: your application (or a language support from the sister [RSTALanguageSupport library](https://github.com/bobbylight/RSTALanguageSupport)) calls `setActiveLineRange()` as the caret moves. The range is drawn in the Gutter's icon area, so it requires `RTextScrollPane.setIconRowHeaderEnabled(true)`.
<br><sup>*Related API: [setActiveLineRange(int, int)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setActiveLineRange(int,int))*</sup>

<p align="center">
<kbd>
<img width="560" alt="image" src="https://github.com/user-attachments/assets/bd8c5b0c-b077-46f9-b22a-0e6772b3cc57">
</kbd>
</p>

## Appearance

### Theming
The fonts and colors used in the editor, as well as surrounding components (line number list, `ErrorStrip`, etc.).  You can use this to easily make your application themeable, for example, support both a light mode and a dark mode (provided you also update the `LookAndFeel` accordingly for all the other components).  You can use any of the themes that [come packaged with RSTA](https://github.com/bobbylight/RSyntaxTextArea/tree/master/RSyntaxTextArea/src/main/resources/org/fife/ui/rsyntaxtextarea/themes), or create your own.  More information can be found in [Example: Setting the theme](https://github.com/bobbylight/RSyntaxTextArea/wiki/Example:-Setting-the-theme).
<br><sup>
*Related API:
[Theme.load(InputStream)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/Theme.html#load(java.io.InputStream)),
[Theme.apply(RSyntaxTextArea)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/Theme.html#apply(org.fife.ui.rsyntaxtextarea.RSyntaxTextArea))*</sup>

<p align="center">
<kbd>
<img width="270" alt="image" src="https://user-images.githubusercontent.com/1631766/190929799-156ca00f-c282-4ab3-9679-6854395a0709.png">
<img width="268" alt="image" src="https://user-images.githubusercontent.com/1631766/190929812-8d1b4c47-16b8-4e9a-81b2-787cbac50008.png">
<img width="269" alt="image" src="https://user-images.githubusercontent.com/1631766/190929822-cc4abec2-7bdd-4bd4-891d-34aaa5c8fb6a.png">
<img width="262" alt="image" src="https://user-images.githubusercontent.com/1631766/190929838-3eb3cab9-3f5b-4eac-85e0-4704f21b7e4a.png">

</kbd>
</p>

### Visible Whitespace
Both spaces and tabs can be rendered in the editor, as well as the end-of-line character to help you identify trailing whitespace.
<br><sup>
*Related API:
[setWhitespaceVisible(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setWhitespaceVisible(boolean)),
[setEOLMarkersVisible(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setEOLMarkersVisible(boolean))*</sup>

<p align="center">
<kbd>
<img width="551" alt="image" src="https://user-images.githubusercontent.com/1631766/190930028-90ad7886-a51c-4ed2-ab53-5612a05869e0.png">
</kbd>
</p>

### Margin Line
If you want a visual indicator to avoid writing lines longer than say 120 characters, you can call `setMarginLineEnabled(true)` to draw a line at that offset. This line is colored as part of the selected Theme, and can also be changed programmatically.
<br><sup>
*Related API:
[setMarginLineEnabled(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setMarginLineEnabled(boolean)),
[setMarginLineColor(Color)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setMarginLineColor(java.awt.Color)),
[setMarginLinePosition(int)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setMarginLinePosition(int))*</sup>

<p align="center">
<kbd>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/b033d865-34a2-4aec-9fc6-7a6efb5df55f">
</kbd>
</p>

### Tab Lines
RSyntaxTextArea can render tab offsets to show how many levels lines of code are indented. This property is enabled by default. Like all other properties, the color of these lines is handled by the installed Theme by default.
<br><sup>
*Related API:
[setPaintTabLines(boolean)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setPaintTabLines(boolean)),
[setTabLineColor(Color)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.html#setTabLineColor(java.awt.Color))*</sup>

<p align="center">
<kbd>
<img width="560" alt="image" src="https://github.com/user-attachments/assets/3d22e8a7-8c64-4d88-8b1a-a8acb5b85ddf">
</kbd>
</p>

### Background Images
The editor can paint an image behind its text instead of a solid background color.  The image is scaled to fill the text area, and RSTA takes care of the component's opacity for you.
<br><sup>
*Related API:
[setBackgroundImage(Image)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/RTextAreaBase.html#setBackgroundImage(java.awt.Image)),
[setBackgroundObject(Object)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rtextarea/RTextAreaBase.html#setBackgroundObject(java.lang.Object))*</sup>

<p align="center">
<kbd>
<img width="560" alt="image" src="https://github.com/user-attachments/assets/77608b89-b990-431e-993b-38b6b90ce153">
</kbd>
</p>

## Files & Clipboard

### File Loading/Saving
While the `RSyntaxTextArea` class has all of the code editing logic, there is a [TextEditorPane subclass](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/TextEditorPane.java) that provides most of the I/O features needed by an application - loading and saving files, managing the file's dirty and read-only state, and more.  If your application allows the user to open, edit, and save files, you should probably consider using `TextEditorPane` over raw `RSyntaxTextArea`.
<br><sup>
*Related API:
[TextEditorPane.load(FileLocation, String)](https://javadoc.fifesoft.com/rsyntaxtextarea/org/fife/ui/rsyntaxtextarea/TextEditorPane.html#load(org.fife.ui.rsyntaxtextarea.FileLocation,%20java.lang.String))*</sup>

### Paste as Styled Text
Text copied out of RSTA can be pasted into other applications with fonts and colors preserved.
<br><sup>*Related API: copyAsStyledText(), copyAsStyledText(Theme)*</sup>
