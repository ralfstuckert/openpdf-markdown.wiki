# Getting Started
Let's start right away by creating a PDF with some simple markup. We create an 
`OpenPdfMarkdownGenerator` instance with default parameters (we will discuss options later on)
and call the `create()` function with our markup as parameter. The return value is an OpenPDF 
`Element` which we use to create a PDF and write it out as a file:

```kotlin
val markup = "This is some **strong text**"
val element = OpenPdfMarkdownGenerator().generate(markup)

with(FileOutputStream(filename)) {
    val document: Document = Document()
    PdfWriter.getInstance(document, this)
    document.open()
    document.add(element)
    document.close()
}
```

![strong](https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/strong.png)
