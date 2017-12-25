几个相关的类`RelNode`,`RelSubSet`,`RelSet`


每个RelNode都有一个`TraitSet`来标示这个RelNode的属性集合，`RelSubSet` 是一个特殊的`RelNode`，同样有一个`TraitSet`属性集合，`RelSet`表示`RelNode`集合，也同样是`RelSubSet`的集合。 

一个`RelNode`归属于一个`RelSubSet`，在一个`RelSet`中，通过`TraitSet`来区分不同的`RelSubSet`