# Selectors

- Simple Selectors 
    - Element Name, id, class
- Combinator Selectors: We select elements based on a specific relationship between them.
- Pseudo-class Selector : We select elements based on a certain state.
- Pseudo-elements Selector : We select and style a part of an element.
- Attribute Selector :  We select elements based on an attribut or attribute value

### Element Selector 

- The element selector selects HTML elements based on element name.

example: 

```
p{
    color: red;
}

h1{
    color: green;
}
```

### id Selector

- The id selector use id attribute of an HTML element to select a specific element.

example:

```
<p id="hsr">This is a paragraph.</p>
#hsr{
    color: blue;
}
```

### class Selector 

- The class selecto selects HTML elements with a specific class attribute.

example: 

```
<p class="hsr">This is a paragraph</p>

.hsr{
    color: yellow;
}
```

### Univesal Selector 

- The universal selector selects all HTML elements on the page.

example:

```
*{
    color: blue;
}
```

### Grouping Selector

- The grouping selects all the HTML elements with the same style definitions.

example

```
h1{
    color: blue;
}

.hsr{
    color: blue;
}

#hsr{
    color: blue;
}

h1, .hsr, #hsr{
    color: blue;
}
```

## Error

- Missing semicolon
- Invalid property name
- Invalid value
- Unclosed braces
- Extra colons or braces

## Colors

In CSS, colors are specified by using a predefined color name, or with a RGB, HEX, HSL, RGBA, HSLA value.

- Background Color
- Text Color
- Border Color


- Color name: red, green, blue, orange etc.
- HEX - #fff, #ffffff
- HSL - hsl(9, 100%, 64%)
- RGB - rgb(255, 0, 0)
- HSLA - hsla(9, 100%, 64%, .5)
- RGBA - rgba(255,0,0,0.5)

## Backgrounds

- Background color 
```background-color```
## Border

- border-style :  dotted, dashed, solid, double, groove, ridge, inset. outset, none, hidden.

- border-width
- border-color
- border-sides
- border-radius

## Margin

- margin
- margin-top
- margin-bottom
- margin-left
- margin-right