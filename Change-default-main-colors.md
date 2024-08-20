Since version [5.5.1 - Revision 113](https://github.com/MacWarrior/clipbucket-v5/commit/bb5924d4f31c00e74328ee51eb2445afcc2d1de4), you can specify custom CSS from Admin area > Website configurations > Interfaces > General

Here is a CSS example to change default main colors : 
```css
html,
html.dark,
html.light{
    --color-main-01 : red;
    --color-main-02 : white;
}
```