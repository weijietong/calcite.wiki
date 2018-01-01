`RelOptRuleCall` 表示发生了一个rule匹配的行为，有4个重要子类，3个和volcano planner有关系，分别是：

* `VolcanoRuleCall` 

* `DeferringRuleCall` 
  继承自`VolcanoRuleCall`,表示一个被匹配发生了，但先不执行，推迟执行，这发生在注册`RelNode`到volcano planner时，触发的匹配，把这个匹配行为封装为一个`VolcanoRuleMatch`,注册到volocano planner的`RuleQueue`里，相当于是一个lazy模式
* `VolcanoRuleMatch`
 继承自 `VolcanoRuleCall`，是对一个匹配的封装

另外一个子类，`HepRuleCall`,则和`HepPlanner`有关系



##  关键属性

*  `public final int id;`
   唯一标识
*  `protected final RelOptRuleOperand operand0;`
    匹配该rule的声明中的第一个operand
*  `protected Map<RelNode, List<RelNode>> nodeInputs;`
*  `public final RelOptRule rule;`
    匹配的rule
*  `public final RelNode[] rels;`
    匹配rule的打平的relnodes和rule规则里的operands列表顺序是一一对应的，大小一样
*  `private final RelOptPlanner planner;`
    planner的持有
*  `private final List<RelNode> parents;`
    父的relNodes

---

# VolcanoRuleCall 子类

## 重要属性

* String digest
 rule.toString 和rels的逐个toString构成，唯一标识一个匹配行为


##  void match(RelNode rel) 

该方法是由volcanoPlanner的`classOperands`属性触发了operand对应的rule后，调用次match方法，来进一步验证该rel 是否满足此rule的其他约束条件，该方法进一步调用` private void matchRecurse(int solve) `实现对operands算子的递归匹配，在算子都匹配后，对于`RelOptRule`的如下方法按顺序调用，这些方法也是我们实现rule时，可以覆盖实现的方法
*  public boolean matches(RelOptRuleCall call)
给用户实现的rule一个机会，来进一步验证rule所对应的匹配是否正确，call里的rels 公开属性，见上面的属性说明
*  public abstract void onMatch(RelOptRuleCall call);
在上面的方法肯定的返回一个true后，表示此rule确实匹配了，那么此处，用户可以对rule匹配后，在此处实现自己的处理逻辑及需求



## transformTo