Let's start right away by creating a PDF with some simple markdown. We create an 
`OpenPdfMarkdownGenerator` instance with default parameters (we will discuss options later on)
and call the `create()` function with our markdown as parameter. The return value is an OpenPDF 
`Element` which we use to create a PDF and write it out as a file:

```kotlin
val markdown = "This is some text with **strong markdown**"
val element = OpenPdfMarkdownGenerator().generate(markdown)

with(FileOutputStream(filename)) {
    val document: Document = Document()
    PdfWriter.getInstance(document, this)
    document.open()
    document.add(element)
    document.close()
}
```
The result looks like:

<kbd><Img alt="strong"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong.png" width="350" /></kbd>


All common markdown is supported, e.g. **emphasis**, **strikethrough**, **headings**, **links** etc, 
see 
* [Basic Markdown](Basic-Markdown)

for more information on those. There are also dedicated chapters on

* [Images](Images)
* [Lists](Lists)
* [Tables](Tables)
* [Horizontal Rulers and Page Breaks](HR-and-Page-Breaks)


## Customization
You may also customize the default rendering of the markdown or even replace the renderer code at all.
Here is an example of alternating the rendering of strong to a Times Roman 17 font in blue color:
```
"let's change the rendering of strong **to blue times roman with size 17** or whatever you want"
```
<kbd><Img alt="strong-custom"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong-custom.png" width="800px" /></kbd>

See the chapter [Custom Rendering](Custom-Rendering) for more information on that. 