Operate pistons simultaneously:
```
List<IMyPistonBase> pistons = new List<IMyPistonBase>();

public Program()
{
    // Set the `nameSubstring` to match whichever pistons you are trying to operate.
    string nameSubstring = "Piston";
    GridTerminalSystem.GetBlocksOfType(pistons, piston => piston.DisplayNameText.Contains(nameSubstring));
}


public void Main()
{

    foreach(IMyPistonBase piston in pistons) {
        piston.Reverse();
    }
}

```