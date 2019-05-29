The common method for adding UI to your mini2Dx game is to use the mini2Dx-ui framework, however LibGDX's [Scene2D](https://github.com/libgdx/libgdx/wiki/Scene2d) is also supported by the Graphics class.

## Set Up

**Requires mini2Dx 1.3.0 or above**

First add the mini2Dx-ui dependency to your core project.

```gradle
project(":core") {
        ...
        dependencies {
                ...
                compile "org.mini2Dx:mini2Dx-ui:$mini2DxVersion"
                ...
        }
}
```

## Introduction

The principle behind mini2Dx-ui is to write your UI once and be capable of it working on every device with any input source and little code change. To achieve this, the UI framework uses a [responsive design pattern](https://en.wikipedia.org/wiki/Responsive_web_design) (though non-responsive UI is also supported). This is explained below.

## Pixel System

By default, all UI elements use a pixel coordinate system where you can configure the X, Y, width and height values of the elements.

## Grid Layout System

Alternatively, UI elements can use a flex layout system to order elements. The flex layout can be provided with a column size (where the screen is split into 12 columns) or a pixel size. Additionally, you can use different values based on the ScreenSize.

These [ScreenSize](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/layout/ScreenSize.html) values are defined as follows:

* XS - Extra small: 0px - 765px
* SM - Small: 768px - 991px
* MD - Medium: 992px - 1199px 
* LG - Large: 1200px - 1599px
* XL - Extra Large: 1600px+

Any UiElement that has a ```setFlexLayout()``` method can be set to a [FlexDirection](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/layout/FlexDirection.html) and column/pixel size. You can then specify different sizes based on the screen size. In the following example, the Div instance would take up the width of 4 columns on an XS screen, 3 columns on an MD screen and then 1 column on an XL screen. All child elements will follow the column flex direction order.

```java
Div div = new Div();
...
div.setFlexLayout("flex-column:xs-4c md-3x xl-1c");
```

However, the following must be noted:

* If no size rule for the current ScreenSize exists, the element will use the closest smaller screen size.

## Next steps

* [Creating a UiContainer](https://github.com/mini2Dx/mini2Dx/wiki/UiContainer)
* [Creating UiElements](https://github.com/mini2Dx/mini2Dx/wiki/UiElements)
