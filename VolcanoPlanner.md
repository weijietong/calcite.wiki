## 属性
* private final IdentityHashMap<RelNode, RelSubset> mapRel2Subset = new IdentityHashMap<>(); `RelNode` 到归属的`RelSubSet`的对应关系
* 


## RelSubset register(RelNode rel,   RelNode equivRel) 
```
  public RelSubset register(
      RelNode rel,
      RelNode equivRel) {
    assert !isRegistered(rel) : "pre: isRegistered(rel)";
    final RelSet set;
    if (equivRel == null) {
      set = null;
    } else {
      assert RelOptUtil.equal(
          "rel rowtype",
          rel.getRowType(),
          "equivRel rowtype",
          equivRel.getRowType(),
          Litmus.THROW);
      set = getSet(equivRel);
    }
    final RelSubset subset = registerImpl(rel, set);

    if (LOGGER.isDebugEnabled()) {
      validate();
    }

    return subset;
  }
```
所有的`RelNode`都经过此方法注册到该`VolcanoPlanner`

## ensureRegistered()
```
  public RelSubset ensureRegistered(RelNode rel, RelNode equivRel) {
    final RelSubset subset = getSubset(rel);
    if (subset != null) {
      if (equivRel != null) {
        final RelSubset equivSubset = getSubset(equivRel);
        if (subset.set != equivSubset.set) {
          merge(equivSubset.set, subset.set);
        }
      }
      return subset;
    } else {
      return register(rel, equivRel);
    }
  }
```
##  private RelSubset registerImpl(RelNode rel,      RelSet set)
```
 /**
   * Registers a new expression <code>exp</code> and queues up rule matches.
   * If <code>set</code> is not null, makes the expression part of that
   * equivalence set. If an identical expression is already registered, we
   * don't need to register this one and nor should we queue up rule matches.
   *
   * @param rel relational expression to register. Must be either a
   *         {@link RelSubset}, or an unregistered {@link RelNode}
   * @param set set that rel belongs to, or <code>null</code>
   * @return the equivalence-set
   */
  private RelSubset registerImpl(
      RelNode rel,
      RelSet set)
```
注册一个`RelNode`到`VolcanoPlanner`的真正实现，参数set 为这个`RelNode`归属的RelSet，如果set为null，则为这个RelNode创建对应的`RelSubSet`及对应的`RelSet`
