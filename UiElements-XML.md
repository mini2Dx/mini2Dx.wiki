**This documentation is for 1.8.0 or above. For 1.4.x to 1.7.x, see [here](https://github.com/mini2Dx/mini2Dx/wiki/UiElements-XML-1.4.0). For 1.3.x, see [here](https://github.com/mini2Dx/mini2Dx/wiki/UiElements-XML-1.3.0)**

The following shows all XML tags available for UiElements. For information on how to load/save UiElements with XML see the [UiElements page](https://github.com/mini2Dx/mini2Dx/wiki/UiElements).

## Common in all elements

The following tags are available in every UiElement.

```xml
<!-- Sets the visibility: HIDDEN, VISIBLE, NO_RENDER --->
<visibility>HIDDEN</visibility> 

<!-- Sets the theme style id -->
<styleId>default</styleId> 

<!-- Sets the layer to render the element on -->
<zIndex>0<zIndex> 
```

Additionally every UiElement can have the id, x, y, width and height attributes:

```xml
<value class="org.mini2Dx.ui.element.FlexRow" id="startGameModal" x="0" y="0" width="320" height="280">
```

## Common in all parent elements

For any [ParentUiElement](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ParentUiElement.html) implementation the following tags are also available in addition to the above common tags.

```xml
<!-- (OPTIONAL) Sets layout rules. Can use flex-column, flex-row, flex-column-reverse, flex-row-reverse, flex-center -->

<flexLayout>flex-column:xs-12c</flexLayout>

<!-- (OPTIONAL) Sets the child elements of the element -->
<children length="1">
    <value class="org.mini2Dx.ui.element.TextButton" id="elementIdHere">
        <!-- element content here-->
    </value>
</children>
```

## Div

[Div](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Column.html) is the default implementation of [ParentUiElement](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ParentUiElement.html).

## Button

[Button](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Button.html) is an implementation of [ParentUiElement](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ParentUiElement.html).

```xml
<!-- (OPTIONAL) Sets if the button is enabled -->
<enabled>true</enabled>
```

## Image

```xml
<!-- (REQUIRED) The texture to fetch from the AssetManager, or if using an atlas, the atlas name to lookup -->
<texturePath>example.png</texturePath>

<!-- (OPTIONAL) The name of the atlas to fetch from the AssetManager -->
<atlas>example.atlas</atlas>

<!-- (OPTIONAL) True if the image should scale proportionally to fill the parent's width -->
<responsive>true</responsive>

<!-- (OPTIONAL) True if the texture should rendered flipped horizontally -->
<flipX>false</flipX>

<!-- (OPTIONAL) True if the texture should rendered flipped vertically -->
<flipY>false</flipY>
```

## ImageButton

[ImageButton](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ImageButton.html) is a utility implementation of [Button](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Button.html) and has the same XML properties. Requires an Image child element.

## Label

```xml
<!-- (OPTIONAL) The text of the label -->
<text>Hello, world!</text>

<!-- (OPTIONAL) The horizontal alignment of the text; LEFT, CENTER or RIGHT -->
<horizontalAlignment>LEFT</horizontalAlignment>

<!-- (OPTIONAL) True if the width of the label should fill the parent's width, false if the width should match the text width -->
<responsive>true</responsive>

<!-- (OPTIONAL) The TextAnimation to use for rendering -->
<textAnimation></textAnimation>
```

## ProgressBar

```xml
<!-- (OPTIONAL) Sets minimum value; defaults to 0 -->
<min>0</min>

<!-- (OPTIONAL) Sets maximum value; defaults to 100 -->
<max>100</max>

<!-- (OPTIONAL) Sets the progress bar's current value, defaults to 0 -->
<value>0</value>

<!-- (OPTIONAL) Sets layout rules -->
<layout>xs-12c</layout>
```

## FlexRow

[Row](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/FlexRow.html) a child class of [Div](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Div.html) and has the same XML properties.

## ScrollBox

[ScrollBox](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ScrollBox.html) is an implementation of [ParentUiElement](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ParentUiElement.html).

```xml
<!-- (OPTIONAL) The scroll speed with the scroll up/down buttons are clicked -->
<scrollFactor>0.005</scrollFactor>

<!-- (OPTIONAL) The max height of the ScrollBox in pixels -->
<maxHeight>192</maxHeight>
```

## TabView

```xml
<!-- (OPTIONAL) Sets the tabs elements of the TabView -->
<tabs length="1">
    <value class="org.mini2Dx.ui.element.Tab" id="tabIdHere">
        <!-- tab content here-->
    </value>
</tabs>

<!-- (OPTIONAL) Sets layout rules for the tab buttons -->
<tabButtonLayout>flex-column:xs-12c</tabButtonLayout>
```

## Tab

[Tab](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Tab.html) is an implementation of [ParentUiElement](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ParentUiElement.html).

```xml
<!-- (OPTIONAL) The name to display for the tab -->
<title>Tab 1</title>

<!-- (OPTIONAL) The icon to display for the tab -->
<iconPath>texture.png</iconPath>
```

## TextBox

```xml
<!-- (OPTIONAL) Sets if the textbox is enabled -->
<enabled>true</enabled>

<!-- (OPTIONAL) True if the text should be masked with * characters during rendering -->
<passwordField>false</passwordField>

<!-- (OPTIONAL) Sets layout rules -->
<flexLayout>flex-column:xs-12c</flexLayout>
```

## TextButton

[TextButton](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/TextButton.html) is a utility implementation of [Button](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Button.html) and has the same XML properties. Requires a Label child element.