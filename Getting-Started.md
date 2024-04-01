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

<img alt="strong"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong.png" style="max-width:300px" />

All common markup is supported, e.g. **emphasis**, **strikethrough**, **headings**, **links** etc, 
see [Basic Markup](Basic-Markup) for more information on that.

## Customization
You may also customize the default rendering of the markup or even replace the renderer code at all.
Here is an example of alternating the rendering of strong to a Times Roman 17 font in blue color:
```
"let's change the rendering of strong **to blue times roman with size 17** or whatever you want"
```
<img alt="strong-custom"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-custom.png" style="max-width:700px" />

See the chapter [Custom Rendering](Custom-Rendering) for more information on that. You will 
find more detailed information in the dedicated chapters on

* [Images](Images)
* [Lists](Lists)
* [Tables](Tables)
* [Horizontal Rulers and Page Breaks](HR-and-Page-Breaks)
