Eve.UI (hereinafter, UI system) uses Controls placed in a tree-like hierarchy to describe the actual user interface. The UI system is strictly clipping, which means, that any part of a child element that happens to be outside of the parent control, is not rendered (i.e. clipped).

# Positioning & Sizing
Both positioning and sizing of any generic control are governed by three properties: `Position`, `Size` and `Origin`.

`Position` and `Size` are of type `LayoutUnit` which contains two properties:
- `Relative`: Vector2 denoting an amount of pixels relative to the parent (ex. 0.5)
- `Absolute`: Vector2 denoting an absolute amount of pixels (ex. 5)
 
So for example, if you want to position an element in the center, and then offset it the top right corner by 5 pixels, you could set your position to `Relative: (0.5, 0.5); Absolute: (-5, -5)`. It is important to notice that setting your element's position to just `Relative: (0.5, 0.5)` will not position it in the center *visually*, because that positions the control's *origin point*, and by default it is set to the element's top right corner (aka (.5,.5)). Therefore, to position an element perfectly in the center of its parent control, one must set the properties as such:

- Position: `Relative: (0.5, 0.5)`
- Origin: `(0.5, 0.5)`

# Hierarchy & Rendering
Elements are placed inside a `UIGroup`, which handles the actual rendering and event capturing. `UIGroup` allows for a single root control (generally advised to set that to a full-size transparent panel), which then can contain as many children as you desire.

Each control has three methods related to rendering: `GetRenderTarget()`, `DrawControl()` and `DrawControlTop()`. The rendering starts by generating an element's texture and then drawing with `DrawControl()` on it. Then, we get all of the children's textures (via `Children[n].GetRenderTarget()`) and render them on that texture, then we finish it all with a final call to `DrawControlTop()` which renders on top of everything. After that we store that texture in `Control.LocalRenderTarget` which we return when `GetRenderTarget()` is called. The whole drawing process is done again whenever `Control.NeedsRedraw` gets set to `true`. Usually, in custom controls, you only have to override `DrawControl()` and `DrawControlTop()`, but if you're overriding `GetLocalTarget()`, remember to handle the redrawing logic.

You may issue element redrawing by calling `RequestRedraw()` which propagates that signal upstream, up to the root element (therefore, the whole path from root element to the current one will be redrawn, while the sibling nodes will remain intact).

Adding children is done via a chaining method `WithChildren<T>()`, which properly sets the Parent and Children properties everywhere **(do not set Parent or Children manually)**.

## Observables
`Observable<T>` is a simple class, which fires `Observable.Updated` event when `Observable.Value` is set. That can be intentionally avoided via `Observable.QuietSet()`. In the UI system, properties that are related to rendering (Position, Size, Origin) are wrapped in Observable class, which already has a special event handler attached: whenever one of these properties is changed, the handler invokes `RequestRedraw()`.

If you have an instance of `Observable<T> instance` and you want to make it redraw an element when updated, use the following syntax:

```cs
Observable<T> a = yourControl.GetLocalObservable(a);
```

That method, `GetLocalObservable()` creates a new observable with an already existing redraw handler.

**Beware of a common pitfall!**:
Whenever you have stacked observables, for example, `Observable<Observable<Control>> a`, remember that
```cs
a = new Control();
```
will **reset** all the input handlers attached to the inner `Observable<Control>`.

# Event Handling
Events are captured by a static class `InputController`, which is listened to by any instance of `UIGroup`, which then propagates these events down the hierarchy.

Mouse events are *positional*, meaning that they propagate only to the controls, whose bounding boxes intersect with the mouse position. The mouse event "travels" down the tree to that element, invoking *tunnelling* handlers: any parent controls, which listen to tunnelling events, may "intercept" the event and consume it before it reaches the destined element (useful for overlays and pop-ups). When it reaches the element it, the event starts "bubbling": it triggers the final element's bubbling event, then goes upstream, back to the root element (unless it was consumed by the final element of course). Bubbling is useful for fallback behavior, for example clicking on a disabled button will do nothing, however, if that button is situated in a draggable element, it will trigger the dragging, since the event was not consumed by the button, but managed to bubble to the parent. You can find `HandleInputTunnelling()` and `HandleInputBubbling()` methods inside `Control` class.

## Modals
You can add any element to a modal list of a group, which means that the element will receive the input, even if the mouse is not hovering it. Note that even if a modal consumes the event (which means it will not even start to propagate down the hierarchy), it will still trigger all of the other modals.

## Input Modules
Some common behavior is stored inside *input modules*, for example dragging and clicking in `DragInputModule` and `ClickInputModule` respectively. Input modules got their own input handlers (both bubbling and tunnelling), which are updated in the base implementations of `HandleInputTunnelling()` and `HandleInputBubbling()` (so don't forget to call the base methods when overriding)

# Composite Controls
Composite controls are predefined hierarchical relationships between controls, which can be easily cloned and instantiated. For example a button is a simple panel (with a tunnelling click input module attached) with a label placed inside. This information is situated in a `ButtonFactory`, which, when instantiating, can be altered: for example, replacing a `Label` with your custom control. After you've created your factory, you are able to get a blueprint from that factory, via `GetBlueprint()`. Blueprint contains all that information that you've set, and it can easily generate actual composite controls for you via `GetInstance()`. After you get your instance, you may actually change the filling of the composite control, for example a text that the label displays or the background color of the panel. Overall syntax for composite controls may look like this:

```cs
var myButton = new ButtonFactory(new Panel()).GetBlueprint().GetInstance();
```

Although, the most common button style is stored inside `ButtonFactory` as a static blueprint property, so you can get it like this:

```cs
var myButton = ButtonFactory.SimpleButton.GetInstance();
```

# Design Goals
Eve.UI aims to be a modular framework, where each sub-control is replaceable with your own. Every default rectangle must be replaceable with `TilePanel`, which supports rounded corners, every control can be extended with a "highlight-on-hover" modules, as to be able to suit everyone's individual needs and being able to achieve modern look without styling being set in stone, but rather being set as a styling guideline for users.