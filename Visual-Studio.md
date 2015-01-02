### Regex
In Vs2012+
Capture groups are defined as something inside of ()
These are then referenced in order via $1, $2

[example on stack overflow](http://stackoverflow.com/questions/17194009/how-do-you-reference-a-capture-group-with-regex-find-and-replace-in-visual-studi)

For example:
Find `something\[(\d+)\]`
Replace `something()[$1]`