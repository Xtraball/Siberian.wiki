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

### Layout 9 (Left menu)

![](http://pix.slic.it/p/7b8)

```css
.layout {
    ul.items li {
        height: 50px !important;
        img {
            float: left !important;
            margin-left: 4px;
        }
        p {
            line-height: 28px !important;
            height: 28px !important;
            text-align: left !important;
            text-indent: 8px;
        }
    }
}
```