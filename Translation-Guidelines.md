# Translation guidelines
So you want to contribute making Xyn more accessible? **Awesome!**

We ***really*** appreciate your effort and enthusiasm!!

Here's a few guidelines to ensure your translation gets implemented smoothly into Xyn.

## Formatting
We love JSON, and you probably do too... right..?

Anyways! Translation files contains a bit of text between these `{}`, this is **VERY** important!

DO NOT under any circumstances, modify the text there, as those are placeholders for variables.

However you CAN modify their positioning to suit your target language. For example!

🟢 Original string:
```json
"dice.embed.title":"**{username}** rolled a **{result}!**"
```
[Example bot output]: "**Dorkreamer** rolled a **7!**"

✅ Valid modification:
```json
"dice.embed.title":"**{result}** was rolled by **{username}!**"
```
[Example bot output]: "**7** was rolled by **Dorkreamer!**"

❌ Invalid modification:
```json
"dice.embed.title":"**{side}** was rolled by **{stinky user}!**"
```
[Example bot output]: "**{side}** was rolled by **{stinky user}!**"

As shown by the examples above, modified placeholders do not get transformed into the variables we need!

### Naming
This primarily applies to module developers!

To make translating easier, we strongly recommend following our naming convention for string codes. Let’s use the previous string as an example:
```json
"dice.embed.title"
```

Breakdown:
- **Command:** /dice
- **Part of command:** Embed
- **More relevant information:** Title

The 3rd element and beyond are optional, used to differentiate strings related to the same command

Here's another useful example of the same command having different parts:
```json
"modifier.enabled":"{modifier} is **Enabled**",
"modifier.disabled":"{modifier} is ***Disabled***",
"modifier.resquest_reason":"Created for /modifier, requested by {username}"
```
This approach makes things easier for both developers and translators!

### Markdown
Markdown in translations is bound to [Discord's Markdown support](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline)

A interesting perk of code blocks that wasn't explored on the article above is syntax highlighting!

( Which can be used to color text by the way ;) )

Simply type the language you want syntax highlighting for right after ` ``` `

For example:
``` 
```python
print("hello!") 
```
Will look like this:
```python
print("hello!")
```
Actually... like this to be exact.

![Like this to be exact...](https://github.com/user-attachments/assets/59533c83-9d95-483a-b326-da24758430ec)

### Escape characters
Here's a few escape characters that will help you **a LOT!**
- `\"` Double quote inside a string.
- `\\` Backslash.
- `\n` Breaks a line (New line).

## Translation submissions
To submit your hard work, simply fork Xyn and [create a pull request](https://github.com/Xyn-Development-Team/Xyn/pulls) with the new language files on it.

You can do that also to request changes such as corrections or new translated strings.

## Feedback welcome
We value your input! If you have suggestions for improving the translation process, please share your thoughts!