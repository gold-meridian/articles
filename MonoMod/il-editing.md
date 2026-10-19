# IL Editing
IL Editing is the process of editing a method's CIL with MonoMod using `ILHook`s, this allows for finer more granular
control than standard `Hook`s (commonly referred to as detours) provide.

tModLoader provides generated events for hooking vanilla methods (usually `On`/`IL_TypeName.MethodName`.)
If a method is not provided by these events you should use `MonoModHooks.Add`/`Modify`to apply hooks,
(`Add` being for detours while `Modify` being for IL edits.)\
Hooks applied in the manner listed above do NOT have to be unloaded manually.

Although this guide is targeted at tModLoader mod developers, most information is applicable to all projects that use MonoMod.

# Prerequisites
- [ILSpy](https://github.com/icsharpcode/ilspy) - Allows for browsing of disassembly,
- with options to show C# lines above their respective instructions.
- Familiarity with tModLoader and Terraria's codebase.

# Concepts
## The Stack
The stack is a collection of values that can be added to (pushed,) or removed from (popped;)
instructions may push values to and from the stack.\
The stack is a first-in, last-out list where the most recently pushed value is the first to be popped.

**TODO:** Further reading

## Instructions/Opcodes
An Operation Code (Opcode) also called an instruction, specifies what operation to preform.

> [!IMPORTANT]
> It is vital that you understand what each Opcode does when writing edits, ILSpy
> gives a tooltip when hovering an instruction and will open documentation when clicked.\
> <img src="ILSpyTooltip.png">\
> A list of IL Opcodes can be found [here](https://en.wikipedia.org/wiki/List_of_CIL_instructions).

### Examples:
<table>
<tr><th>C#</th><th>IL</th><th>Stack</th></tr>
<tr>
<td valign="top">  

```cs
Whatever.SomeMethod(
    0,
    "Hello",
    new SomeType()
);
```

</td>
<td valign="top">

```il
// Load 0 onto the stack
IL_0000: ldc.i4.0
// Load the string "Hello" onto the stack
IL_0001: ldstr "Hello"
// Creates a new object of SomeType, and pushes it to the stack
IL_0002: newobj instance void Whatever.SomeType::.ctor()
// Calls the static method SomeMethod and pops
// the arguments off of the stack
IL_0003: call void Whatever::SomeMethod(int32, string, class Whatever.SomeType)
```

</td>
<td valign="top">


```cs
.
(0)

("Hello", 0)

(SomeType, "Hello", 0)


()
```

</td>
</tr>
</table>

<table>
<tr><th>C#</th><th>IL</th><th>Stack</th></tr>
<tr>
<td valign="top">  

```cs
var x = MathF.Sin(
    Main.GlobalTimeWrappedHourly
);

x /= 2f;

x += 0.5;
```

</td>
<td valign="top">

```il
// Loads the static field Main.GlobalTimeWrappedHourly
IL_0000: ldsfld float32 Main::GlobalTimeWrappedHourly
// Pops the top value off of the stack to MathF.Sin
// and pushes the output to the stack
IL_0001: call float32 MathF::Sin(float32)
// Pushes the current value on the stack to the
// local 'x' represented by the index 0
IL_0002: stloc 0
// Loads the local at index 0
IL_0003: ldloc 0
// Load a float32 with the value 2 onto the stack
IL_0004: ldc.r4 2
// Divides the 2nd value on the stack by the top value
// popping them and pushing the result
IL_0005: div
IL_0006: stloc 0
IL_0003: ldloc 0
IL_0004: ldc.r4 0.5
// Adds the top value on the stack to the 2nd value
// popping them and pushing the result
IL_0005: add
IL_0006: stloc 0
```

</td>
<td valign="top">

```cs
.
(3911.4)


(-0.75011...)


()

(-0.75011...)

(2, -0.75011...)


(-0.375055...)
()
(-0.375055...)
(0.5, -0.375055...)


(0.124945...)
()
```

</td>
</tr>
</table>

## ILCursor
The `ILCursor` type is the standard way of manipulating `ILContext`, can be initialized
directly from the `ILContext` instance provided in edits. `ILCursor` provides various methods
for navigating the context, namely (`Try`)`GotoNext`/`Prev`and `FindNext`/`Prev`, these
methods should always be used instead of manually setting `ILCursor.Index`.

Use `ILCursor.Emit` or `ILCursor.Emit[X]` (With `[X]` as the name of the Opcode) to insert an
instruction at the index of the cursor, this will move the cursor after the emitted instruction as well.

`ILCursor.Remove`(`Range`) removes the next instruction(s), should NOT be used for compatibility with other mods, (although context dependant.)

## Targets/Labels
A target/label points to a specific instruction in the context, used by Branching opcodes to move to the target.\
`ILLabel`s can be obtained from the context by outing them from match predicates in navigation methods, or created with `ILCursor.DefineLabel`.
```cs
ILLabel? jumpCheckTarget = null;

c.GotoNext(
    i => i.MatchBneUn(out jumpCheckTarget)
);

if (jumpCheckTarget is null)
{
    return;
}
```
When matching instructions be aware of incoming labels that point to the next instruction,
use `ILCursor.MoveAfterLabels` to have the cursor redirect incoming labels to the newly emitted instruction.\
### Example:
Say we have the following context:

<table>
<tr><th>C#</th><th>IL</th></tr>
<tr>
<td valign="top">  

```cs
if (Whatever.SomeStaticBool)
{
    Whatever.Cool0ArgMethod();
}
// - Place we want to insert into.
Whatever.CoolMultipleArgMethod(0, 1, 2);
```

</td>
<td valign="top">

```il
// if (Whatever.SomeStaticBool)
IL_0000: ldsfld bool Whatever::SomeStaticBool
IL_0001: brfalse IL_0003

// Whatever.Cool0ArgMethod();
IL_0002: call void Whatever::Cool0ArgMethod()

// Whatever.CoolMultipleArgMethod(0, 1, 2);
IL_0003: ldc.i4.0 
IL_0004: ldc.i4.1
IL_0005: ldc.i4 2
IL_0006: call void Whatever::CoolMultipleArgMethod(int32, int32, int32)
```

</td>
</tr>
</table>

Note the incoming label on `IL_0003`,
if we were to match like so:
```cs
c.GotoNext(
    MoveType.Before,
    i => i.MatchLdcI4(out _)
);
```
we would be placed before `IL_0003`, but any newly emitted instructions would be placed before
the label, you can think of this as us emitting inside the `if` statement.
You can use `ILCursor.MoveAfterLabels` to emit instructions correctly.

> [!NOTE]
> `MoveType.AfterLabels` is also applicable here as it acts the same as matching before the instructions and moving after labels, but may hinder readability.

# Limitations
## Inlining
Certain methods, particularly smaller methods that are not decorated with `[MethodImpl(MethodImplOptions.NoInlining)]` may be inlined,
in which methods invoking the target method will replace the target method with its body directly, unapplying any hooks.
This manifests seemingly randomly and can differ from session to session.

This however can be rectified by applying a blank edit to all methods that use the target method
(found easily by using ILSpy's analyze feature) after applying hooks to the target method.
```cs
On_FilterManager.CanCapture += (_, _) => true;

// "Re-JITs" Main.DoDraw, causing the method to consider FilterManager.CanCapture with our hooks applied.
IL_Main.DoDraw += _ => { };
```

# Best Practices
- It is preferred that edits are done in static methods.
- Use `MonoModHooks` for edits that TML does not provide hooks for.
- Edits should NOT be segregated to separate types/files that handle specifically MonoMod behavior if it can be helped.
- Edits should be written with other mods in mind, do not be entirely reliant on long sequences of predicates matching as other mods may modify instructions;
  even single instructions should not be removed as other mods may rely on them.
- Opt for handling large logic inside calls or delegates instead of emitting the entire method body manually.
- When emitting instructions pertaining to locals/arguments, you should prefer grabbing the index of the local/argument from the context similarly to labels.
  ```cs
  var elementIndex = -1;

  c.GotoNext(
      MoveType.After,
      i => i.MatchLdarg(out elementIndex),
      i => i.MatchLdarg(out _),
      i => i.MatchCall<UIElement>("DrawSelf")
  );
  ```

# Simple Example
Say we want to double the Heart Lantern's life regen bonus inside `Player.UpdateLifeRegen`, without touching anything else about the method.

Open `tModLoader.dll` in ILSpy, find `Player.UpdateLifeRegen`, and locate this block in the decompiled C#:

```cs
if (whoAmI == Main.myPlayer && Main.SceneMetrics.HasHeartLantern)
{
    lifeRegen += 2;
}
```

Then switch ILSpy's language drop-down from `C#` to `IL with C#` to see what that part actually compiles to:

<details>
<summary><code>Player.UpdateLifeRegen</code></summary>
    
```il
// if (whoAmI == Main.myPlayer && Main.SceneMetrics.HasHeartLantern)
IL_0488: ldarg.0
IL_0489: ldfld int32 Terraria.Entity::whoAmI
IL_048e: ldsfld int32 Terraria.Main::myPlayer
IL_0493: bne.un.s IL_04af

IL_0495: ldsfld class Terraria.SceneMetrics Terraria.Main::SceneMetrics
IL_049a: callvirt instance bool Terraria.SceneMetrics::get_HasHeartLantern()
IL_049f: brfalse.s IL_04af

// lifeRegen += 2;
IL_04a1: ldarg.0
IL_04a2: ldarg.0
IL_04a3: ldfld int32 Terraria.Player::lifeRegen
IL_04a8: ldc.i4.2
IL_04a9: add
IL_04aa: stfld int32 Terraria.Player::lifeRegen
```

</details>

> [!NOTE]
> Above context is from tModLoader 1.4.4.9; context may change between versions!

The `ldc.i4.2` at `IL_04a8` is the number we want to double.
But we cannot match to it directly, `ldc.i4.2`, and similar instructions appear more than
once in this method, using `GotoNext` will only match to the fist instance;
so we match to a unique instruction near the target:\
`SceneMetrics::get_HasHeartLantern` is called exactly once in `UpdateLifeRegen`, and a
method reference holds up through vanilla updates and other mod's edits far better than a bare constant does.

```cs
public override void Load()
{
    IL_Player.UpdateLifeRegen += UpdateLifeRegen_DoubleHeartLanternRegen;
}

private static void UpdateLifeRegen_DoubleHeartLanternRegen(ILContext il)
{
    var c = new ILCursor(il);

    // Anchor on the heart lantern check itself
    c.GotoNext(
        MoveType.After,
        // callvirt instance bool Terraria.SceneMetrics::get_HasHeartLantern()
        i => i.MatchCallvirt<SceneMetrics>($"get_{nameof(SceneMetrics.HasHeartLantern)}")
    );

    // Match to the next instance of ldc.i4.2
    c.GotoNext(
        MoveType.After,
        // ldc.i4.2
        i => i.MatchLdcI4(2)
    );
    /*
    * Alternatively:

    * Match closer to the target
    c.GotoNext(
        MoveType.After,
        // ldfld int32 Terraria.Player::lifeRegen
        i => i.MatchLdfld<Player>(nameof(Player.lifeRegen))
    );

    * Fuzzy match for the next ldc.i4 instruction, could also be used to out its value for reuse
    c.GotoNext(
        MoveType.After,
        // ldc.i4.2
        i => i.MatchLdcI4(out _)
    );
    */

    // Stack: (lifeRegen, 2)
    c.EmitLdcI4(2);
    // Stack: (lifeRegen, 2, 2)
    c.EmitMul();
    // Stack: (lifeRegen, 4)
}
```

Here's what the altered part of the context may look like following the patch:
```il
IL_04a3: ldfld int32 Terraria.Player::lifeRegen
IL_04a8: ldc.i4.2
IL_XXXX: ldc.i4 2
IL_XXXX: mul
IL_04a9: add
IL_04aa: stfld int32 Terraria.Player::lifeRegen
```

Heart Lanterns now give +4 regen instead of +2. Every 2 points of `lifeRegen` heals 1 HP per second, so that's 2 HP/s instead of 1 HP/s.

Now say you want to make this effect conditional, based on some value in a `ModPlayer` for instance.
You would need to grab the player instance from the context, then pass it into a custom method.
This can be achieved by emitting `ldarg.0` (as the player instance is the first argument of the method) then using `EmitDelegate` or `EmitCall`:
```cs
private static void UpdateLifeRegen_DoubleHeartLanternRegen(ILContext il)
{
    var c = new ILCursor(il);

    // In some cases (particularly with locals) it may be preferable to fetch the index from the context,
    // although in cases where the index is known (particularly in instance methods) you can omit doing this
    var playerIndex = -1; // arg

    c.GotoNext(
        MoveType.After,
        // callvirt instance bool Terraria.SceneMetrics::get_HasHeartLantern()
        i => i.MatchCallvirt<SceneMetrics>($"get_{nameof(SceneMetrics.HasHeartLantern)}")
    );

    c.GotoNext(
        MoveType.After,
        // ldarg.0
        i => i.MatchLdarg(out playerIndex),
        // ldfld int32 Terraria.Player::lifeRegen
        i => i.MatchLdfld<Player>(nameof(Player.lifeRegen))
    );

    c.GotoNext(
        MoveType.After,
        // ldc.i4.2
        i => i.MatchLdcI4(2)
    );

    // Stack: (lifeRegen, 2)
    c.EmitLdarg(playerIndex);
    // Stack: (lifeRegen, 2, Player)
    c.EmitDelegate(
        static (int regen, PLayer player) =>
        {
            if (!player.GetModPlayer<HeartLanternBuffPlayer>().HeartLanternBuff)
            {
                return regen;
            }

            return regen * 2;
        }
    );
    // Stack: (lifeRegen, 4)
}
```

# Complex Example
Certain vanilla items in vanilla have unique right click functionality in the inventory,
such as grab bags, and item transformation (Shell Phone, Rubblemaker) this behavior however, is not normally replicable with TMLs hooks alone,
as using `RightClick` with `CanRightClick` will play `SoundID.Grab`, meaning that it may overlap with custom behavior.\
`ModItem.RightClick` is called by `ItemLoader.RightClickCallHooks` then just `ItemLoader.RightClick` which is resposible for playing the sound effect.\
A way you may want to make this conditional is by using a custom ID set,
see [this PR](https://github.com/tModLoader/tModLoader/pull/4381) for more information.

> [!NOTE]
> `ItemLoader.RightClick` is not provided by tModLoader's generated hooks (as it is part of
> the `Terraria.ModLoader` namespace) and thus edits must be manually applied.\
> Additionally `ItemLoader.RightClick` is a particularly short method, and may inline at runtime;
> methods pointing to it should be re-JITed, see: [Limitations/Inlining](#inlining).

```cs
public override void Load()
{
    MonoModHooks.Modify(
        typeof(ItemLoader).GetMethod(
            nameof(ItemLoader.RightClick),
            BindingFlags.Public | BindingFlags.Static
        ),
        RightClick_HasRightClickSound
    );

    // Blank IL edit to re-JIT methods that call ItemLoader.RightClick
    IL_ItemSlot.RightClick += _ => { };
    IL_ItemSlot.GetGamepadInstructions_ItemArray_int_int += _ => { };
}
```

In ILSpy open `ItemLoader.RightClick` with the language set to `IL with C#`:

<details>
<summary><code>ItemLoader.RightClick</code></summary>
    
```il
// RightClickCallHooks(item, player);
IL_0000: ldarg.0
IL_0001: ldarg.1
IL_0002: call void Terraria.ModLoader.ItemLoader::RightClickCallHooks(class Terraria.Item, class Terraria.Player)
// if (ConsumeItem(item, player) && --item.stack == 0)
IL_0007: ldarg.0
IL_0008: ldarg.1
IL_0009: call bool Terraria.ModLoader.ItemLoader::ConsumeItem(class Terraria.Item, class Terraria.Player)
IL_000e: brfalse.s IL_002a

IL_0010: ldarg.0
IL_0011: dup
IL_0012: ldfld int32 Terraria.Item::stack
IL_0017: ldc.i4.1
IL_0018: sub
IL_0019: stloc.0
IL_001a: ldloc.0
IL_001b: stfld int32 Terraria.Item::stack
// item.SetDefaults();
IL_0020: ldloc.0
IL_0021: brtrue.s IL_002a

IL_0023: ldarg.0
IL_0024: ldc.i4.0
IL_0025: callvirt instance void Terraria.Item::SetDefaults(int32)

// SoundEngine.PlaySound(7);
IL_002a: ldc.i4.7
IL_002b: ldc.i4.m1
IL_002c: ldc.i4.m1
IL_002d: ldc.i4.1
IL_002e: ldc.r4 1
IL_0033: ldc.r4 0.0
IL_0038: call class [FNA]Microsoft.Xna.Framework.Audio.SoundEffectInstance Terraria.Audio.SoundEngine::PlaySound(int32, int32, int32, int32, float32, float32)
IL_003d: pop
```

</details>

We'll need to use branching to "jump" over the `SoundEngine.PlaySound` call.

# Debugging
- Outline common errors and what causes them.
