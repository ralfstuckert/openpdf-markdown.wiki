The common table markdown is supported, as well as customizing the table rendering, see the following examples.
You can find the following examples on tables in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/TableMarkdownRendererTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/table.pdf).

## Basic Tables
```
A simple table
| **Column 1** | **Column 2** | **Column 3** |
|----------|----------|----------|
| Hello there, what's going on | Beat's me | The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog |
| | hihi | |
```

<kbd><Img alt="table-simple"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/table-simple.png" width="800" /></kbd>

## Customizing Table and Column Width
[Customization](Customization) allows you to alter table rendering in many ways. Also there are some
extra features like changing the width of the table resp. the columns. In order to change the table width
you may specify the widht percentage, as e.g. in the following example to `80%`. Also you may use weighted
columns in order to alter the column width. Since it is a non-standard behavior you have to enable it.
```
 elementMarkdownRendererRegistry = ElementMarkdownRendererRegistry(defaultRenderContext).apply {
    registerRenderContextFunction(TABLE_RENDER_CONTEXT_KEY, true) {
       derive {
           this[PdfRenderContextKeys.WIDTH_PERCENTAGE] = 80f
           this[PdfRenderContextKeys.WEIGHTED_WIDTHS_ENABLED] = true
       }
    }
 }
```
```
A table with 80% width and weighted columns
| **Small Column** | **Big Column** | **Medium Column** |
|---|----------|-----|
| Hello there, what's going on | Beat's me | The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog |
| | hihi | |
```

<kbd><Img alt="table-80"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/table-80.png" width="650" /></kbd>

The key to weighted columns is the following line in the markdown:

`|---|----------|-----|`

The number of dashes per column in respect to the overall count determines the width of the column.

## Custom Borders
As already mentioned, [Customization](Customization) allows you to alter table rendering in many ways, e.g. you may change 
the size and color of the border:

```
elementMarkdownRendererRegistry = ElementMarkdownRendererRegistry(defaultRenderContext).apply {
   registerRenderContextFunction(TABLE_RENDER_CONTEXT_KEY, true) {
      derive {
          this[PdfRenderContextKeys.BORDER_COLOR] = Color.blue
          this[PdfRenderContextKeys.BORDER_WIDTH] = 2f
      }
   }
}
```
```
A table with a custom border
| **Column 1** | **Column 2** | **Column 3** |
|----------|----------|----------|
| Hello there, what's going on | Beat's me | The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog |
| | hihi | |
```
<kbd><Img alt="table-custom-border"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/table-custom-border.png" width="800" /></kbd>

Or even no border at all by setting the border width to zero:
```
| **Column 1** | **Column 2** | **Column 3** |
|----------|----------|----------|
| Hello there, what's going on | Beat's me | The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog |
| | hihi | |
```
<kbd><Img alt="table-no-border"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/table-no-border.png" width="800" /></kbd>

## Colspan
Another extra feature on tables is using colspan. Since it is a non-standard behavior you have to enable it.

```
elementMarkdownRendererRegistry = ElementMarkdownRendererRegistry(defaultRenderContext).apply {
   registerRenderContextFunction(TABLE_RENDER_CONTEXT_KEY, true) {
      derive {
         this[PdfRenderContextKeys.COLSPAN_ENABLED] = true
      }
   }
}
```
```
A table using colspan
| **Column 1** | **Column 2** | **Column 3** | **Column 4** | **Column 5** |
|----------|----------|----------|----------|----------|
| one | two | three | four | five |
| Hello there, what's going on | The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog ||| yeehaw |             
```
<kbd><Img alt="table-colspan"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/table-colspan.png" width="800" /></kbd>

You advice the renderer to use colspan by providing consecutive separators after the cell you want to give more space:
```
| Hello there, what's going on | The quick....the lazy dog ||| yeehaw | 
```
