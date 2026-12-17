# Gift-unboxing

in this project i going to explane how u can use easly GIft unboxing in the java script 

# Deploy: 
https://magamed-scratch-card.netlify.app/

## Preserve the SVG mask reference

[`main.css`](main.css) applies the `remove-black` SVG filter by fragment ID, and [`index.html`](index.html) defines that filter inline. When embedding the styles in another page, retain the SVG definition and keep its ID unique, otherwise the canvas can display the wrong areas even when the artwork loads.
