Convention 是一个特殊的`RelTrait`, 用户通过`Convention.Impl`,来实现定义一个Convention的`RelTrait`,这里定义的不同的Convention有不同的名字，但都有一个相同的`RelTraitDef`实例`ConventionTraitDef.INSTANCE`

`VolcanoPlanner` 借助添加`AbstractConverter` 这个特殊的`RelNode` 实现convention的语义，具体代码见`RelSet.addAbstractConverters`