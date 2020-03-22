# Deal with Entity
## Start
Use `FocessEntity` to operate your entities.

You can get a `FocessEntity` instance through an` Entity` instance of BukkitAPI.

`` `
Entity entity = ...;
FocessEntity focessEntity = EntityManager.getFocessEntity (entity);
`` `
## GoalSelector
`FocessEntity` provides` #getGoalSelector () `method to obtain` GoalSelector` instance.

`` `
GoalSelector goalSelector = focessEntity.getGoalSelector ();
`` `

With `GoalSelector` you can get and modify related information about the entity PathfinderGoal (also known as AI).
For more details about PathfinderGoal and `GoalSelector`, please go to [Modify Goal] (https://github.com/MIdCoard/Pathfinder-ASM/wiki/Goal).