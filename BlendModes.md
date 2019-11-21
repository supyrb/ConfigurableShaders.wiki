When taking about blending there is always a mode for the `Source` and `Destination` pixel. `Source` is the data from the shader, `Destination` is the value in the color buffer (the data that is already written in the image).

## Input
Source1 | Source2 | Destination
--- | --- | ---
![Source1 Texture](./images/BlendingExamples/Source1.png) | ![Source2 Texture](./images/BlendingExamples/Source2.png) | ![Destination Texture](./images/BlendingExamples/Destination.png)

## Common Blend Modes

[Normal](#normal) | [Premultiplied](#premultipliedalpha) | [Additive](#additive)
--- | --- | ---
![Resulting Texture](./images/BlendingExamples/00_NormalBlending.png) | ![Resulting Texture](./images/BlendingExamples/01_PremultipliedAlphaBlending.png) | ![Resulting Texture](./images/BlendingExamples/02_AdditiveBlending.png)

[SoftAdditive](#softadditive) | [Multiply](#multiply) | [2xMultiply](#2xmultiply)
--- | --- | ---
![Resulting Texture](./images/BlendingExamples/03_SoftAdditiveBlending.png) | ![Resulting Texture](./images/BlendingExamples/04_MultiplyBlending.png) | ![Resulting Texture](./images/BlendingExamples/05_2xMultiplyBlending.png)

[HighContrast](#highcontrast) | [InvertColors](#invertcolors) | [Colorize](#colorize)
--- | --- | ---
![Resulting Texture](./images/BlendingExamples/06_HighContrastBlending.png) | ![Resulting Texture](./images/BlendingExamples/07_InvertColors.png) | ![Resulting Texture](./images/BlendingExamples/08_Colorize.png)

[Colorize2](#colorize2) | [Empty](#) | [Empty](#)
--- | --- | ---
![Resulting Texture](./images/BlendingExamples/09_Colorize2.png) | ![Empty Slot](./images/BlendingExamples/Source2.png) | ![Empty Slot](./images/BlendingExamples/Source2.png)

### Normal
`SrcAlpha OneMinusSrcAlpha` - Using Source1
![Resulting Texture](./images/BlendingExamples/00_NormalBlending.png)

### PremultipliedAlpha
`One OneMinusSrcAlpha` - Using Source1
![Resulting Texture](./images/BlendingExamples/01_PremultipliedAlphaBlending.png)

### Additive
`SrcAlpha One` - Using Source1
![Resulting Texture](./images/BlendingExamples/02_AdditiveBlending.png)

### SoftAdditive
`OneMinusDstColor One` - Using Source1
![Resulting Texture](./images/BlendingExamples/03_SoftAdditiveBlending.png)

### Multiply
`DstColor Zero` - Using Source1
![Resulting Texture](./images/BlendingExamples/04_MultiplyBlending.png)

### 2xMultiply
`DstColor SrcColor` - Using Source1
![Resulting Texture](./images/BlendingExamples/05_2xMultiplyBlending.png)

### HighContrast
`DstColor DstColor` - Using Source2, control brightness through Image(script) color
![Resulting Texture](./images/BlendingExamples/06_HighContrastBlending.png)

### InvertColors
`OneMinusDstColor Zero` - Using Source2
![Resulting Texture](./images/BlendingExamples/07_InvertColors.png)

### Colorize
`DstColor Zero` - Using Source2, control color through Image(script) color
![Resulting Texture](./images/BlendingExamples/08_Colorize.png)

### Colorize2
`OneMinusDstColor One` - Using Source2, control color through Image(script) color
> Use `Alpha controls Brightness` to blend the effect through the alpha value
![Resulting Texture](./images/BlendingExamples/09_Colorize2.png)

## Further Links
* [Blending](./Blending)
* [Unity Thread](https://forum.unity.com/threads/ui-shader-stencil-and-additive.452294/#post-3885904)
* [Shader Cheatsheet](https://github.com/nothke/UnityShaderCheatsheet/blob/master/ShaderCheatsheet.shader)