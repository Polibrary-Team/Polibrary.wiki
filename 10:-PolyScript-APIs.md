WIKI IS WORK IN PROGRESS SORRY!
-wasd_

# PolibCommandBase
Register in json:
```json
"commandType": {
        "testcommand": {
            "idx": -1
        }
    }
```

Then use RegisterCommand()

Code:
```cs
public class TestCommand : PolibCommandBase
{
    public int ExampleParam; 
    public TestCommand(IntPtr ptr) : base(ptr) {}
    public TestCommand() {}
    public TestCommand(byte playerId, int exampleParam) 
    : base(playerId)
    {
        ExampleParam = exampleParam;
    }

    public override void ExecuteNew(GameState state)
    {
        base.ExecuteNew(state);
        Main.modLogger.LogInfo("wow i feel like calling an action here");
    }

    public override void SerializeNew(Il2CppSystem.IO.BinaryWriter writer, int version)
    {
        writer.Write(ExampleParam);
    }

    public override void DeserializeNew(Il2CppSystem.IO.BinaryReader reader, int version)
    {
        ExampleParam = reader.ReadInt32();
    }
    
    public override CommandType GetCommandType()
    {
        CommandType type = EnumCache<CommandType>.GetType("testcommand");
        return type;
    }

    public override string ToString()
    {
        return string.Format("{0} (PlayerId: {1}, ExampleParam: {2})", new object[]
        {
            base.GetType(),
            base.PlayerId,
            this.ExampleParam
        });
    }
}
```

Usage example:
```cs
    [HarmonyPostfix]
    [HarmonyPatch(typeof(GameLogicData), nameof(GameLogicData.AddGameLogicPlaceholders))]
    private static void REGISTER_TEST(GameLogicData __instance, JObject rootObject)
    {
        RegisterCommand<TestCommand>("testcommand");
    }

    //Let's add this action to units for example.

    [HarmonyPostfix]
    [HarmonyPatch(typeof(CommandUtils), nameof(CommandUtils.GetUnitActions))]
    private static void ACTIONS_TEST(ref Il2Gen.List<CommandBase> __result, GameState gameState, PlayerState player, TileData tile, bool includeUnavailable)
    {
        TestCommand command = MakeIl2CppCommand<TestCommand>();
        CommandUtils.AddCommand(gameState, __result, command, includeUnavailable);
    }
```

# PolibActionBase
Same registration, but use actionType and RegisterAction

Code:
```cs
public class TestAction : PolibActionBase
{
    public int ExampleValue;
    public TestAction(IntPtr ptr) : base(ptr) {}
    public TestAction() {}

    public TestAction(byte playerId, int val) 
    : base(playerId)
    {
        base.PlayerId = playerId;
        this.ExampleValue = val;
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
        Main.modLogger.LogInfo($"hell yeah! value is {this.ExampleValue}");
    }

    public override void Serialize(Il2CppSystem.IO.BinaryWriter writer, int version)
    {
        base.Serialize(writer, version); //this line is important btw
        writer.Write(ExampleValue);
    }

    public override void Deserialize(Il2CppSystem.IO.BinaryReader reader, int version)
    {
        base.Deserialize(reader, version); //leave this line in
        ExampleValue = reader.ReadInt32();
    }

    public override string ToString()
    {
        return string.Format("{0} (PlayerId: {1})", new object[]
        {
            base.GetType(),
            base.PlayerId
        });
    }
}
```

You use it same way as you use commands.

# PolibReactionBase

No need to register type in json, only do AssignReaction()

Code:
```cs
public class TestReaction : PolibReactionBase
{
    protected PolibActionBase action;
    public override ActionBase actionProperty 
    { 
        get => this.action; 
        set
        {
            PolibActionBase polibActionBase = value.TryCast<PolibActionBase>();
            if (polibActionBase != null)
            this.action = polibActionBase;
            else
            Main.modLogger.LogInfo("shits fucked");
        } 
    }
    public TestReaction(IntPtr ptr) : base(ptr) {}
    public TestReaction(PolibActionBase action)
    {
        this.action = action;
    }

    public override bool ShouldFocusCamera()
    {
        return IsRecapOrOpponentAction(action);
    }

    public override WorldCoordinates GetCameraFocusCoordinates()
    {
        GameManager.GameState.TryGetPlayer(action.PlayerId, out var player);
        return player.GetCurrentCapitalCoordinates(GameManager.GameState);
    }

    public override void Execute(Il2CppSystem.Action onComplete)
    {
        GameManager.GameState.TryGetPlayer(action.PlayerId, out var player);
        TileData tile = GameManager.GameState.Map.GetTile(player.GetCurrentCapitalCoordinates(GameManager.GameState));
        Tile instance = tile.GetInstance();
        if (instance != null && !instance.IsHidden)
        {
            instance.Render();
            instance.Sway();
            AudioManager.PlaySFXAtTile(SFXTypes.Transform, tile.coordinates);
            GameManager.DelayCall(FreezeTileAction.DEFAULT_TIME_MILLISECONDS, onComplete);
        }
        else
        {
            onComplete.Invoke();
        }
    }
}
```

You dont need to do anything else, it will do its shit by itself