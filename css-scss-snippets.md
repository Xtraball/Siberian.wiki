### Colorize slider page for layouts

![](http://pix.slic.it/p/7b4)

```css
.layout {
    .slider-pager {
        background-color: $homepage-custom-bg;
    }
    .slider-pager-page {
        color: darken($homepage-custom-bg, 25%);
        &:active {
            color: lighten($homepage-custom-bg, 25%);
        }
    }
}
```