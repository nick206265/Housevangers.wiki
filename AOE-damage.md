как увеличить размер спецэффекта и размер кратера от взрыва я вроде бы нашёл (но нужно проверять), а с получением урона по области - сложнее
для мехоса, насколько я успел понять, события черпаются из некоторой глобальной очереди событий, вроде того

void VangerUnit::Touch(GeneralObject* p)
`{`
  `if(p->ID == ID_VANGER && (!NetworkON || (Status & SOBJ_ACTIVE))){`
    `PUT_GLOBAL_EVENT(AI_EVENT_COLLISION,ID_VANGER,p,this);`
    `if(BeebonationFlag){`
      `Energy = 0;`
      `Armor = 0;`
      `ExternalDraw = 0;`
    `};`
  `};`
`};`

вероятно, где-то там и обсчёт попаданий в АОЕ, но это неточно