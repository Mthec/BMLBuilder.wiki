## BMLBuilder

Always start with a `BMLBuilder` object, use the `id` from the `Question` class, then finish with `.build()` to construct the final `String`.

I tend to keep mine in one chain, so use a String variable, however you can store the current stage in a variable as well.  Beware of reusing the same stage.

    String bml = new BMLBuilder(id)
        // add elements
        .build();

There is a second constructor that allows you to define horizontal/vertical scroll, the other constructor uses true for vertical and false for horizontal, and a first line of bold text (Wurm `Question` objects call this the question).

    public BMLBuilder(int id, boolean vertical, boolean horizontal, String question)

## Elements
BML elements all inherit from the `BML` class to allow chaining of elements.  Some elements also have extra methods.

### Text
Adds a line of text.  Subsequent `text` calls will start a new line.

    .text("This is my text.")

**Methods**

Font style
* `bold()`
* `italic()`
* `bolditalic()`

Colours
* `color(short r, short g, short b)`
* `safe()` - green
* `warning()` - yellow
* `error()` - red

Alignment
* `center()`

Hover text
* 'hover(String text)`

## Conditionals and Loops

## Custom elements