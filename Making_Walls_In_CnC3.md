# Making Walls in Command and Conquer 3 Tiberium Wars and Kane's Wrath

* Wall Hub needs Wall_Hub KindOf Flag or crash
* WallHubBehavior is the primary function for walls in Behaviors
* Need GettingBuilt Module for Wall Hub and Segments so Health
* Wall Hub LogicCommandSet needs LogicCommand Type is "DOZER_CONSTRUCT" and Options set to "OPTION_ONE"
* UnitAbility Template can be added "BuildWallButton", linked to the WallBuild LogicCommand to expand wall
* If Wall Hub has AIUpdate, and Wall Segments has GettingBuilt Module, game will crash upon segment deployment (Very Specific I know)
* Will not deploy if source object has "COMMANDCENTER" KindOf