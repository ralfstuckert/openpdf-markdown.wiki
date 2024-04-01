
## Strong
`"This is some text with **strong markup**"`

The result looks like:

<img alt="strong"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong.png" width="350" />

As usual, you can use either double astrisk or double underscore.
```markup __over
linebreaks__ works.
```

<img alt="strong-linebreak"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-linebreak.png" width="190" />

And for sure you can mix up markup, e.g. you can use strong in headings:
```
# heading with **strong markup**
```

<img alt="strong-heading"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-heading.png" width="400" />

You can find more examples on strong in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/StrongProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/strong.pdf).

All common markup is supported, as e.g.

## Emphasis
`"This is some test with _emphasis markup_"`

<img alt="emphasis"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/emphasis.png" width="370" />

You can find more examples on emphasis in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/EmphasisProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/emphasis.pdf).

## Strikethrough
`"This is some text with ~~strikethrough markup~~"`

<img alt="strikethrough"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strikethrough.png" width="380" />

You can find more examples on strikethrough in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/StrikethroughProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/strikethrough.pdf).

## Headings
```
# Header One

## Header Two

### Header Three

#### Header Four

##### Header Five

###### Header Six
```

<img alt="header"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/header.png" width="300" />

You can find more examples on header in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/HeaderProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/header.pdf).

## Links
```
There is [a link](https://github.com/ralfstuckert/openpdf-markdown) in the text
```

<img alt="link-simple"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/link-simple.png" width="240" />

You can find more examples on header in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/HeaderProviderTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/header.pdf).

```
You can [use **markup** in links <img url="https://avatars.githubusercontent.com/u/23091459?s=200&v=4" height="50" />](https://github.com/ralfstuckert/openpdf-markdown)
```

<img alt="link-markup"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/link-markup.png" width="350" />

## Customization
You may also customize the default rendering of the markup or even replace the renderer code at all.
Here is an example of alternating the rendering of strong to a Times Roman 17 font in blue color:
```
"let's change the rendering of strong **to blue times roman with size 17** or whatever you want"
```
<img alt="strong-custom"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-custom.png" width="800" />

See the chapter [Custom Rendering](Custom-Rendering) for more information on that. You will
find more detailed information in the dedicated chapters on

