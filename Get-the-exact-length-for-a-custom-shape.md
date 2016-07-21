When you create a custom shape ([see tutorial Shape & Swirl](http://mojs.io/tutorials/shape/)) you can define it's length with the `getLength` method, - it is handy only if you want to use relative percent values for `strokeDasharray`/`strokeDashoffset` properties.

There is different ways you can find out how long your custom shape is:

## JavaScript
If your custom shape only consist of path elements, you could calculate each path's length with the SVGPathElement method  `getTotalLength()` ([read more about SVGPathElement on MDN](https://developer.mozilla.org/en-US/docs/Web/API/SVGPathElement)).

``` html
<svg width="100" height="100" xmlns="http://www.w3.org/2000/svg">
  <path id="rect" d="M0 0 H 100 V 100 H 0 L 0 0"/>
</svg
```

``` javascript
console.log(
    document.getElementById( 'rect' )
        .getTotalLength()
);
```

See on CodePen: http://codepen.io/sandstedt/pen/dXmmVN

## Adobe Illustrator
Select the shape and select _Object_ in the _Document Info_ panel.

![Image credit: mark-heaps](https://forums.adobe.com/servlet/JiveServlet/downloadImage/2-8788943-950393/900-824/Screen+Shot+2016-06-02+at+4.45.44+PM.png)
Image credit: [mark-heaps](https://forums.adobe.com/thread/1075271)