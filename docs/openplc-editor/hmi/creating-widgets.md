# Creating widgets

When the library does not have the widget you need, make your own. A **widget block** appears in the palette and is used like any library widget: dropped on screens, bound to variables, sized by Span or by its handles.

There are two ways to make one:

- **From other widgets**, in the designer, with no code: a pump, its speed readout and its start button become one "pump station" widget. Start here.
- **Drawn in code**, in Structured Text, when you need a shape no widget gives you. See [A widget drawn in code](#a-widget-drawn-in-code).

---

## A widget made of other widgets

Click **+** at the top of the project tree and choose **HMI Widget**. Name it `PumpStation`. It opens in the designer, the same one screens use, as a drawing of 320 by 320 with one lamp in it to start from.

![The widget designer open on a widget named Dosing: its variables listed on the left, and on the canvas its parts, a tank, a pipe to a pump, a Start button and a lamp, with the lamp selected and its Behavior tab open](images/widget-designer.png)

The differences from a screen are few:

- **Parts are placed freely.** There are no stacks inside a widget: drag a part where you want it and drag its handles to size it, as in a [diagram](layout#diagrams). Pipes connect parts the same way.
- **The widget has a drawing size.** With no part selected, the properties card shows the widget itself, with the **Width** and **Height** of its drawing (8 to 4096). The canvas is exactly that size: a part cannot be moved or sized past its edges.
- **The widget scales as one.** On a screen, whatever size the widget gets (from its handles in a diagram, from its Span in a stack), every part grows or shrinks with it and the drawing keeps its proportions.

Build anything from the plain parts in the palette's **Shapes** group (rectangle, ellipse, polygon, line, arc), labels, and any other widget, including your own.

### Variables

A widget talks to the screen through its **variables**, like any function block. Click an empty spot of the canvas so that no part is selected: the properties card shows the widget, with its **Variables** under the size. Click **+ Variable** to add one. Each has the same fields as a variable of a program:

- **Name**: click it to type another. Renaming a variable also renames it wherever the widget's code uses it.
- **Class**: how the screen sees it.

  | Class | Use it for |
  |---|---|
  | **Input** | A value the widget shows. The screen gives it a variable or a fixed value. |
  | **In-out** | A variable the widget can change, such as a setpoint an operator types. The screen gives it a variable, and what the widget writes reaches the PLC. |
  | **Output** | Something the widget reports to the screen, such as a button of the widget being clicked. |
  | **Local** | A value the widget keeps for itself. The screen does not see it. |

- **Type**: a base type such as `BOOL` or `REAL`, one of your data types, or a data type of a library the project uses.
- **Initial value**: the value it has until the screen gives another.

The trash icon at the top right of a variable removes it.

![The properties card of the Dosing widget with nothing selected: Width 480 and Height 240, then its variables Level (Input, REAL), Alarm (Input, BOOL) and Start (Output, BOOL), each with a trash icon, and + Variable below](images/widget-variables.png)

To use a variable, drag it from the **Variables** tab of the palette onto a part, exactly as you drag a PLC variable onto a widget of a screen. Dragging input `Running` onto a lamp makes the lamp follow it.

On a screen, the widget's inputs appear on its **Data** tab, each with a picker that offers only the PLC variables of its type.

### Conditions

A part can change with a variable without any code: a lamp that turns red above a limit, a label that hides while a pump is stopped. Select the part, open the **Behavior** tab and click **+ Condition**. A condition has four fields:

- the **property** it changes, such as `OnColor` or `Visible`;
- the **variable** it watches;
- the **comparison**: **is**, **is not**, **above**, **at least**, **below** or **at most** a value, or **is TRUE** / **is FALSE** for an on/off variable;
- the **value** the property takes while the comparison holds.

![The Behavior tab of a lamp with one condition: OnColor, when Level is above 8.0, set to Danger, and + Condition below](images/widget-condition.png)

While no condition of a property holds, the property has the value set on its own tab, which stays editable there. Several conditions on one property are tried from the top, and the first that holds wins. The **×** at the top right of a condition removes it; removing the last one of a property leaves it with its normal value. A property is either bound to a variable or given conditions, not both: remove the one to use the other.

Conditions work the same way on the elements of a screen, with the PLC variables. In the code they are an ordinary `IF`:

```st
IF Level > 8.0 THEN
  Lamp1.OnColor := COLOR.Danger;
ELSE
  Lamp1.OnColor := COLOR.Success;
END_IF;
```

### Structures

An input or in-out can be a structure. Give `PumpStation` one in-out `Pump` of your type `PumpData`, and the **Variables** tab lists the structure with its fields under it. Drag each field onto the part that shows it: `Pump.Running` onto the lamp, `Pump.Speed` onto the gauge, `Pump.Setpoint` onto a numeric entry.

On a screen, the whole widget then takes **one** variable: pick a `PumpData` variable on its **Data** tab, or drag one from the Variables tab onto the widget.

![A widget selected on a screen, with its Data tab showing one picker for its structure in-out, open on the one PLC variable of that structure type](images/structure-binding.png)

A structure behaves like any other variable:

- The picker offers only variables of that structure type.
- What the widget **reads** is always the PLC's current value of every field.
- The widget **writes** only what its parts change, when they change it. An operator typing a setpoint writes `Setpoint` and nothing else.
- A structure can hold arrays and other structures, up to 1024 values in all and six levels deep. A larger one, or one with an enumeration or an array whose bounds are not numbers, stops the build with a message that names it.

### Group what you already drew

You do not have to plan a widget ahead. On a screen, select the elements that belong together (click the first, then **Shift**-click the others, on the canvas or on the **Layers** tab), click **Group into widget** at the bottom of the properties card, type a name and click **Create**.

![A screen where a tank, a pump, the pipe between them and a slider have become one widget named Station1, selected as a single element, with its two bindings on the Data tab](images/group-into-widget.png)

The elements, and the pipes between them, move into a new widget, and one instance of it takes their place on the screen. Nothing is lost: every variable that was bound to one of them is now bound to an input of the widget, and the screen's code for their events stays in the screen. The new widget is in the palette under **Project widgets**, ready to be dropped again.

Elements can be grouped when they are in the same diagram. A pipe goes with the group only when both its ends do. The alarm and event widgets and the other widgets fed with a whole table stay on the screen: they cannot be parts of a widget.

### The code behind it

Click **Code** at the top right to see the widget block. It is short:

```st
{attribute 'hmi_size' := '320x320'}
FUNCTION_BLOCK PumpStation EXTENDS HmiComposite
  VAR_INPUT
    Running : BOOL;
  END_VAR
  VAR_IN_OUT
    Setpoint : REAL;
  END_VAR
  VAR
    Lamp1 : HmiLamp := (X := 0, Y := 0, PrefWidth := 48, PrefHeight := 48);
    Entry1 : HmiNumericInput := (X := 0, Y := 60);
  END_VAR
  Lamp1.Value := Running;
  Entry1.Value := Setpoint;
  IF Entry1.Changed THEN Setpoint := Entry1.NewValue; END_IF;
END_FUNCTION_BLOCK
```

`EXTENDS HmiComposite` makes it a widget made of parts, and the first line is the size of its drawing. Its parts are the elements it declares, and its code runs every frame: add your own logic there. What you write in the code view shows in the designer, and the other way round.

A widget made of parts extends `HmiComposite` itself, not another widget made of parts. One that writes its own `Build` or `Run` method opens with its code only, like a widget drawn in code.

---

## A widget drawn in code

A widget can also draw itself, in Structured Text, in the box its container gives it. This part builds a battery level widget step by step. The [Widget reference](widget-reference) lists everything such a widget can use.

### Create the widget block

Create an **HMI Widget** named `BatteryLevel`, click **Code**, and replace its text with a block that extends `HmiElement` instead of `HmiComposite`. From then on the widget opens with its code on the left and a preview on the right. This one is a dot that lights up:

```st
FUNCTION_BLOCK BatteryLevel EXTENDS HmiElement
  VAR_INPUT
    {attribute 'hmi_main'}
    Value : BOOL;
  END_VAR
  METHOD PROTECTED OVERRIDE NaturalWidth : DINT
    NaturalWidth := 48;
  END_METHOD
  METHOD PROTECTED OVERRIDE NaturalHeight : DINT
    NaturalHeight := 48;
  END_METHOD
  METHOD PROTECTED OVERRIDE Draw : BOOL
    HMI_FillCircle(CenterX(), CenterY(), MIN(Width, Height) / 2, SEL(Value, COLOR.Border, COLOR.Success));
    Draw := TRUE;
  END_METHOD
END_FUNCTION_BLOCK
```

Every widget drawn in code has the same shape:

- `EXTENDS HmiElement` makes it a widget. (It can also extend another widget, to build on it.)
- **Inputs** (`VAR_INPUT`) are its properties. They appear on the widget's properties card.
- **NaturalWidth** and **NaturalHeight** say how big it would like to be.
- **Draw** draws it.

---

### The box

You never choose where your widget is or how big it is. The container decides, and your widget reads the result in four values:

| Value | Meaning |
|---|---|
| `Left`, `Top` | The top-left corner of the widget's box. |
| `Width`, `Height` | The size of the box. |

Draw only inside that box, with every position and length taken from these four values. That is what lets the same widget fill a large tile on a monitor and a small one on a 320 by 240 panel.

`NaturalWidth` and `NaturalHeight` are only a wish: the size the widget gets when nothing else decides, and the size the designer starts from when you drop it. The box can end up larger or smaller.

Two helpers keep the inside of your drawing in proportion:

- `Sc(n)` scales a length you designed at natural size to the size the widget really has. A 3 unit border stays a thin border on a small widget and a thicker one on a large widget. Use it for border widths, corner radii, margins and text sizes.
- `CenterX()` and `CenterY()` give the center of the box.

---

### Write the widget

Replace the example with the battery widget:

```st
FUNCTION_BLOCK BatteryLevel EXTENDS HmiElement
  VAR_INPUT
    (* Charge in percent. *)
    {attribute 'hmi_main'}
    Value : REAL;
    {attribute 'hmi_color'}
    FillColor : UDINT := COLOR.Success;
  END_VAR
  METHOD PROTECTED OVERRIDE NaturalWidth : DINT
    NaturalWidth := 120;
  END_METHOD
  METHOD PROTECTED OVERRIDE NaturalHeight : DINT
    NaturalHeight := 56;
  END_METHOD
  METHOD PROTECTED OVERRIDE Draw : BOOL
    VAR body, inner, fill : DINT; END_VAR
    body := Width - Sc(10);
    inner := body - Sc(12);
    fill := inner * LIMIT(0, REAL_TO_DINT(Value), 100) / 100;
    HMI_StrokeRect(Left, Top, body, Height, Sc(8), Sc(3), COLOR.Border);
    HMI_FillRect(Left + body, Top + Height / 3, Sc(10), Height / 3, Sc(3), COLOR.Border);
    HMI_FillRect(Left + Sc(6), Top + Sc(6), fill, Height - Sc(12), Sc(4), FillColor);
    HMI_TextBox(Left, Top, body, Height, CONCAT(HMI_FormatReal(Value, 0), ' %'), Sc(18), HMI_FONT#Bold,
      HMI_ALIGN#Center, HMI_VALIGN#Middle, COLOR.Text);
    Draw := TRUE;
  END_METHOD
END_FUNCTION_BLOCK
```

What each part does:

- `{attribute 'hmi_main'}` marks **Value** as the widget's main value: dropping a variable on the widget binds it to Value.
- `{attribute 'hmi_color'}` makes **FillColor** a color picker on the properties card.
- The body of the battery is the box minus a small terminal on the right (`body := Width - Sc(10)`).
- The outline, terminal, fill and text are all placed from `Left`, `Top`, `Width` and `Height`, with `Sc()` for the fixed lengths.

Press **Preview** (or **Ctrl+Enter**, **Cmd+Enter** on macOS) to build it.

![The BatteryLevel widget open: its code on the left, and on the right the preview with the battery drawn at 42 % inside a dashed outline of its 120 by 56 box](images/widget-editor.png)

The preview draws the widget once at its natural size. The dashed outline is its box. The preview shows a test value (42 here) so you see the widget working.

---

### Use it on a screen

Your widget is now in the palette of every screen, under **Project widgets**. Drop it like any other widget, then drag a REAL variable onto it.

![The Tank station screen with the BatteryLevel widget at 72 % next to the Setpoint entry](images/screen-with-widget-block.png)

It follows the layout like the library widgets: change its Span or the display size and it redraws at the new size.

---

### Two rules the editor checks

#### Positions and lengths must come from the box

A drawing call with a fixed number as a position or a length cannot follow the box, so it fails the build. The code view marks the argument:

![A widget block with HMI_FillRect(20, 20, 100, 100, ...) underlined in red, with the message HMI_FillRect: X, Y, W, H are fixed. A widget draws in the box it is given: take positions and lengths from Left, Top, Width and Height, and use Sc(n) for a length that scales with the widget.](images/widget-fixed-coordinates-error.png)

Write `HMI_FillRect(Left, Top, Width, Height, ...)` instead, and `Sc(20)` for a length that must look like 20 at natural size.

#### Drawing must stay inside the box

A widget that draws past its box would cover its neighbours on a screen. The preview measures what the widget draws and warns when it reaches past the box:

![A widget drawing a circle twice the size of its box, with the warning Badge draws outside its box (24 lu to the left, 24 lu to the right, 24 lu above, 24 lu below)](images/widget-outside-box-warning.png)

Here the circle's radius is `Width` instead of `Width / 2`. The warning says on which sides and by how much, so the fix is usually obvious.

---

### Making a widget interactive

A widget can react to touch and report it, so screens can act on it. For example, a tile that reports a press:

```st
FUNCTION_BLOCK PressTile EXTENDS HmiElement
  VAR_INPUT
    Text : STRING(32) := 'Press';
  END_VAR
  VAR_OUTPUT
    Pressed : BOOL;
    Clicked : BOOL;
  END_VAR
  METHOD PROTECTED OVERRIDE TakesInput : BOOL
    TakesInput := TRUE;
  END_METHOD
  METHOD PROTECTED OVERRIDE NaturalWidth : DINT
    NaturalWidth := 120;
  END_METHOD
  METHOD PROTECTED OVERRIDE NaturalHeight : DINT
    NaturalHeight := 48;
  END_METHOD
  METHOD PROTECTED OVERRIDE Input : BOOL
    Clicked := FALSE;
    IF HMI_PtrPressed() AND PointerOver() THEN
      Pressed := TRUE;
      HMI_PtrConsume();
      Input := TRUE;
    ELSIF Pressed AND NOT HMI_PtrDown() THEN
      Pressed := FALSE;
      Clicked := PointerOver();
    END_IF;
  END_METHOD
  METHOD PROTECTED OVERRIDE Draw : BOOL
    HMI_FillRect(Left, Top, Width, Height, Sc(8), SEL(Pressed, COLOR.Accent, HMI_Alpha(COLOR.Accent, 75)));
    HMI_TextBox(Left, Top, Width, Height, Text, Sc(16), HMI_FONT#Bold, HMI_ALIGN#Center, HMI_VALIGN#Middle,
      COLOR.OnAccent);
    Draw := TRUE;
  END_METHOD
END_FUNCTION_BLOCK
```

- `TakesInput` returning TRUE tells the screen this widget handles touch.
- `Input` runs every frame. It reads the pointer, and `HMI_PtrConsume()` keeps the press from reaching widgets underneath.
- **Clicked** is TRUE for one frame when the press is released on the widget. Screen code uses it like a library button's: `IF Tile1.Clicked THEN ... END_IF;`.

To let a widget change a variable, follow the convention the editor recognises: a main input **Value**, plus outputs **Changed** (TRUE for one frame) and **NewValue** (the value the operator chose). A screen that binds a variable to such a widget writes NewValue back to the variable whenever Changed is TRUE. See [Widget reference](widget-reference).

---

## Sharing widgets

Widget blocks belong to the project. To use the same widgets in several projects, or to give them to others, put them in a library project: its **+** menu also offers **Widget**, and every project that uses the library gets the widgets. See [Creating a library](../library-manager/creating-a-library).
