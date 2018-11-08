如果希望在引擎中实现自定义的着色效果, 需要书写自定义 Effect.<br>
这包括两部分的内容, 一个 JSON 格式的 Effect 文件, 和相关的 GLSL 语法的 shader 文件.<br>
这两部分内容上相互补充, 缺一不可, 共同描述了一个完整的渲染流程.

## Effect
Effect 是规定一个模型按照怎样的流程进行渲染的控制文件, 大抵相当于 Unity CG 文件中, 除 `CGPROGRAM` 部分外的其他内容的集合.<br>
这些信息以 JSON 格式存储, 可以较为轻松直观地书写与阅读.

以 `builtin-effect-unlit` 为例, 这个 JSON 文件的内容大致是这样:
```js
{
  "techniques": [
    {
      "stages": ["opaque"], // opaque, transparent, ui, shadowcast
      "passes": [
       {
         "program": "unlit", // shader file name
         "cullMode": "back",
         "depthTest": true,
         "depthWrite": true
       }
      ],
      "layer": 0 // default 0
    }
  ],

  "properties": {
    "color": {
      "name": "Diffuse Color",
      "type": "color4",
      "value": [1, 1, 1, 1]
    },
    "mainTiling": {
      "value": [1, 1]
    },
    "mainOffset": {},
    "mainTexture": {}
  }
}
```
### 关于 Techniques
techniques 控制着每遍渲染过程中的 GL 管线状态, 使用的 shader, 以及这个 technique 的优先级.<br>
目前的渲染顺序是 逐 view -> 逐 stage, 在每个 stage 中对所有要渲染的物体的 technique 排序, 排序算法是:

* layer 大的优先
* 如果 layer 相同, pass 数量多的优先
* 如果 pass 数也相同, 取第一个 pass 使用的 shader 的 key 排序 (key 的生成参考 [program-lib](https://github.com/cocos-creator/engine/blob/3d/cocos/renderer/core/program-lib.js))

### Pass 中可配置的 GL 参数及默认值
见 [完整列表](https://github.com/cocos-creator/3d-tasks/wiki/Effect-Pass-GL-Parameter-List).

### 关于 Properties
properties 存储着这个 Effect 在 Inspector 面板上需要显示出来的, 可供直接配置的 uniform 属性.<br>
这个列表可以是所有用到的 shader 中出现的 uniform 的一个子集, 未指定的 uniform 和 define 将由引擎在运行时[根据数据类型给予默认初值](https://github.com/cocos-creator/3d-tasks/wiki/Shader-Uniform-Default-Value).<br>
同样地, 参数与引擎默认行为相符的字段可以省掉. 如在上面的 unlit 示例中, `type` 和 `value` 字段在合适的地方都被省略掉了.<sup>[1](#footnote-1)</sup><br>

引擎会自动从 shader 中读取 uniform 的类型等相关信息. <br>
但由于 GLSL 中没有 `color` 类型, 所有的 `color` 类 uniform 需要在 property 中显式指定它的类型,(或在 shader 中加一些特殊标签, 见下一节) 才可以在运行时 `setProperty` 传入 `cc.color` 类型数据来设置.

## Shader 文件
Shader 文件在语法上是标准 GLSL 1.0 语法的一个超集, 在引擎读取 Shader 文件时有相应的预处理流程. 当然如果没有用到这部分扩展语法的话, 那么它就是完全能够直接被 GLSL 编译器编译通过的.

这一节会介绍所有的扩展语法, 其中超出 GLSL 标准语法的功能部分标有*号.<br>
更多实际使用示例, 可参考 [builtin shader 目录](https://github.com/cocos-creator/engine/tree/3d/cocos/renderer/shaders/templates).

顶点着色器和片段着色器对应的扩展名分别是 `vert` 和 `frag`, 还是以 `unlit` 为例, 这是一个相对非常简单的 shader:

```glsl
// unlit.vert

attribute vec3 a_position;

uniform mat4 model;
uniform mat4 viewProj;

#if USE_TEXTURE
  attribute vec2 a_uv0;
  uniform vec2 mainTiling;
  uniform vec2 mainOffset;
  varying vec2 uv0;
#endif

#if USE_SKINNING
  #include <skinning.vert>
#endif

void main () {
  vec4 pos = vec4(a_position, 1);

  #if USE_SKINNING
    pos = skinMatrix() * pos;
  #endif

  pos = viewProj * model * pos;

  #if USE_TEXTURE
    uv0 = a_uv0 * mainTiling + mainOffset;
  #endif

  gl_Position = pos;
}
```

```glsl
// unlit.frag

#if USE_TEXTURE
  uniform sampler2D mainTexture;
  varying vec2 uv0;
#endif

#if USE_COLOR
  uniform vec4 color;
#endif

void main () {
  vec4 o = vec4(1, 1, 1, 1);

  #if USE_TEXTURE
    o *= texture2D(mainTexture, uv0);
  #endif

  #if USE_COLOR
    o *= color;
  #endif

  gl_FragColor = o;
}
```
可以看出在标准 GLSL 语法上, 引入了一些相对非常自然的 C 风格语法扩展:

### include 机制*
这里引入了类似 c 的头文件 include 机制, 可供引用的 builtin 头文件都在引擎的 [chunks 目录](https://github.com/cocos-creator/engine/tree/3d/cocos/renderer/shaders/chunks)下, 主要包括一些常用的工具函数, 和标准光照模型等.

### define 预处理*
Effect 系统的设计倾向于在游戏项目运行时可以方便地利用 shader 中的各类预处理宏, 而减少 runtime branching.<br>
引擎会在资源读取时收集所有在 shader 中出现的 defines, 然后在运行时动态地将需要的声明加入 shader 内容.<br>
所以要使用这些预处理宏, 只需要如上面的例子中一样, 在 shader 中直接进行逻辑判断即可.<br>
所有的 define 都会被序列化到 inspector 上, 供用户调整.

### uniform tag
对单独某个 uniform 可以进行标记, 功能与在 effect 文件的 properties 中声明作用完全一致. 只需要在 uniform 声明前加一行, 如:
```glsl
#pragma #property #color #default(1, 1, 1, 1) #name(Diffuse Color)
uniform vec4 diffuse;
```
这表示 `diffuse` 将会被序列化到Inspector, 并且类型为 color, 默认值为 [1, 1, 1, 1], 显示名称为"Diffuse Color".<br>
注意如果 shader 和 Effect 文件中的声明出现了冲突, (如 default 不一致), 默认以 Effect 文件为准.

### numeric define tag
对数字类型的 define, 可以这样规定它的取值范围: (这个范围在满足需求情况下越小越好, 因为和 program key 相关)
```glsl
#pragma range(0, 4) NUM_POINT_LIGHTS
```

### unroll loops*
可以通过宏定义控制一个可变长度的 loop, 它会在运行时被展开成一个序列, 如:
```glsl
#pragma for id in range(0, NUM_DIR_LIGHTS)
  Lo += eval(dir_light{id}, N, V);
#pragma endFor
```
在运行时根据宏 `NUM_DIR_LIGHTS` 的具体值(如2), 会被展为:
```glsl
  Lo += eval(dir_light0, N, V);
  Lo += eval(dir_light1, N, V);
```

### define code segments*
也可以通过宏直接定义代码片段, 并可多层嵌套, 如:
```glsl
#define DECL_CURVE_STRUCT(name) \
  uniform int u_##name##_curveMode;
#define DECL_CURVE_STRUCT_INT(name) \
  DECL_CURVE_STRUCT(name) \
  uniform float u_##name##_minIntegral[MAX_KEY_NUM - 1];

DECL_CURVE_STRUCT_INT(velocity_pos_x)
```
这样最后一行会被展开变成:
```glsl
  uniform int u_velocity_pos_x_curveMode;
  uniform float u_velocity_pos_x_minIntegral[MAX_KEY_NUM - 1];
```

---
<a name="footnote-1">[1]</a> 在引擎实际的 builtin effect 文件中, 所有的 property 字段都没有被省略, 这只是为了起更好的参考作用.<br>