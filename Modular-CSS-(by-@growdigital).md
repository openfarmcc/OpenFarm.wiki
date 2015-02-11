*I'm dumping this here because I keep on having to search the slack history for it.* - Simon

Modular CSS abstracts CSS functionality into re-usable classes. It also plays nicely with folder structure and style guide. 

## Re-usable CSS

Only use classes, not IDs. And keep the specificity as flat as possible. For example, style a button with:

```
.Button          { border-radius: 3px; }
.Button--primary { background-color: blue; }
```

This means you can style all sorts of HTML:

```
<input class="Button" type="submit">
<button class="Button">PushMe</button>
<a class="Button" href="somewhereovertherainbow.html">I Am A Button</a>
```

For a label plus the accompanying input field, you'd have a file called `TextField.scss`. This would style all text fields, along with their labels. The **component** is `.TextField`, a component **modifier** is `.TextField--special`, and a component **descendant** would be `.TextField-label`:

```
.TextField          { background-color: yellow; }
.TextField--special { outline: 10px dotted red; }
.TextField-label    { display: inline-block; margin-right: 3px; }
.TextField-input    { display: inline-block; }
```

The HTML would look something like:
```
<div class="TextField TextField--special">
  <label class="TextField-label">Name</label>
  <input class="TextField-input" type="text">
</div>
```

## Folder structure

Using [Sass globbing](https://github.com/chriseppstein/sass-globbing) means that the individual CSS modules can be organised in some sensical way. Currently, I divide up modules into `Components` (big blocks that are made up of other modules), `Graphics` (the 'look and feel' elements), Objects (the layout and positioning parts) and `UI` (form elements, buttons, navigation, widgety things). 

```
── modules
   ├── Components
   │   └── Header
   │     └── Header.scss
   ├── Graphics
   │   └── Branding
   │     └── Branding.scss
   │   └── Icon
   │     ├── Icon.scss
   │     └── menu.svg
   ├── Objects
   │   └── Media
   │     └── Media.scss
   ├── UI
   │   └── forms
   │     └── TextField
   │       └── TextField.scss
   └── app.scss
```

The beauty of this method is that it's easy to find stuff. You want style a new button style? `Button.scss` in your favourite text editor.

## Style guide

It also means that is a relative breeze to generate a style guide app **from the directory structure itself**. It also means that if the directory structure doesn't fit, you can move and rename directories with relative impunity.

## Further reading

* [CSS Wizardry](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)
* [SUIT CSS](https://suitcss.github.io/)
* [BEM](http://bem.info/)
* [OOCSS](http://oocss.org/)
