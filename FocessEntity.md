# 实体处理
## 开始
使用`FocessEntity`来操作你的实体。

你可以通过一个BukkitAPI的`Entity`实例来获取一个`FocessEntity`实例。

```
Entity entity = ...;
FocessEntity focessEntity = EntityManager.getFocessEntity(entity);
```
## GoalSelector
`FocessEntity`提供了`#getGoalSelector()`方法用以获得`GoalSelector`实例。

```
GoalSelector goalSelector = focessEntity.getGoalSelector();
```

通过`GoalSelector`你可以获取并修改关于实体PathfinderGoal（又称AI）的相关信息。
有关PathfinderGoal和`GoalSelector`的更多详细信息，请前往[Goal操作](https://github.com/MIdCoard/Pathfinder-ASM/wiki/Goal)。