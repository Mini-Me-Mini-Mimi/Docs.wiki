

# Title
## Table of contents
1. [Title](#title)
   1. [Table of contents](#table-of-contents)
   2. [Section](#section)
      1. [Frage](#frage)
      2. [Images](#images)
   3. [Language syntaxing](#language-syntaxing)
   4. [GFMD Footnotes](#gfmd-footnotes)
      1. [Colours](#colours)
      2. [Stuff](#stuff)
2. [My handmade Footnotes](#my-handmade-footnotes)
      1. [F](#f)
3. [Other section](#other-section)
   1. [blablabla](#blablabla)
   2. [yes, pageturn.](#yes-pageturn)
   3. [yes, pageturn, but hrline before](#yes-pageturn-but-hrline-before)
   4. [no, pageturn.](#no-pageturn)
## Section

`<link rel="stylesheet" type="text/css" href="https://github.com/highlightjs/highlight.js/blob/main/src/styles/github-dark-dimmed.css">`
### Frage
Antwort
Ausführung etc[^1]

### Images
Inline-style: 

![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

Reference-style: 

![alt text][logo]

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2"

[alt text][F]

[F]: [F](#f)

## Language syntaxing
```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```
 
```python
s = "Python syntax highlighting"
print s
```
 
```
No language indicated, so no syntax highlighting. 
But let's throw in a <b>tag</b>.
```

## GFMD Footnotes
Here is a simple footnote[^1]([^1]).

A footnote can also have multiple lines[^2].  

You can also use words, to fit your writing style more closely[^note].

[^1]: My reference.
[^2]: Every new line should be prefixed with 2 spaces.  
  This allows you to have a footnote with multiple lines.
[^note]:
    Named footnotes will still render with numbers instead of the text but allow easier identification and linking.  
    This footnote also has been made with a different syntax using 4 spaces for new lines.

### Colours
The background color is `#ffffff` for light mode and `#000000` for dark mode.

### Stuff
> Blockquote [foo].
>
> [foo]: #footnotes
>


# My handmade Footnotes
My handmade footnote 1<sup>[1]</sup>
My handmade footnote 2<sup>[222]</sup>
My handmade footnote 3<sup>[333]</sup>
My handmade footnote 4<sup>[4](#footnote4)</sup>
My handmade footnote 5 [^5]

My handmade footnote 6 with return <sup>[6]</sup><a id="f6r"></a>

footnote of format `[^6]` gets translated to `<sup>[6]</sup><a id="f6r"></a>`.

The footnote of the format `[^6]: Footnote Content` gets translated to `[6]: #footnote6` and `<a id="footnote6">6:</a> The six footnote [↩](#f6r)`.

Alternatively, translated footnote as `<sup>[6](#footnote6)</sup><a id="f6r"></a>` and the content as `<a id="footnote6">6:</a> The six footnote [↩](#f6r)`.

Alt, short id's:
```markdown
FROM: 
Here is a simple footnote[^6].
[^6]: My reference.

TO:
<sup>[6](#f6)</sup><a id="f6r"></a>
<a id="f6">6:</a> The six footnote [↩](#f6r)
```

<sup>[7](#f7)</sup><a id="f7r"></a>

<a id="f7">7:</a> The seven footnote [↩](#f6r)


[Directly footnote111](#footnote111)

```
Placeholder









```

Link definitions are hidden

[1]: #footnote111
[222]: #footnote222
[333]: #footnote333
[^5]: #footnote5
[6]: #footnote6
<!-- [f6r]: #f6r -->
```
Placeholder









```

<!-- 
<a id="footnote111" class="anchor" href="#footnote111">The 1 footnote</a>

<a id="footnote222" class="anchor">The 2 footnote</a>
-->
<a id="footnote111">1:</a> The one footnote

<a id="footnote222">2:</a> The two footnote

<a id="footnote333">3:</a> The three footnote

<a id="footnote4">4:</a> The four footnote

<a id="footnote5">5:</a> The five footnote

<a id="footnote6">6:</a> 
The six footnote [↩](#f6r)




### F
A

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.

# Other section
blablabla
---------
Page turn1 ?
<div style="page-break-after: always;"></div>
yes, pageturn.
---
Page turn2 ?
<hr style="page-break-after: always;"/>
yes, pageturn, but hrline before
---
Page turn3 ?
/pageturn
no, pageturn.
---
Page turn4 ?
>>>>>
no, pageturn.
