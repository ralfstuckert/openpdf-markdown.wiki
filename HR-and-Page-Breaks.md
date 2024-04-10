## Basic Horizontal Ruler
In order to render a ruler you can use the regular markdown. You can find the following examples 
on rulers in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/HorizontalRuleMarkdownRendererTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/horizontalRuler.pdf).

```
A simple horizontal ruler
---
```

<kbd><Img alt="hr-simple"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/hr-simple.png" width="800" /></kbd>

## Width and Alignment
You can customize rendering of the ruler be setting a width percentage and specifiying
an alignment:
```
markdownRendererRegistry = MarkdownRendererRegistry(defaultRenderContext).apply {
    registerRenderContextFunction(HORIZONTAL_RULE_RENDER_CONTEXT_KEY, true) {
        val parentRenderContext = this
        derive {
            this[PdfRenderContextKeys.WIDTH_PERCENTAGE] = 80f
            this[PdfRenderContextKeys.HORIZONTAL_ALIGNMENT] = HorizontalAlignment.right
        }
    }
}
```

```
width of 80% right aligned
---
```

<kbd><Img alt="hr-80"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/hr-80.png" width="800" /></kbd>

## Customizing Color and Thickness
You may also customize other rendering options like the line color and thickness:

```
markdownRendererRegistry = MarkdownRendererRegistry(defaultRenderContext).apply {
    registerRenderContextFunction(HORIZONTAL_RULE_RENDER_CONTEXT_KEY, true) {
        val parentRenderContext = this
        derive {
            this[PdfRenderContextKeys.COLOR] = Color.blue
            this[PdfRenderContextKeys.LINE_THICKNESS] = 3f
        }
    }
}
```
```
in blue with a thickness of 3
---
```

<kbd><Img alt="hr-blue"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/hr-blue.png" width="800" /></kbd>

## Page Breaks
A special feature is to use rulers to trigger page breaks. Since this is not a standard
markdown you have to enable it:

```
markdownRendererRegistry = MarkdownRendererRegistry(defaultRenderContext).apply {
    registerRenderContextFunction(HORIZONTAL_RULE_RENDER_CONTEXT_KEY, true) {
        derive {
            this[PdfRenderContextKeys.PAGE_BREAK_ON_HORIZONTAL_RULE_ENABLED] = true
        }
    }
}
```
```
you can configure horizontal ruler as a page break
---
Here comes a new page...
```
<kbd><Img alt="hr-page-break-I"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/hr-page-break-I.png" width="500" /></kbd>

...

<kbd><Img alt="hr-page-break-II"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/hr-page-break-II.png" width="500" /></kbd>
