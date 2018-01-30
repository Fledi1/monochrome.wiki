Applies the contrast algorithm
```glsl
void regularContrast(inout float var, float value){
  var = (( (259.0 * (value + 255.0))/(255.0 * (259.0 - value))) * ((var*255.0) - 128.0) + 128.0)/255.0;
}
```
to the R, G and B Components.