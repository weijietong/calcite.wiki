约定规则

* 如果relNode有多个inputs，比如join，则getInputs()返回的inputs列表，是从左到右的次序，这个约定，在RelOptRule里的operands列表的匹配顺序也是这样的

---

AbstractRelNode`定义了如下属性：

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

``` 
@Override protected String computeDigest() {
    StringBuilder digest = new StringBuilder("Subset#");
    digest.append(set.id);
    for (RelTrait trait : traitSet) {
      digest.append('.').append(trait);
    }
    return digest.toString();
  }
```
----
----

# RelSet

## 重要属性
*  `final List<RelSubset> subsets = new ArrayList<>();` 此set中包含的有着不同`RelTraitSet`的subset集合
*   `RelNode rel;`
最近add进来的`RelNode`的引用
*   `final List<AbstractConverter> abstractConverters = new ArrayList<>();`
等待转换的AbstractConverter，转换完成后删除，主要处理逻辑为`VolcanoPlanner`的`checkForSatisfiedConverters`方法


## 重要方法

* RelSubset getOrCreateSubset( RelOptCluster cluster,      RelTraitSet traits)

构建或返回一个RelSubSet ,构造一个新的`RelSubSet`的时候，会对新加入的`RelSubtSet`借助下面的方法，尝试包装成`AbstractConverter`（一个特殊的RelNode,实现Converter接口），并注册到planner中

*   private void addAbstractConverters(VolcanoPlanner planner, RelOptCluster cluster, RelSubset subset, boolean subsetToOthers)

RelSubSet的`getConvention`获得的Convention的`boolean useAbstractConvertersForConversion()`方法的具体实现决定是否使用`AbstractConverter`来实现conversion;如果允许且一个subset和其他的subset的不同的trait有相同的`TraitDef`则添加`AbstractConverter`，

trait的比较是对象引用的比较，判断是不是同一个对象，TraitDef的比较也是对象引用的比较，用于比较是不是同一个traitDef




---
---

# RelSubSet
表示具有相同`RelTraitSet`的一组等值`RelNode`的结合，为了节省空间，这里不直接再持有一份`RelNode`集合，而是间接通过`RelSet`来持有

## 重要属性

* `RelOptCost bestCost;` 最优的最小的cost
*  `RelNode best;`  最优cost对应的node


重要方法
---
## 构造函数
初始化的时候就会调用`computeBestCost`

## computeBestCost(RelOptPlanner planner)
```
  /**
   * Computes the best {@link RelNode} in this subset.
   *
   * <p>Only necessary when a subset is created in a set that has subsets that
   * subsume it. Rationale:</p>
   *
   * <ol>
   * <li>If the are no subsuming subsets, the subset is initially empty.</li>
   * <li>After creation, {@code best} and {@code bestCost} are maintained
   *    incrementally by {@link #propagateCostImprovements0} and
   *    {@link RelSet#mergeWith(VolcanoPlanner, RelSet)}.</li>
   * </ol>
   */
  private void computeBestCost(RelOptPlanner planner) {
    bestCost = planner.getCostFactory().makeInfiniteCost();
    final RelMetadataQuery mq = getCluster().getMetadataQuery();
    for (RelNode rel : getRels()) {
      final RelOptCost cost = planner.getCost(rel, mq);
      if (cost.isLt(bestCost)) {
        bestCost = cost;
        best = rel;
      }
    }
  }
```
##


