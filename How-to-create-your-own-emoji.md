Creating an emoji is quite easy. There are two types of emojis you're able to create; Ungrouped and Grouped emojis. Grouped emojis are emojis nested inside of a group, where as an ungrouped emoji is not nested inside of anything.

```yml
group-one:
    group-two:
        heart:
            emoticon: ':<3:'
            emoji: '&c❤'
music:
    emoticon: ':music:'
    emoji: '&9♬'
```
In the example above there are two emojis, one grouped, and the other ungrouped. The heart emoji is nested into the `group-one` and `group-two` group, hence the permission node for this emoji would be `chatemojis.use.group-one.group-two.heart`. On the other hand, the music emoji is not nested, and therefore the permission node for this emoji would be `chatemojis.use.music`.

# Emojis with Regular Expression
If you want to create an emoji and allow for pluralization of a word or typos to be made (for example), you can do so by using regular expressions. Appending a `regex` key to the emoji with the regular expression surrounded by `/` on both sides to make it valid and readable to the plugin. Finally if you want your regular expression to be case-insensitive you can append a lowercase `i` behind the last `/`.
```yaml
example:
    emoticon: ':example:'
    regex: '/:examples?:/'
    emoji: '&c&lEMOJI'
```
The example above will create an emoji, and when a match is found (in this case, it must be `:example:`, or `:examples:`), it will replace this with `&c&lEMOJI`. Because this regular expression does not end with an `i`, it will be case-sensitive, meaning `:Example:` wouldn't work.

**Case-insensitive Regular Expression**
```yaml
example:
    emoticon: ':example:'
    regex: '/:examples?:/i'
    emoji: '&c&lEMOJI'
```
The example above will allow any capitalization combination to be a valid emoticon and is valid for replacement. `:EXamPlEs:` will be replaced to `&c&lEMOJI`.

**Regular Expression Grouping**
If you'd like to maintain the capitalization of what the user initialy put, you can do so by making it case-insensitive and capture the group with round brackets. Using `$<group-id>` for the corresponding group.
```yaml
example:
    emoticon: ':example:'
    regex: '/:(examples?):/i'
    emoji: '&c&l$1'
```
In the example above, any capitalization combination is valid. `:ExAmplE:` will be replaced to `&c&lExAmplE`

# Using multiple emoticon inputs
If you're less experiences with regular expression, having multiple emoticon inputs is another valid option you can use. If the message contains one of the emoticons in the array list, it will be considered valid and replaced with the emoji. These emoticons will be joined by a `|` separator (OR in regular expression) and captured in a group and is case-insensitive.
```yaml
example:
    emoticon: [ ':example:', ':examples:' ]
    emoji: '&c&lEMOJI'
```
The example above's pattern will look like the following: `/(:example:|:examples:)/i` meaning you can still use `$1` in the emoji for replacement. Capitalization does not matter in this case as it's case-insensitive. `:ExamplE:` would be replaced to `&c&lEMOJI`, and if the emoji was `&c&l$1`, `:ExamplE:` would be replaced to `&c&lExamplE`.

# Using multiple emoji outputs
If you want to have multiple possible emoji outputs, you can change the `emoji` to a list of string, with all possible outputs. The plugin will automatically select a random emoji and replace the emoticon with it.
```yaml
example:
    emoticon: `:example:`
    emoji: [ '&c&lEMOJI', '&a&lEMOJI_TWO' ]
```
The example above will have a 50% chance of replacing `:example:` with `&c&lEMOJI` and a 50% chance of replacing it with `&a&lEMOJI_TWO`.

# Conclusion
You can group emojis by nesting them, which will determine the permission node of the emoji. You're able to use regular expression to determine what emoticons are valid. You're able to use multiple emoticons input as well as multiple emoji outputs. You're able to combine all of these together and still have it work perfectly fine.