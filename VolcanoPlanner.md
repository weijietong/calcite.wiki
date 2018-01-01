## 关键属性
在阅读代码时要注意区分代码里指定的匹配是`Class`还是具体的对象比如`RelNode`，两者含义是不一样的，同一个`RelNode.class`可以有多个不同的`RelNode`实例对象，`VolcanoPlanner`是严格区分对待这些`RelNode`对象实例的

---
父类的`AbstractRelOptPlanner`：
*   private final Set<Class<? extends RelNode>> classes = new HashSet<>(); 所有的注册到planner的`RelNode`的定义的Class.

---
自己定义的

* private final IdentityHashMap<RelNode, RelSubset> mapRel2Subset = new IdentityHashMap<>(); `RelNode` 到归属的`RelSubSet`的对应关系
* private final List<RelTraitDef> traitDefs = new ArrayList<>(); 当前注册到planner的`RelTraitDef`
* protected final Set<RelOptRule> ruleSet = new HashSet<>(); 当前注册到planner的所有`RelOptRule`
* private final SetMultimap<String, Class> ruleNames = LinkedHashMultimap.create(); `RelOptRule.toString` 得到的ruleName 到`RelOptRule.getClass`的映射，rule的名字要全局唯一对于一个rule的class，这个性质在父类`AbstractRelOptPlanner`中也得到了强调，其属性为`private final Map<String, RelOptRule> mapDescToRule = new HashMap<>();`

* `private final Multimap<Class<? extends RelNode>, RelOptRuleOperand>  classOperands = LinkedListMultimap.create();` 这个属性极为重要，它记录了一个`RelNode`和符合`RelOptRuleOperand`中指明的需要匹配的 **首**`RelNode`的class的`RelOptRuleOperand`的映射关系，这是一个一对多的映射，这个属性是方法`fireRules()`的根基；它表明了一个`RelNode`可能满足的`Rule`的集合，这个集合的构成，在添加rule （addRule）与增加新的`RelNode`时(registerImpl)都会增加这个对应关系; 另外这里的key是class，而不是class对应的对象，是为了减少这个map的大小，真正需要使用的时候，只要拿RelNode的class来获取operand即可

* `  private final IdentityHashMap<RelNode, RelSubset> mapRel2Subset = new IdentityHashMap<>();` 这也是一个重要属性，描述了每个`RelNode`对象一一对应的`RelSubSet`对象，
* ` private final Deque<VolcanoRuleCall> ruleCallStack = new ArrayDeque<>();` 

* ` final Map<RelNode, Provenance> provenanceMap = new HashMap<>();` 记录了一个RelNode的产生来源，如果是`Rule`触发产生的则标记其为`RuleProvenance`,如果不知道出处，则标记为`Rovenance.EMPTY` 也就是`UnknownProvenance`

* `  private final Map<Pair<String, RelDataType>, RelNode> mapDigestToRel = new HashMap<>();` RelNode的digest和它的类型`RelDataType`唯一的标记一个`RelNode`

* `  protected RelSubset root;` 根节点的subset


----
关键方法
----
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

## RelSubSet registerImpl(RelNode rel,RelSet set)
```
    // Now is a good time to ensure that the relational expression
    // implements the interface required by its calling convention.
    final RelTraitSet traits = rel.getTraitSet();
    final Convention convention = traits.getTrait(ConventionTraitDef.INSTANCE);
    assert convention != null;
    if (!convention.getInterface().isInstance(rel)
        && !(rel instanceof Converter)) {
      throw new AssertionError("Relational expression " + rel
          + " has calling-convention " + convention
          + " but does not implement the required interface '"
          + convention.getInterface() + "' of that convention");
    }
```
从这段代码，我们可以知道，每个`RelNode`的`RelTraitSet`也就是`RelTrait`的集合中，都是要有`Convention`这个特殊的`RelTrait`的实现的，用户可以定义一个缺省的`Convention NONE = new Impl("NONE", RelNode.class);` NONE convention到自己的RelTraitSet中，表示不需要进行转换操作； 


##  public RelNode changeTraits(final RelNode rel, RelTraitSet toTraits)
完成对于一个RelNode到目标属性集合`RelTraitSet`的转换


## fireRules(RelNode rel,  boolean deferred)

```
  /**
   * Fires all rules matched by a relational expression.
   *
   * @param rel      Relational expression which has just been created (or maybe
   *                 from the queue)
   * @param deferred If true, each time a rule matches, just add an entry to
   *                 the queue.
   */
  void fireRules(
      RelNode rel,
      boolean deferred) {
    for (RelOptRuleOperand operand : classOperands.get(rel.getClass())) {
      if (operand.matches(rel)) {
        final VolcanoRuleCall ruleCall;
        if (deferred) {
          ruleCall = new DeferringRuleCall(this, operand);
        } else {
          ruleCall = new VolcanoRuleCall(this, operand);
        }
        ruleCall.match(rel);
      }
    }
  }
```
 从实现上可以看到，通过注册rule时构建的`classOperands`获得该rel对应的class的operand,然后初步验证`operand.matches(rel)`该rel是否符合该算子的要求，


## RelOptCost getCost(RelNode rel, RelMetadataQuery mq)

```
  public RelOptCost getCost(RelNode rel, RelMetadataQuery mq) {
    assert rel != null : "pre-condition: rel != null";
    if (rel instanceof RelSubset) {
      return ((RelSubset) rel).bestCost;
    }
    if (rel.getTraitSet().getTrait(ConventionTraitDef.INSTANCE)
        == Convention.NONE) {
      return costFactory.makeInfiniteCost();
    }
    RelOptCost cost = mq.getNonCumulativeCost(rel);
    if (!zeroCost.isLt(cost)) {
      // cost must be positive, so nudge it
      cost = costFactory.makeTinyCost();
    }
    for (RelNode input : rel.getInputs()) {
      cost = cost.plus(getCost(input, mq));
    }
    return cost;
  }
```
该方法累加计算该rel和它的子节点的rel的cost的累加和，关键是`RelMetadataQuery`的 `public RelOptCost getNonCumulativeCost(RelNode rel) `方法，依据元数据提供了每个`RelNode`的cost


## RelSubset addRelToSet(RelNode rel, RelSet set)
 该方法即时将RelNode加入到set中，也是将该rel加入到对应的subset中，subset中加入了新的rel后，意味着等价set中有了新的等价rel，这时候需要重新评估改subset中的最小cost的RelNode，即调用`SubSet`的
`propagateCostImprovements(VolcanoPlanner planner, RelMetadataQuery mq, RelNode rel, Set<RelSubset> activeSet)` 方法，这里是最关键的实现，一个新的等价rel的引入，改变的不仅仅是它所属的subset中的最小cost，还会级联影响该subset的parent节点的cost变化，所以这时候还需要触发把subset的父节点的subset的cost也触发重算一次，这会是级联反应，一直到最顶端的节点的subset,都重算一次，算的方式和上面一样；RelSubSet中的关键代码如下：
```
  void propagateCostImprovements0(VolcanoPlanner planner, RelMetadataQuery mq,
      RelNode rel, Set<RelSubset> activeSet) {
    ++timestamp;

    if (!activeSet.add(this)) {
      // This subset is already in the chain being propagated to. This
      // means that the graph is cyclic, and therefore the cost of this
      // relational expression - not this subset - must be infinite.
      LOGGER.trace("cyclic: {}", this);
      return;
    }
    try {
      final RelOptCost cost = planner.getCost(rel, mq);
      if (cost.isLt(bestCost)) {
        LOGGER.trace("Subset cost improved: subset [{}] cost was {} now {}", this, bestCost, cost);

        bestCost = cost;
        best = rel;

        // Lower cost means lower importance. Other nodes will change
        // too, but we'll get to them later.
        planner.ruleQueue.recompute(this);
        for (RelNode parent : getParents()) {
          final RelSubset parentSubset = planner.getSubset(parent);
          parentSubset.propagateCostImprovements(planner, mq, parent,
              activeSet);
        }
        planner.checkForSatisfiedConverters(set, rel);
      }
    } finally {
      activeSet.remove(this);
    }
  }
```
其中方法的开始地方做了对重复涉及到subset的避免重复计算

## public RelNode findBestExp() 

最重要方法，TODO


