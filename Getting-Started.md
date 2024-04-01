# Getting Started
Let's start right away by creating a PDF with some simple markup. We create an 
`OpenPdfMarkdownGenerator` instance with default parameters (we will discuss options later on)
and call the `create()` function with our markup as parameter. The return value is an OpenPDF 
`Element` which we use to create a PDF and write it out as a file:

```kotlin
val markup = "This is some text with **strong markup**"
val element = OpenPdfMarkdownGenerator().generate(markup)

with(FileOutputStream(filename)) {
    val document: Document = Document()
    PdfWriter.getInstance(document, this)
    document.open()
    document.add(element)
    document.close()
}
```
The result looks like:

![strong](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong.png)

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

And for sure you can mix up markup, e.g. you can use strong in headings:
```
# heading with **strong markup**
```

![strong-heading](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-heading.png)


### Customization
You may also customize the default rendering of the markup or even replace the renderer code at all.
Here is an example of alternating the rendering of strong to a Times Roman 17 font in blue color:
```
"let's change the rendering of strong **to blue times roman with size 17** or whatever you want"
```
![strong-custom](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-custom.png)

See the chapter [Custom Rendering](Custom-Rendering) for more information on that. You will 
find more detailed information in the dedicated chapters on

* [Images](Images)
* [Lists](Lists)
* [Tables](Tables)
* [Horizontal Rulers and Page Breaks](HR-and-Page-Breaks)
