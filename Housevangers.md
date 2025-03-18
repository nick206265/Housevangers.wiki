# first level

Становится полегче на сложном рельефе - с большим количеством маленьких неровностей

### common.prm:

`strong_ground_collision_threshould:		2000.`

`strong_double_collision_threshould:		2000.`

# second level

Центр масс мехоса -40 -> -400 (-140, например, как будто уже достаточно) - моментальное выранивание при падении набок, перекаты влево-вправо не работают (начинает не хватать импульса), но и не нужны per se

https://github.com/nick206265/Housevangers/pull/1/commits/034bd5a037d0af3e775a8806ff33bdd796419281

z_offset_of_mass_center *= 10 но начинаются проблемы с пружиной ("ложные срабатывания" - отпускается сама почти сразу)
, поэтому

https://github.com/nick206265/Housevangers/pull/1/commits/3cf4e0a21a613658dc5b8cf308402373ecd04741

(это по сути max_jump_power *= 10, но только(!) для игрока (не для ИИ))

