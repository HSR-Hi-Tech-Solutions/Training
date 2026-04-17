# Media in HTML

- For adding video to our webpage we use video element <video> tag.

- Inside video tag we pass source tag/element to attach our video to the video player.

### Attributes in video element

- autoplay : pass this attribute only if you want video to be autoplayed.
- muted : pass this attribute only if you want your video sound track to be muted.
- width : width of video player or video element 
- height : height of video player or video element.
- controls : If you want to show control of video player on the web page.

### Attributes in source element

- src :  Defines the path of the video file (absolute url or relative url)
- type : File format/attach

# CSS

Cascading Stylesheets

- CSS is used for styling or beautification of the website.
- CSS describes how HTML elements are to be displayed on screen

## How to use CSS?

- External : We create a separate css file for the web page or website and we link them to the HTML page.
- Internal : We write css inside HTML document inside <style></style>
- Inline : We write css along with HTML element as attribute style. 

Inline > Internal > External

- It's always recommended to use external css while creating website.


## CSS Syntax

selector {
    proerty : value; //declaration
    property : value; // declaration
}

- Selector - It points to the HTML element you want to style.
- Declaration - It contains one or more declarations separated by semicolons.
- All declaration is surrounded by curly braces.

```
video {
    border: 3px solid red;
}
```

## Selectors:

- It is used to find or select the HTML elements which we want to style.

Types/Categories:

- Simple Selectors
- Combinator Selectors
- Pseudo-class Selectors
- Pseudo-elements Selectors
- Attribute Selectors 