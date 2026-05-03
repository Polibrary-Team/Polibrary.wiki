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