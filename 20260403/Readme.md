## Colors

HTML colors are specified with predefined color names, or with RGB, HEX, HSL, RGBA, HSLA

**Color Names:** Red, Green, Yellow, Blue etc.

**RGB**: rgb(red, green, blue)

*Example*: rgb(255, 0, 0) | rgb(0, 0, 255)

**HEX**: #rgb 

*Hexadecimal*: 0-9, A, B, C, D, E, F

*Example*: #f00, #00f, #0f0, #000, #fff

**Another Hex**: #rrggbb

*Example*: #ff0000, #00ff00, #0000ff, 

**RGBA**: rgba(red, green, blue, alpha)

*alpha* values ranges from 0 - 1.Where 0 means 0% and 1 means 100%

*Example*: rgba(255,0,0,1), rgba(255,0,0,0.5), rgba(255,0,0,.1)

**HSL**: hsl(hue, saturation, lightness)
*Hue*: Color wheel from 0 to 360
- 0 : red
- 120 : green
- 240 : blue
*Saturation*: 0% represent shades of grey and 100% represent full color.
*Lightness*: 0 represent black and 100% represent white.
*Example*: hsl(0, 100%, 50%), hsl(240, 100%, 50%), hsl(120, 100%, 50%)

**HSLA**:  hsla(hue, saturation, lightness, alpha)

*Example*: hsla(0,100%,50%, 1), hsla(0,100%,50%,.5), hsla(0,100%,50%,.1)

## HTML Links

- HTML links are also called hyperlinks.

- <a> tag defines a hyperlink.

**<a href="url">Link Text</a>**

- href is also called hyperlink reference, which indicates the link's destination. 

- Link text are only visible to the reader.

- An unviisted link is underlined and blue
- A visited link is underlined and purple
- An active is unerlined and red

**target attribute**

- It specifies where to open the linked document

- *_self* - Default. Opens the document in the same window/tab
- *_blank* - Open document in new tab or window
- *_parent* - Opens the document in the parent frame
- *_top* - Opens the document in the full body of the window


**Absolute URLs & Relative URL**

- *Absolute*:  Full web address
- *Relative*: Local link

## Images

- <img> 
- *src* - It is used to specify the image link (absolute | local/relative)
- *alt* - Alternative text
- *width*
- *height*

## Tables

- *Table cell* - <td></td>
- *Table row* - <tr></tr>
- *Table headers* - <th></th>


## Lists

- Unordered : <ul></ul>
- Ordered : <ol></ol>
- List items: <li></li>

## Block Level & Inline Level

- Block level elements always takes up the full width.
- Inline level elements takes up only used width and allow other element to render.

## Div

- <div> element is by default a block level element.
- It is often used to group sections of a web page together.

## Class & Id attribute

- Multiple HTML elements can have common or same class

- We cannot use same id for more than one element in a single HTML document