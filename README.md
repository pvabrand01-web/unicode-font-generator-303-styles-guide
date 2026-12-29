# Unicode Font Generator: 303 Styles, Coverage and the Box Problem

Unicode font styles are copyable characters, not font files. The count matters less than coverage: which letters, digits and accents each family actually includes.

## Coverage before count
A unicode font generator at https://cursivegenerator.info/unicode-font-generator/ previews 303 styles while you type. Type your exact words, because a family that looks complete on a sample can leave digits or accents plain in your line.

## Why boxes appear
Boxes mean the device cannot draw a character. The background in what is a unicode font at https://cursivegenerator.info/blog/what-is-unicode-font/ explains where these characters come from and why support differs by phone.

## Length surprises
Many styled characters use two UTF-16 units, so a styled line can hit a field limit sooner than it looks. For script specifically, unicode cursive text explained at https://cursivegenerator.info/blog/unicode-cursive-text-explained/ covers why script letters never truly join.

## Keep important words plain
Styled text may not be searchable and screen readers may announce Unicode names. Keep names and instructions in ordinary text nearby.
