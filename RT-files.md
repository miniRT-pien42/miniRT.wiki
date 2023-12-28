## error

* error_01_empty.rt
* error_02_only_newline.rt
* error_03_wrong_type.rt
* error_04_only_ac.rt
* error_05_only_ac_with_newline.rt
* error_07_not_unique_acl.rt
* error_08_wrong_block_size_more_L.rt
* error_09_wrong_block_size_less_L.rt
* error_10_wrong_value_count_1_L.rt
* error_11_wrong_value_count_2_L.rt
* error_12_wrong_value_count_3_L.rt

### convert_to_uint8_in_range()
(error_13 ~ error_17)

### convert_to_double_in_range()
(error_18 ~ error_19)

## Sphere
* 外側が見える（横sphere_outer1.rt, 上sphere_outer2.rt, 下sphere_outer3.rt）
* 内側が見える（横sphere_inner1.rt, 上sphere_inner2.rt, 下sphere_inner3.rt）
* lightとcameraがsphere内外に分かれる（sphere_opposit1.rt, sphere_opposit2.rt）
* Sphere壁とカメラが同じ位置（外側を見る sphere_same_pos_camera_outer.rt）
* Sphere壁とカメラが同じ位置（内側を見る sphere_same_pos_camera_inner.rt）
* Sphere壁とlightが同じ位置（外側から見る sphere_same_pos_light_outer.rt）
* Sphere壁とlightが同じ位置（内側から見る sphere_same_pos_light_inner.rt）

## Cylinder
* 外側が見える（cylinder_outer1.rt）
* 内側が見える（cylinder_inner1.rt）
* lightとcameraがCylinder内外に分かれる（cylinder_opposit_inner.rt, cylinder_opposit_outer.rt）
* Cylinder壁とカメラが同じ位置（外側を見る cylinder_same_pos_camera_outer.rt）
* Cylinder壁とカメラが同じ位置（内側を見る cylinder_same_pos_camera_inner.rt）
* Cylinder壁とlightが同じ位置（外側から見る cylinder_same_pos_light_outer.rt）
* Cylinder壁とlightが同じ位置（内側から見る cylinder_same_pos_light_inner.rt）
* Cylinder内部を外側から照らす位置にlightがある（cylinder_inside_illuminate_inner.rt, cylinder_inside_illuminate_outer.rt）
* Cylinder内部を外側から照らせない角度にlightがある（cylinder_inside_not_illuminate_inner.rt, `cylinder_inside_not_illuminate_outer.rt）
* Cylinder内部に自身の影が落ちる（cylinder_inside_self_shadow.rt）
* Cylinder内部のlightが他のobjectを照らす（cylinder_illuminate_other.rt）

## Plane
* lightとcameraがPlaneが隔てない（plane1.rt, plane1r.rt）
* lightとcameraをPlaneが隔てる（plane2.rt, plane2r.rt）
* Planeとカメラが同じ位置（法線方向plane3a.rt, plane3b.rt, 法線と垂直plane3c.rt）
* Planeとlightが同じ位置（plane4.rt, plane4r.rt）

## Camera
* XY平面に水平で45°ごと1周（camera_horizontal_${num}deg.rt）
* 真上（camera_up.rt）
* 真下（camera_down.rt）

## 複数オブジェクト組み合わせ
* cylinder_x1.rt〜cylinder_x3.rt
* test_01.rt
* test_02_2_cylinders.rt
* pdf.rt(subject記載のRT例を調整したもの)