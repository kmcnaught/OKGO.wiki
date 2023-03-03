A `<DynamicKey>` defines a single eye-selectable key placed an interface, with one or more behaviours associated with it. 

Here is a simple example of a `DynamicKey`, which has the label "A" and when you select it, it causes the (A) button on a gamepad to be pressed:
```
<DynamicKey>
     <Label>A</Label>
     <KeyPress>XBoxA</KeyPress>
</DynamicKey>	
```


## Key properties

You can define the following properties as XML elements inside the key

`<Label>` - the label that appears on the key
`<Symbol>` - the symbol that appears on the key (see 

## Multiple actions in one key

If you want more than one action to occur in a single key press, just add each element one after another. They will be performed in the order they appear in the `DynamicKey` declaration. 

## Key presses, in different ways

When you press a key on a physical keyboard or a gamepad with your finger or thumb, what actually happens is the key is pressed DOWN and then shortly afterwards the key is released UP. In many games, this natural short delay is necessary for the associated action to occur. 

The above example is the simplest way to perform a full keypress (DOWN and then UP). It includes a short default delay. This delay can be customised in OKGO's settings (right click -> Settings -> Controls).

Sometimes you may need more control over a key press, for instance pressing a particular button/key for longer, or pressing more than one button at a time. In this case you can explicitly control the `KeyDown` and `KeyUp` events separately. Here is an example in which the (A) button is pressed for 500 milliseconds. 

```
<DynamicKey>
     <Label>A</Label>
     <KeyDown>XBoxA</KeyDown>
     <Wait>500</Wait>
     <KeyUp>XBoxA</KeyUp>
</DynamicKey>	
```

This key presses (A) and (B) together for 200 milliseconds
```
<DynamicKey>
     <Label>A</Label>
     <KeyDown>XBoxA</KeyDown>
     <KeyDown>XBoxB</KeyDown>
     <Wait>500</Wait>
     <KeyUp>XBoxB</KeyUp>
     <KeyUp>XBoxA</KeyUp>
</DynamicKey>	
```
