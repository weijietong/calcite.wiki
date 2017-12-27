`RelOptRule`表示一种Rule，Rule 的构成从其构造函数可以看出：
```
  /**
   * Creates a rule with an explicit description.
   *
   * @param operand     root operand, must not be null
   * @param description Description, or null to guess description
   * @param relBuilderFactory Builder for relational expressions
   */
  public RelOptRule(RelOptRuleOperand operand,
      RelBuilderFactory relBuilderFactory, String description) {
    this.operand = Preconditions.checkNotNull(operand);
    this.relBuilderFactory = Preconditions.checkNotNull(relBuilderFactory);
    if (description == null) {
      description = guessDescription(getClass().getName());
    }
    if (!description.matches("[A-Za-z][-A-Za-z0-9_.():]*")) {
      throw new RuntimeException("Rule description '" + description
          + "' is not valid");
    }
    this.description = description;
    this.operands = flattenOperands(operand);
    assignSolveOrder();
  }
```
其中`flattenOperands(operand)`方法会将该rule中operand 中指明的首先匹配的`RelOptRuleOperand`与其children `RelOptRuleOperand`打平，并填充`RelOptRuleOperand`之间的父子关系(parent属性)与其归属的当前`RelOptRule`（rule属性）,其所在的层从0开始的位置（ordinalInParent属性）及其所有层中的顺序位置（ordinalInRule属性），这些填充的属性见`RelOptRuleOperand`


关键的组成是`RelOptRuleOperand` 其私有构造函数如下：
```
  /** Private constructor.
   *
   * <p>Do not call from outside package, and do not create a sub-class.
   *
   * <p>The other constructor is deprecated; when it is removed, make fields
   * {@link #parent}, {@link #ordinalInParent} and {@link #solveOrder} final,
   * and add constructor parameters for them. See
   * <a href="https://issues.apache.org/jira/browse/CALCITE-1166">[CALCITE-1166]
   * Disallow sub-classes of RelOptRuleOperand</a>. */
  <R extends RelNode> RelOptRuleOperand(
      Class<R> clazz,
      RelTrait trait,
      Predicate<? super R> predicate,
      RelOptRuleOperandChildPolicy childPolicy,
      ImmutableList<RelOptRuleOperand> children) {
    assert clazz != null;
    switch (childPolicy) {
    case ANY:
      break;
    case LEAF:
      assert children.size() == 0;
      break;
    case UNORDERED:
      assert children.size() == 1;
      break;
    default:
      assert children.size() > 0;
    }
    this.childPolicy = childPolicy;
    this.clazz = Preconditions.checkNotNull(clazz);
    this.trait = trait;
    //noinspection unchecked
    this.predicate = Preconditions.checkNotNull((Predicate) predicate);
    this.children = children;
    for (RelOptRuleOperand child : this.children) {
      assert child.parent == null : "cannot re-use operands";
      child.parent = this;
    }
  }
```
因为是私有构建函数，其对象由`RelOptRule`中提供的static的工具方法`operand`提供实现，从其定义可以看出，operand 描述了一个匹配rule的工作方式：
* 参数` Class<R> clazz` 表示要匹配的`RelNode`的Class定义
* 参数`RelTrait trait` 表示要匹配的`RelTrait` 不指定表示匹配任意trait
* `Predicate<? super R> predicate` 表示匹配的条件，具体的可能形式见guava`Predicates` 提供的`Predicate`的定义
* ` RelOptRuleOperandChildPolicy childPolicy` 表示对clazz的子节点的匹配策略
* ` ImmutableList<RelOptRuleOperand> children` 表示要匹配的子节点的形式
后两个参数在`RelOptRuleOperandChildren`工具类中提供了具体的可能实现，如：
```
  static final RelOptRuleOperandChildren ANY_CHILDREN =
      new RelOptRuleOperandChildren(
          RelOptRuleOperandChildPolicy.ANY,
          ImmutableList.<RelOptRuleOperand>of());
```
## ConverterRule
一种特殊的Rule