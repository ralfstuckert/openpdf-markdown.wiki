# Basic Markup

### Strong
`"This is some text with **strong markup**"`

The result looks like:

![strong](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong.png)

As usual, you can use either double astrisk or double underscore.
```markup __over
linebreaks__ works.
```

![strong-linebreak](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-linebreak.png)

And for sure you can mix up markup, e.g. you can use strong in headings:
```
# heading with **strong markup**
```

![strong-heading](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-heading.png)

You can find more examples on strong in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/StrongProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/strong.pdf).

All common markup is supported, as e.g.

### Emphasis
`"This is some test with _emphasis markup_"`

![emphasis](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/emphasis.png)

You can find more examples on emphasis in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/EmphasisProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/emphasis.pdf).

### Strikethrough
`"This is some text with ~~strikethrough markup~~"`

![strikethrough](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strikethrough.png)

You can find more examples on strikethrough in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/StrikethroughProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/strikethrough.pdf).

### Headings
```
# Header One

## Header Two

### Header Three

#### Header Four

##### Header Five

###### Header Six
```

![header](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/header.png)

You can find more examples on header in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/HeaderProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/header.pdf).

### Links
```
There is [a link](https://github.com/ralfstuckert/openpdf-markdown) in the text
```

![link-simple](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/link-simple.png)

You can find more examples on header in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/HeaderProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/header.pdf).

```
You can [use **markup** in links <img url="https://avatars.githubusercontent.com/u/23091459?s=200&v=4" height="50" />](https://github.com/ralfstuckert/openpdf-markdown)
```

![link-markup](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/link-markup.png)

### Customization
You may also customize the default rendering of the markup or even replace the renderer code at all.
Here is an example of alternating the rendering of strong to a Times Roman 17 font in blue color:
```
"let's change the rendering of strong **to blue times roman with size 17** or whatever you want"
```
![strong-custom](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-custom.png)

See the chapter [Custom Rendering](Custom-Rendering) for more information on that. You will
find more detailed information in the dedicated chapters on

