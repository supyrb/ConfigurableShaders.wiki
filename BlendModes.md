When taking about blending there is always a mode for the `Source` and `Destination` pixel. `Source` is the data from the shader, `Destination` is the value in the color buffer (the data that is already written in the image).  

## Input
Source | Destination
--- | ---
![Source Texture](./images/BlendingExamples/Source.png) | ![Destination Texture](./images/BlendingExamples/Destination.png)  

## Most common Blend Modes

[Normal](#normal) | [Premultiplied](#premultipliedalpha) | [Additive](#additive)
--- | --- | ---
![Destination Texture](./images/BlendingExamples/00_NormalBlending.png) | ![Destination Texture](./images/BlendingExamples/01_PremultipliedAlphaBlending.png) | ![Destination Texture](./images/BlendingExamples/02_AdditiveBlending.png)

[SoftAdditive](#softadditive) | [Multiplicative](#multiplicative) | [2xMultiplicative](#2xmultiplicative)
--- | --- | ---
![Destination Texture](./images/BlendingExamples/03_SoftAdditiveBlending.png) | ![Destination Texture](./images/BlendingExamples/04_MultiplicativeBlending.png) | ![Destination Texture](./images/BlendingExamples/05_2xMultiplicativeBlending.png)

### Normal
`SrcAlpha OneMinusSrcAlpha`
![Destination Texture](./images/BlendingExamples/00_NormalBlending.png)

### PremultipliedAlpha
`One OneMinusSrcAlpha`
![Destination Texture](./images/BlendingExamples/01_PremultipliedAlphaBlending.png)

### Additive
`One One`
![Destination Texture](./images/BlendingExamples/02_AdditiveBlending.png)

### SoftAdditive
`OneMinusDistColor One`
![Destination Texture](./images/BlendingExamples/03_SoftAdditiveBlending.png)

### Multiplicative
`DistColor Zero`
![Destination Texture](./images/BlendingExamples/04_MultiplicativeBlending.png)

### 2xMultiplicative
`DistColor SrcColor`
![Destination Texture](./images/BlendingExamples/05_2xMultiplicativeBlending.png)

## Further Links
* [Blending](./Blending)
* [Unity Thread](https://forum.unity.com/threads/ui-shader-stencil-and-additive.452294/#post-3885904)
* [Shader Cheatsheet](https://github.com/nothke/UnityShaderCheatsheet/blob/master/ShaderCheatsheet.shader)