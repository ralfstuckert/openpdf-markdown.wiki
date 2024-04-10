
In order to render an image you can use the regular markdown. You can find the following examples on images in the [Test-Class](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/kotlin/com/github/ralfstuckert/openpdf/markdown/ImageMarkdownRendererTest.kt)
and the resulting [PDF](https://github.com/ralfstuckert/openpdf-markdown/blob/main/src/test/resources/com/github/ralfstuckert/openpdf/markdown/image.pdf).


`![some text](https://avatars.githubusercontent.com/u/23091459?s=200&v=4)`

The result looks like:

![some text](https://avatars.githubusercontent.com/u/23091459?s=200&v=4)


The problem with image markdown is, that it - currently - does not support image sizing by standard. That's
why the usual way to get around this restriction is using HTML:

## HTML &lt;img&gt; Tag
The &lt;img&gt; tag is the only HTML tag currently supported, in order to support image scaling, which
is a featured heavily needed. You may specify width or height in order to scale the image:

`<img src="https://avatars.githubusercontent.com/u/23091459?s=200&v=4" width="100" />`

<img alt="image"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/image.png" width="100" />

or both in order to change the aspect ratio:

`<img src="https://avatars.githubusercontent.com/u/23091459?s=200&v=4" width="500" height="100" />`

<img alt="image-scaled"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/image-scaled.png" width="500" />


As with most other markdown you may embed it anywhere:

`you can embed an image <img src="https://avatars.githubusercontent.com/u/23091459?s=200&v=4" width="20" /> in your text`

<kbd><img alt="image-inline"  src="https://raw.githubusercontent.com/wiki/ralfstuckert/openpdf-markdown/images/image-inline.png" width="250" /></kbd>

