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

* void computeImportance(RelSubSet subset)
计算一个subset的重要性，这个数值是属性`subsetImportances`查找表里的数值

* getImportance(RelSubSet subset)
这里除了利用`subsetImportances`查找表里计算好的值，还会利用从属与同一个set内不同traits的subset的值，以提高重要性数值，鼓励有traits的

* VolcanoRuleMatch popMatch(VolcanoPlannerPhase phase)
找出属于这个phase的matchList中，重要性最高的`VolcanoRuleMatch`,并移出list，供planner的findBestExp()使用，触发执行这个match,这其中list里的重要性最高的match，牵涉到对`VolcanoRuleMatch`的重要性的数值的计算与比较。


---

内部类`PhaseMatchList`

