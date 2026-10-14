# IMPORTANT
Make sure you know what Commands, Actions and Reactions are and what they're supposed to do! This isn't a tutorial for _big stupid_.

# `PolibCommandBase`
## JSON:
```json
    "commandType": {
        "transformcommand": {
            "idx": -1,
            "command": "MyMod.CoolNameSpace.TransformCommand" //Make sure to provide the full class path. Ask GPT if u dont know what that means
        }
    }
```

## Code:
```cs
public class TestCommand : PolibCommandBase
{
    public WorldCoordinates Coordinates; 
    public TestCommand(IntPtr ptr) : base(ptr) {}
    public TestCommand() {}
    public TestCommand(byte playerId, WorldCoordinates coordinates) 
    : base(playerId)
    {
        Coordinates = coordinates;
    }

    public override void ExecuteNew(GameState state)
    {
        Main.modLogger.LogInfo("wow i feel like calling an action here");
    }

    public override void SerializeNew(Il2CppSystem.IO.BinaryWriter writer, int version)
    {
        Coordinates.Serialize(writer, version);
    }

    public override void DeserializeNew(Il2CppSystem.IO.BinaryReader reader, int version)
    {
        Coordinates.Deserialize(reader, version);
    }
    
    public override CommandType GetCommandType()
    {
        CommandType type = EnumCache<CommandType>.GetType("testcommand");
        return type;
    }

    public override string ToString()
    {
        return string.Format("{0} (PlayerId: {1}, Coordinates: {2})", new object[]
        {
            base.GetType(),
            base.PlayerId,
            this.Coordinates
        });
    }
}
```

## Usage example:
```cs
    using Polibrary.Polyscript;
    //Let's add this action to units for example.

    [HarmonyPostfix]
    [HarmonyPatch(typeof(CommandUtils), nameof(CommandUtils.GetUnitActions))]
    private static void CommandUtils_GetUnitActions(ref Il2CppSystem.Generic.Collections.List<CommandBase> __result, GameState gameState, PlayerState player, TileData tile, bool includeUnavailable)
    {
        CAR.New<TestCommand>(out var command);
        command.PlayerId = player.id;
        command.Coordinates = tile.coordinates;
        CommandUtils.AddCommand(gameState, __result, command, includeUnavailable);
    }
```

# `PolibActionBase`
## JSON:
```json
    "actionType":{
        "testAction": {
            "idx": -1,
            "action": "MyMod.CoolNamespace.TestAction"
        }
    }
```

## Code:
```cs
public class TestAction : PolibActionBase
{
    public WorldCoordinates Coordinates;
    public TestAction(IntPtr ptr) : base(ptr) {}
    public TestAction() {}

    public TestAction(byte playerId, WorldCoordinates val) 
    : base(playerId)
    {
        base.PlayerId = playerId;
        this.Coordinates = val;
    }
    
    public override bool IsValid(GameState state)
    {
        return true;
    }

    public override ActionType GetActionType()
    {
        return EnumCache<ActionType>.GetType("testaction");
    }
    
    public override void Execute(GameState state)
    {
        Main.modLogger.LogInfo($"hell yeah!");
    }

    public override void Serialize(Il2CppSystem.IO.BinaryWriter writer, int version)
    {
        writer.Write(PlayerId); //this line is important btw
        Coordinates.Serialize(writer, version);
    }

    public override void Deserialize(Il2CppSystem.IO.BinaryReader reader, int version)
    {
        PlayerId = reader.ReadByte(); //leave this line in
        Coordinates.Deserialize(reader, version);
    }

    public override string ToString()
    {
        return string.Format("{0} (PlayerId: {1}, Coordinates: {2})", new object[]
        {
            base.GetType(),
            base.PlayerId,
            this.Coordinates
        });
    }
}
```

You use it same way as you use commands (`CAR.New<>()`).

# `PolibReactionBase`
## JSON:
You define the reaction with the action:
```json
    "actionType":{
        "testAction": {
            "idx": -1,
            "action": "MyMod.CoolNamespace.TestAction",
            "reaction": "TestReaction" //You can also do this, but im not gonna like you (reason: less stable)
        }
    }
```
It isn't required tho

## Code:
```cs
public class TestReaction : PolibReactionBase
{
    protected TestAction action;
    public override ActionBase actionProperty 
    { 
        get => this.action; 
        set
        {
            TestAction polibActionBase = value.TryCast<TestAction>();
            if (polibActionBase != null)
            this.action = polibActionBase;
            else
            Main.modLogger.LogInfo("shits fucked");
        } 
    }
    public TestReaction(IntPtr ptr) : base(ptr) {}
    public TestReaction(TestAction action)
    {
        this.action = action;
    }

    public override bool ShouldFocusCamera()
    {
        return IsRecapOrOpponentAction(action);
    }

    public override WorldCoordinates GetCameraFocusCoordinates()
    {
        return action.Coordinates;
    }

    public override void Execute(Il2CppSystem.Action onComplete)
    {
        TileData tile = GameManager.GameState.Map.GetTile(action.Coordinates);
        Tile instance = tile.GetInstance();
        if (instance != null && !instance.IsHidden)
        {
            instance.Render();
            instance.Sway();
            AudioManager.PlaySFXAtTile(SFXTypes.Transform, tile.coordinates);
            GameManager.DelayCall(1.4f, onComplete);
        }
        else
        {
            onComplete.Invoke();
        }
    }
}
```