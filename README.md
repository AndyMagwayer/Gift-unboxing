# Gift-unboxing

in this project i going to explane how u can use easly GIft unboxing in the java script 

# Deploy: 
https://magamed-scratch-card.netlify.app/

## Inspect the hidden canvas hit area

[main.css](main.css) gives `.scratch-card-canvas` z-index 2 and makes its `.hidden` state transparent using opacity alone. Transparency does not remove a box from pointer hit-testing. If introducing buttons beneath a completed card in an adaptation, test that the overlay no longer catches a click after reveal; set a deliberate non-interactive terminal state. The external reveal code was not tested.
