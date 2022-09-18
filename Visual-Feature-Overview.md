### Visual Feature Guide

Because this is a rather large project, this page provides an overview of many of the cool features and components RSTA provides.  That way you don't have to trawl through the API to discover them all.

*NOTE: This is a work in progress.*

#### Syntax Highlighting
RSTA knows how to syntax highlight 48 programming languages (and growing!), and is the main reason most folks use this library.

<img width="551" alt="image" src="https://user-images.githubusercontent.com/1631766/190922380-3c00799f-12e8-48ee-bb01-bbf8ce0890b4.png">

#### Code Folding
Code folding is supported for 32 languages (and growing)!  To enable code folding in RSTA, call `setCodeFoldingEnabled(true)`.

<img width="394" alt="image" src="https://user-images.githubusercontent.com/1631766/190922444-4faba871-6147-4bd6-b3a3-aecead5d14fd.png">

#### Paste as Styled Text
Text copied out of RSTA can be pasted into other applications with fonts and colors preserved.

#### Paste History
Pressing `Ctrl + Shift + V` (`Cmd + Shift + V` on Macs) will display a "Clipboard History" popup, allowing you to select from the most recent 10 or so items in your copy/paste buffer.  This is useful e.g. when you're doing a lot of manual moving around of code.


<img width="314" alt="image" src="https://user-images.githubusercontent.com/1631766/190922655-0ed7f37a-8d05-47fa-88a0-fe7dc5f6e594.png">

#### File Loading/Saving
While the `RSyntaxTextArea` class has all of the code editing logic, there is a [TextEditorPane subclass](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/TextEditorPane.java) that provides most of the I/O features needed by an application - loading and saving files, managing the file's dirty and read-only state, and more.  If your application allows the user to open, edit, and save files, you should probably consider using `TextEditorPane` over raw `RSyntaxTextArea`.

#### Theming
The fonts and colors used in the editor, as well as surrounding components (line number list, `ErrorStrip`, etc.).  You can use this to easily make your application themeable, for example, support both a light mode and a dark mode (provided you also update the `LookAndFeel` accordingly for all the other components).  You can use any of the themes that [come packaged with RSTA](https://github.com/bobbylight/RSyntaxTextArea/tree/master/RSyntaxTextArea/src/main/resources/org/fife/ui/rsyntaxtextarea/themes), or create your own.  More information can be found in [Example: Setting the theme](https://github.com/bobbylight/RSyntaxTextArea/wiki/Example:-Setting-the-theme).

#### Bracket Matching
RSTA will highlight the "matched bracket" if the caret is on a paired bracket.  This works for all languages where curly braces, square brackets, and/or parens are semantically significant.

<img width="353" alt="image" src="https://user-images.githubusercontent.com/1631766/190922712-01e6d340-3dfa-4638-91bb-f3970a720f0d.png">

#### Marking Occurrences of the current token
You can mark all occurrences of the token at the caret position by calling `setMarkOccurrences(true)`.  This occurs after a slight delay to avoid possible performance reasons in large files, but is configurable via `setMarkOccurrencesDelay(int)`.  Note the types of tokens that RSTA will mark occurrences of depends on the programming language being rendered, e.g. typically variable names and identifiers will use this feature.

<img width="650" alt="image" src="https://user-images.githubusercontent.com/1631766/190922783-70b2d67d-2143-4ad5-bc3b-a86c7f848545.png">

#### Hyperlinks
Many languages automatically identify hyperlinks in comments.  Ctrl+clicking them (or Cmd+clicking on Macs) will open the URL in a browser.

<img width="595" alt="image" src="https://user-images.githubusercontent.com/1631766/190922830-75042168-0f3e-43ef-aea0-f70960bea0a5.png">

#### Automatically Close Curly Braces
For languages that use curly braces to denote code blocks, the "closing" curly brace will be automatically inserted when Enter is pressed, if necessary.
To turn this feature off, call [RSyntaxTextArea.setCloseCurlyBraces(boolean)](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.java#L2424).

#### Automatically Close XML Tags
XML, MXML, and BBCode will all automatically insert the closing markup tag when `</` is typed in the editor.  If you don't want this feature, you can turn it off by calling e.g. [XMLTokenMaker.setCompleteCloseTags()](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/modes/XMLTokenMaker.java#L555) (and identically-named methods for other `TokenMaker` implementations for other languages).

Note this feature can also be enabled in `HTMLTokenMaker`, but is disabled by default as many HTML tags are self-closing, and this feature isn't smart enough to know when that is the case.

#### Bookmarking Lines
This is a feature commonly found in IDE's.  Press `Ctrl + F2` (`Cmd + F2 on Macs) to toggle whether a specific line in an open file has a bookmark, then use `F2`/`Shift + F2` to automatically skip to the next or prior bookmark.  Note if you want to use this feature, you need to manually enable it, and also supply your own icon (to ensure it looks good with the overall theme of your application):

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

<img width="460" alt="image" src="https://user-images.githubusercontent.com/1631766/190922941-aeddd5b0-5242-4f7c-8c9b-fe4a21fb2d77.png">

#### Secondary Language Highlighting
For languages where "secondary languages" appear (e.g. JavaScript in HTML), the secondary languages can be rendered with a different background color to easily spot them.  This is particuarly useful in generated, or otherwise dense, code.  To turn this feature off, call [RSyntaxTextArea.setHighlightSecondaryLanguages(false)](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.java#L2686).

#### Visible Whitespace
Both spaces and tabs can be rendered in the editor, as well as the end-of-line character to help you identify trailing whitespace.  See [setWhitespaceVisible()](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.java#L3206) and [setEolMarksersVisible()](https://github.com/bobbylight/RSyntaxTextArea/blob/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/RSyntaxTextArea.java#L2567).

#### Code Templates
Code templates allow you to define shortcuts for commonly-typed code, for exmaple, `psvm` for `public static void main` in Java.  For more information on this feature, see [Example: Code Templates](https://github.com/bobbylight/RSyntaxTextArea/wiki/Example:-Code-Templates).  Also note that, if you need more flexibility, the sister [AutoComplete library](https://github.com/bobbylight/AutoComplete) provides a much more powerful means of code completion.
