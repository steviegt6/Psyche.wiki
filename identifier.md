# Identifier
The `Identifier` class, located [here](https://github.com/Steviegt6/Psyche/blob/devel/source/fnf/psyche/content/Identifier.hx), is a simple structure used for providing a unique, string-comparable way to identify content. It is a string lexer, akin to Minecraft's ID system (`mod_name:mod_content`, an example would be `minecraft:stone`).

## Identification
Identifiers hold two special fields, `namespace` and `content`. These are set in the object's constructor (the `new` method), and cannot be changed afterward.

Equality operators are overridden in this class, meaning you can directly compare Identifiers with one another.

If you want like to compare an Identifier with a string, use the `toString` method.

```haxe
var id1:Identifier = new Identifier("mod", "one");
var id2:Identifier = new Identifier("mod", "two");

id1 == id2 //> false
id1 == id1 //> true
id1 == "mod:one" //> false
id2 == "mod:one" //> false
id1.toString() == "mod:one" //> true
id2.toString() == "mod:one" //> false
```

Alternatively, you can also parse a string into an Identifier using the `parse` method:
```haxe
var id:Identifier = Identifier.parse("mod:one");

// if you want safety while parsing, you tryParse
var result:ParseResult<Identifier> = Identifier.tryParse(yourString);
if (result.successful)
{
    // use result.value now
}
```