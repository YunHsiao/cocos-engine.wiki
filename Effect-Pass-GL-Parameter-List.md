默认值为加粗项, 并可在Effect文件中直接省略.

|Name|Options|
|:--:|:--:|
|cullMode|front, **back**, none|
|depthTest|true, **false**|
|depthWrite|true, **false**|
|depthFunc|never, **less**, equal, lequal, greater, notEqual, gequal, always|
|blend|true, **false**|
|blendEq|**add**, subtract, reverseSubtract|
|blendSrc|**srcAlpha**, oneMinusSrcAlpha, dstAlpha, oneMinusDstAlpha, constColor, oneMinusConstColor, constAlpha, oneMinusConstAlpha, srcAlphaSaturate|
|blendDst|srcAlpha, **oneMinusSrcAlpha**, dstAlpha, oneMinusDstAlpha, constColor, oneMinusConstColor, constAlpha, oneMinusConstAlpha, srcAlphaSaturate|
|blendAlphaEq|**add**, subtract, reverseSubtract|
|blendSrcAlpha|**srcAlpha**, oneMinusSrcAlpha, dstAlpha, oneMinusDstAlpha, constColor, oneMinusConstColor, constAlpha, oneMinusConstAlpha, srcAlphaSaturate|
|blendDstAlpha|srcAlpha, **oneMinusSrcAlpha**, dstAlpha, oneMinusDstAlpha, constColor, oneMinusConstColor, constAlpha, oneMinusConstAlpha, srcAlphaSaturate|
|blendColor|**4294967295** (as a number) or **0xffffffff** (as a string) or **[1, 1, 1, 1]**|
|stencilTest|true, **false**|
|stencilFuncFront|never, less, equal, lequal, greater, notEqual, gequal, **always**|
|stencilRefFront|**0**|
|stencilMaskFront|**255** (as a number) or **0xff** (as a string)|
|stencilFailOpFront|**keep**, zero, replace, incr, incr_wrap, decr, decr_wrap, invert|
|stencilZFailOpFront|**keep**, zero, replace, incr, incr_wrap, decr, decr_wrap, invert|
|stencilZPassOpFront|**keep**, zero, replace, incr, incr_wrap, decr, decr_wrap, invert|
|stencilWriteMaskFront|**255** (as a number) or **0xff** (as a string)|
|stencilFuncBack|never, less, equal, lequal, greater, notEqual, gequal, **always**|
|stencilRefBack|**0**|
|stencilMaskBack|**255** (as a number) or **0xff** (as a string)|
|stencilFailOpBack|**keep**, zero, replace, incr, incr_wrap, decr, decr_wrap, invert|
|stencilZFailOpBack|**keep**, zero, replace, incr, incr_wrap, decr, decr_wrap, invert|
|stencilZPassOpBack|**keep**, zero, replace, incr, incr_wrap, decr, decr_wrap, invert|
|stencilWriteMaskBack|**255** (as a number) or **0xff** (as a string)|