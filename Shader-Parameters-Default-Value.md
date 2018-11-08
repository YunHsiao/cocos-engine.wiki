
|Type|Default Value|
|:--:|:--:|
|int|0|
|ivec2|[0, 0]|
|ivec3|[0, 0, 0]|
|ivec4|[0, 0, 0]|
|float|0|
|vec2|[0, 0]|
|vec3|[0, 0, 0]|
|vec4|[0, 0, 0]|
|color3|[0, 0, 0]|
|color4|[0, 0, 0, 1]|
|mat2|[1, 0, 0, 1]|
|mat3|[1, 0, 0, 0, 1, 0, 0, 0, 1]|
|mat4|[1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1]|
|sampler2D|null (运行时会默认置为灰黑2x2贴图)|
|samplerCube|null (运行时会默认置为6张灰黑2x2拼接起来的立方体贴图)|

对于 defines:<br>
boolean 类型默认值为 false<br>
number 类型默认值为 0, 默认取值范围 [0, 4].