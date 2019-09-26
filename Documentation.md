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

### Button
Adds a button.  The `id` is used in the returned `Properties`.

    .button("Send") // Uses "submit" as id
    .button("my-id", "Do Something")

**Methods**

* 'confirm(String message, String question)`
When the button is clicked a Yes/No box is shown for confirmation.  `question` is the title of the box, `message` is the text inside the box.

* 'hover(String text)`

### Entry
Add a text input.  There are two methods available for this element, `id` is used in the returned `Properties`, `value` is optional pre-filled text, and `maxChars` limits the characters allowed.

    .entry("my-id", 10)
    .entry("my-id", "Editable text", 25)

**Methods**

* `onEnter(String command)`
When the Enter key is pressed whilst in the `entry` box, this is sent as if it was the id of a pressed button.  (See `com\wurmonline\server\questions\ItemCreationQuestion.class` for a usage example.)

Hover text
* 'hover(String text)`

## Conditionals and Loops

## Custom elements