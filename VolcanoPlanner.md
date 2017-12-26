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

