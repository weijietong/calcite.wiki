`AbstractRelNode`定义了如下属性：

*  `protected String digest;` 一个文本用于唯一的标识一个`RelNode`
*  ` protected RelTraitSet traitSet;` 此`RelNode`归属的trait set.
* ` protected RelDataType rowType;` 标识此RelNode的类型
* ` private String desc;` toString方法的输出其构成由id 和digest 构成
* `  protected int id;` 每个RelNode实例都会唯一的分配的id,自增的
* ` private final RelOptCluster cluster;` 归属的cluster


---

### `RelNode`,`RelSubSet`,`RelSet` 定义

每个RelNode都有一个`TraitSet`来标示这个RelNode的属性集合，`RelSubSet` 是一个特殊的`RelNode`，同样有一个`TraitSet`属性集合，`RelSet`表示`RelNode`集合，也同样是`RelSubSet`的集合。 

### VolcanoPlanner中 RelNode RelSubSet RelSet 三者间关系
在`VolcanoPlanner`中，一个`RelNode`一定归属于一个`RelSubSet`，一个`RelSubSet`也一定归属于一个`RelSet`, 在一个`RelSet`中，通过`TraitSet`来区分不同的`RelSubSet`

### RelNode 描述符

RelNode描述符，通常如下：rel#0:NoneLeafRel.NONE(label=a) ,代码如下：
```
  public String recomputeDigest() {
    String tempDigest = computeDigest();
    assert tempDigest != null : "post: return != null";
    String prefix = "rel#" + id + ":";
    // Substring uses the same underlying array of chars, so saves a bit
    // of memory.
    this.desc = prefix + tempDigest;
    this.digest = this.desc.substring(prefix.length());
    return this.digest;
  }

```
对于`RelNode`的computeDigest() 的构成：`RelNode`的class name + RelTrait的toString名+用户继承扩展RelNode时自定义的属性名，属性值的kv对

对于`RelSubSet`的computeDigest()
``  
@Override protected String computeDigest() {
    StringBuilder digest = new StringBuilder("Subset#");
    digest.append(set.id);
    for (RelTrait trait : traitSet) {
      digest.append('.').append(trait);
    }
    return digest.toString();
  }`

```


