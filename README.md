# Gift-unboxing

in this project i going to explane how u can use easly GIft unboxing in the java script 

# Deploy: 
https://magamed-scratch-card.netlify.app/

## Fade and remove are separate cover states

The scratch cover has two states in [main.css](main.css): `.clear` sets opacity to zero with a 0.4 s transition, while `.hidden` sets `display: none`. If adapting the reveal, keep the transparent transition first and remove the cover after it finishes; hiding immediately skips the fade. A fully transparent cover can still intercept input until hidden.
