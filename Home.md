Get the app from Windows Store:

[.Cowsay](https://www.microsoft.com/en-us/p/cowsay/9n624mcdj0cv)

See inspiration here: [Cowsay Wiki](https://en.wikipedia.org/wiki/Cowsay)

This application uses "**.cowsay.exe**" as execution alias on Windows 10 PCs.

For all parameters please read [Command Parameters](https://github.com/hereafter/cowsay.uwp/wiki/Command-Parameters)

# Windows 10 GUI

![GUI](https://github.com/hereafter/cowsay.uwp/blob/wiki/images/overview.png)

# Command Examples 

`.cowsay "You are only young once, but you can stay immature indefinitely."
`

![example #1](https://github.com/hereafter/cowsay.uwp/blob/wiki/images/example1.png)

And using the parameter **-f** followed by tux, one can replace the cow with other beings, such as Tux, the Linux mascot,
and **-o** use bubble thoughts.

`
.cowsay "You have Egyptian flu: you're going to be a mummy." -f tux -o
`

![example #2](https://github.com/hereafter/cowsay.uwp/blob/wiki/images/example2.png)

Put some text onto Windows clipboard.


`echo text from clipboard | clip.exe
`


then use **-paste** switch to create use what is on Windows clipboard


`
 .cowsay -paste -f milk
`

![example #3](https://github.com/hereafter/cowsay.uwp/blob/wiki/images/example3.png)


if you want the ascii art to be copied back to Windows clipboard,
use switch **-copy**

`.cowsay "hello" -copy -y`


no windows will display the output, instead paste the output into a text editor
to see.


![example #4](https://github.com/hereafter/cowsay.uwp/blob/wiki/images/example4.png)

