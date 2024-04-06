# Welcome to the LightJson wiki!

LightJson is a minimalist JSON library designed to allow developers to easily encode and decode JSON messages without having to first define classes representing structure of the message.
In fact, you do not need to know the structure of a JSON message to parse it with LightJson.
You can parse and JSON message into an object representation and then query that object to discover the structure of the message on-the-fly.

# What is JSON?

[**JSON** (JavaScript Object Notation)][wiki_json] is a lightweight data-interchance format created by [Douglas Crockford][wiki_douglas_crockford] in the early 2000s.
The format is based on JavaScript's literal notation; which makes it relatively easy for humans to read and write.

JSON is a standard language defined by [ECMA-404][ecma_404].
However, before the standard was published [json.org](https://www.json.org) was the authority on the format and is the technical reference used for the design of LightJson.

JSON supports these data types: _boolean_, _number_, _string_, _object_, and _array_.

[wiki_json]: https://en.wikipedia.org/wiki/JSON
[wiki_douglas_crockford]: https://en.wikipedia.org/wiki/Douglas_Crockford
[ecma_404]: https://www.ecma-international.org/publications-and-standards/standards/ecma-404/