# Images in Markdown

[link text](https://assets.marthastewart.com/styles/wmax-520-highdpi/d19/ft_halloween00mummy/ft_halloween00mummy_xl.jpg?itok=AuO7GkUn)

One way to ad images to markdown looks like this: 

`![foo][bar]`
 
`[bar]: /url`
 
That may seem hard to understand but check out this line of markdown I've embedded in "code blocks" to keep it from being rendered as an image:

`![interactimation][logo]`
  
`[logo]: https://cdn.glitch.com/95d403f5-4836-4f52-83ce-a43a613dc5c9%2FInterActiMationLogo_2048powerOf2.png?v=1559741303198 "Logo"`

Outside the code blocks (created above by adding an accent mark ``` at the beginning and end of each line) the markdown is interpreted as the image below  
(Be sure to keep reading after the ginormous picture!)  
 
![interactimation][logo]

That code has some advantages (see comments, bottom of the markdown for this page) and if you hover a mouse over this image you'll see the _title text_ (or _tooltip_) -which appears in the above code blocks in quotes, after the URL- is `Logo`  

And if you were viewing this with a text reader (this relates to issues of accessibility) it might read the _alt text_ -which appears in the first set of square brackets- `interactimation` out loud 

Unfortunately there's no really simple way of "styling" this image, making it much smaller, which I'd like to do... 

Code like this line of HTML:

`<img alt="interactimation" title="Logo" width="20%" align="right" src="https://cdn.glitch.com/95d403f5-4836-4f52-83ce-a43a613dc5c9%2FInterActiMationLogo_2048powerOf2.png?v=1559741303198">`  
`[Interactimation](http://interactimation.com)`

Renders like the image below:  
<img alt="interactimation" title="Logo" width="20%" align="right" src="https://cdn.glitch.com/95d403f5-4836-4f52-83ce-a43a613dc5c9%2FInterActiMationLogo_2048powerOf2.png?v=1559741303198"> 
Here the "alt" and "title" values are the same as in the markdown and any text I type in after that bit of HTML will wrap around it nicely -just a few more words because you never know how wide the browser may be *resize your browser and you should see the image size change) and anyway you wanto to be sure to see it wrap - a good time for some _Lorem ipsum_  
Join me again after the BOLD text peters out...

**Morbi ligula ligula, pharetra eget ullamcorper ut, fringilla eu velit. Vestibulum elementum commodo ligula, sit amet aliquam nisi dignissim id. Morbi scelerisque ipsum a quam fringilla efficitur. Ut ornare id nunc eu efficitur. Phasellus vel nunc vel erat interdum convallis. Etiam sodales quam ac sagittis volutpat. Curabitur risus magna, tempus a erat vel, vestibulum accumsan ex. Aenean maximus, magna quis mattis viverra, nibh tortor eleifend justo, sit amet blandit felis libero fringilla libero. Nulla facilisi. Donec feugiat metus et malesuada ultrices. Integer ex eros, porta vitae posuere vitae, laoreet ut arcu.**

----

[logo]: https://cdn.glitch.com/95d403f5-4836-4f52-83ce-a43a613dc5c9%2FInterActiMationLogo_2048powerOf2.png?v=1559741303198 "Logo"

[comment]: # (You may notice that this text does not appear in the rendered markdown document... This is one way of making a "comment" in markdown -and THIS comment is about how nice it is to have the above image reference HTML all at the bottom of the page with references only in the text.. Too bad about the whole resize thing)






