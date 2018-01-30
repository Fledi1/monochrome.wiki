Applies the contrast algorithm
```glsl
void lightnessContrast(inout vec4 var, float value){
  var.z = (( (259.0 * (value + 255.0))/(255.0 * (259.0 - value))) * ((var.z*255.0) - 128.0) + 128.0)/255.0;
}
```
to the Lightness Component of the HSL color space.