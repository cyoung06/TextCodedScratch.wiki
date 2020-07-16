# Pen Module

Pen module contains blocks defined in Pen extension

Pen module can be imported via 

```
Require "Pen";
```

## Defined Functions

`Pen::changePenHSVTransparency(value: Text)` : Set Transparency of Pen

`Pen::changePenAttribute(attribute: Text, value: Text)` : Change attribute of Pen - recommended to use changePenHSV(attribute) functions

`Pen::setPenHSVTransparency(value: Text)` : set Transparency of Pen

`Pen::setSize(size: Text)` : set Size of pen

`Pen::setColorRGB(color: Text)` : set RGB Color of pen. input can be number / hex string followed by "#"

`Pen::stamp()` : stamp current costume

`Pen::eraseAll()` : erase all pen drawings

`Pen::startDrawing()` : start drawing

`Pen::stopDrawing()` : stop drawing

`Pen::changeSize(size: Text)` : add `size` to Size of pen

`Pen::changePenHSVColor(value: Text)` : change HSV color of pen

`Pen::setPenAttribute(attribute: Text, value: Text)` :  set Attribute of pen to value  - Recommended to use changePenHSV series functions

`Pen::setPenHSVSaturation(value: Text)` : set HSV saturation of pen

`Pen::setPenHSVBrightness(value: Text)` : set HSV brightness of pen

`Pen::setPenHSVColor(value: Text)` : set HSV color of pen

`Pen::changePenHSVSaturation(value: Text)` : change HSV saturation of pen by

`Pen::changePenHSVBrightness(value: Text)` : change HSV brightness of pen by

## Defined Events

N/A