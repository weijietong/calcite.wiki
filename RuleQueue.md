## 重要属性
*  final Map<RelSubset, Double> subsetImportances = new HashMap<>(); 
每个subset的importance值，planner的root subtset 的importance值是1.0，其他情况，值为该subset的所有父subset的importance值的最大值，不同于每个RelNode只会有一个parent,每个RelSubSet可能会有多个parent,
*  final Map<VolcanoPlannerPhase, PhaseMatchList> matchListMap = new EnumMap<>(VolcanoPlannerPhase.class);
每个阶段到对应阶段的`VolcanoRuleMatch`列表的映射关系，在`DeferringRuleCall`覆盖实现的onMatch方法中，会`VolcanoRuleMatch`，通过ruleQueue的`addMatch`方法加入到这里来
* private final Map<VolcanoPlannerPhase, Set<String>> phaseRuleMapping;
阶段到其阶段内匹配的rule的名字的集合的映射关系

## 重要方法

* 构造函数

这里初始化了`matchListMap`及`phaseRuleMapping`属性，这里间接使得`VolcanoPlanner`声明的`VolcanPlannerPhase`枚举里的四种枚举，只有`OPTIMIZE`阶段在`VolcanoPlanner`中是有有效的，其他都是无效的，用不着的


---

内部类`PhaseMatchList`

