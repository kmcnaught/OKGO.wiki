OKGO keyboards are defined using a grid of keys across the screen. We tell OKGO where to put each key using XML. OKGO supports anything that Optikey supports except for "look to scroll" functionality. Extensive documentation can be found at https://github.com/Optikey/Optikey/wiki/Creating-and-Using-Dynamic-Keyboards, but this page will highlight the key things you need to know to build or edit a keyboard for a game

## Basic XML structure
```xml
<Keyboard>

    <!-- name that appears in OKGO keyboard selection screen (optional, can contain newline character) -->
    <Name>My Demo\nKeyboard</Name>

    <!-- Keyboard size + position (recommended) -->
    <WindowState>Floating</WindowState> <!-- Floating or Docked -->
    <Position>BottomLeft</Position>     <!-- TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight --> 
    <Width>90%</Width>  
    <Height>40%</Height>  

    <!-- Keyboard styling (optional) -->
    <BackgroundColor>Transparent</BackgroundColor>
    <BorderColor>Transparent</BorderColor>
    <BorderThickness>1,1,1,1</BorderThickness>
    <SymbolMargin>4</SymbolMargin>

    <!-- Grid definition (essential) -->
    <Grid>
        <Rows>6</Rows>
        <Cols>12</Cols>
    </Grid>

    <!-- Key group definitions - optional way to change properties of some keys together -->
    <KeyGroup Name="AcceleratingKeys" LockOnTime="100" CompletionTimes="100%, 80%, 60%, 40%" KeyDisabledOpacity=".5" />
    <KeyGroup Name="FastKeys" LockOnTime="100" CompletionTimes="1%, 50%" KeyDisabledOpacity=".5" />
    <KeyGroup Name="GrayKeys" BackgroundColor="gray" KeyDisabledBackground="gray" KeyDownBackground="blue" />

    <Content>
       <!-- List of all keys - can be listed in order without row/column definitions -->
       <DynamicKey>
            <Label>Move</Label>
            <Action>LeftJoystick</Action>
        </DynamicKey>

        <DynamicKey>
            <Label>X</Label>
            <KeyGroup>QuickKey</KeyGroup>
            <KeyPress>XBoxX</KeyPress>
        </DynamicKey>

       <!-- ... or with explicit row/column positions on each one, and optional width/height -->
       <DynamicKey Col="3" Height="2" Row="16" Width="2">
            <Label>Toggle\nY</Label>
            <KeyPress>XBoxY</KeyPress>
        </DynamicKey>

    </Content>
</Keyboard>
```

## Keyboard properties

Here is a comprehensive list of all properties and how to use them

### General properties

### Size + position

### Appearance

## Key definitions


### KeyGroup definitions