The common list markdown is supported, as well as customizing the list rendering, see the following examples.
You can find the following examples on lists in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/ListMarkdownRendererTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/list.pdf).

## Ordered Lists

```
An ordered list
1. first
1. second
    1. sub first
    1. sub second
    1. sub third
```

<kbd><Img alt="list-ordered"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/list-ordered.png" width="170" /></kbd>

## Unordered Lists

```
An unordered list
- first
- second
    - sub first
    - sub second
    - sub third
```
<kbd><Img alt="list-unordered"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/list-unordered.png" width="170" /></kbd>

## Both ordered and unordered
```
A mixed list
- first
- second
    1. sub first
    1. sub second
    1. sub third
```
<kbd><Img alt="list-mixed"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/list-mixed.png" width="170" /></kbd>

## Markdown in Lists
As expected you can use markdown in lists
```
A list with markdown
- **first**
- _second_
    1. sub first
    1. [sub second](https://github.com/ralfstuckert/openpdf-markdown)
    1. sub third
```
<kbd><Img alt="list-markdown"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/list-markdown.png" width="170" /></kbd>

## Custom List Symbols
You may easily customize list symbols by providing a `ListIndexIteratorFactory`, see [Customization](Customization)
for general information on how to customize rendering.

```
elementMarkdownRendererRegistry = ElementMarkdownRendererRegistry(defaultRenderContext).apply {
    registerRenderContextFunction(ListMarkdownRenderer.ORDERED_LIST_RENDER_CONTEXT_KEY) {
        derive {
            this[PdfRenderContextKeys.LIST_INDEX_ITERATOR_FACTORY] = ListIndexIteratorFactory { listLevel: Int, parentPrefix: String ->
                object:RomanAlphabetIndexIterator(listLevel, parentPrefix) {
                    override fun isLowercase(index: Int): Boolean = listLevel%2 == 1
                }
            }
        }
    }
}
```
```
let's change the rendering of a an ordered list to roman letters
1. first
1. second
    1. sub first
    1. sub second
    1. sub third
```
<kbd><Img alt="list-custom"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/list-custom.png" width="500" /></kbd>
