# Gift-unboxing

in this project i going to explane how u can use easly GIft unboxing in the java script 

# Deploy: 
https://magamed-scratch-card.netlify.app/

## Keep the decorative texture independent of the scratch mask

The inline SVG defines `#noise` with `feTurbulence` (`baseFrequency="0.5"`). [main.css](main.css) applies it to the cover's `::after` layer at 0.1 opacity. This is the grain decoration, not the filter on the cover container that removes black scratch pixels. Test texture changes independently: lowering the grain opacity should not require changing the black-pixel mask.
