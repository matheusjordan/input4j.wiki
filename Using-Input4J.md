# The instalation is simple? The use is more!

In 1.5 version I have added OInput (Object input),
and now you have 2 ways to read your keyboard data!

**1 - Import Input and use these input values:**

import:

`import org.input4j.Input`
 
using:

`String name = Input.Str("Type your name: ")`

or

**2 - Create an OInput (Object Input)**

import:

`import org.input4j.Input`

create object:

`OInput input = new OInput();`
 
using:

`String name = input.Str("Type your name: ")`

### Use these functions to read your values with Input or Oinput
.Str("Your String menssage here: ");

.Char("Your Character menssage here: ");	

.Double("Your Double menssage here: ");

.Float("Your Float menssage here: ");

.Long("Your Long menssage here: ");

.Int("Your Integer menssage here: ");	

.Bool("Your Boolean menssage here: ");

#### OBS:
#### 1 - Menssage text and input data is mandatory!
#### 2 - .Char function only read the first Char of the value
#### 3 - .Bool function can read any True String format, like: TRUE, true, tRUe...