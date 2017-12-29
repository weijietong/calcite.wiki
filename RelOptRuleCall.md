##  关键属性

*  `public final int id;`
   唯一标识
*  `protected final RelOptRuleOperand operand0;`
    匹配该rule的声明中的第一个operand
*  `protected Map<RelNode, List<RelNode>> nodeInputs;`
*  `public final RelOptRule rule;`
    匹配的rule
*  `public final RelNode[] rels;`
    匹配rule的打平的relnodes
*  `private final RelOptPlanner planner;`
    planner的持有
*  `private final List<RelNode> parents;`
    父的relNodes

## transformTo