**This documentation is for 1.4.x to 1.7.x. For 1.3.x, see [here](https://github.com/mini2Dx/mini2Dx/wiki/UiElements-1.3.0). For 1.8.x or above, see [here](https://github.com/mini2Dx/mini2Dx/wiki/UiElements)**

## UI elements

All ui elements extend the [UiElement](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/UiElement.html) class. The following UI elements are currently supported by the framework:

* [Button](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Button.html)
* [Checkbox](http://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Checkbox.html) (1.5.0 or above)
* [Image](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Image.html)
* [Label](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Label.html)
* [ProgressBar](http://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/ProgressBar.html)
* [RadioButton](http://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/RadioButton.html) (1.5.0 or above)
* [ScrollBox](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/ScrollBox.html)
* [Select](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Select.html)
* [Slider](http://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Slider.html) (1.5.0 or above)
* [TabView](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/TabView.html)
* [Tab](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Tab.html)
* [TextBox](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/TextBox.html)

There are also two utility classes for working with Buttons that contain a Label or Image:
* [ImageButton](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/ImageButton.html)
* [TextButton](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/TextButton.html)

On top of these elements, there are layout elements for structuring the UI.

* [Column](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Column.html) (can be set to width of multiple columns)
* [Row](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/Row.html)

Finally, to add your elements to the [UiContainer](https://github.com/mini2Dx/mini2Dx/wiki/UiContainer), you must use one of the following:

* [AbsoluteContainer](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/AbsoluteContainer.html)
* [AbsoluteModal](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/AbsoluteModal.html)
* [AlignedModal](https://mini2dx.org/javadoc/1.7.14/org/mini2Dx/ui/element/AlignedModal.html)

The difference between a Modal and a Container is that a Modal can have navigation and hotkeys attached to it.

## Loading UIs through XML

To simplify creating your UIs, all elements can be loaded and saved using ```Mdx.xml```. The following example shows an AlignedModal which contains two Rows that have a TextButton each.

Note: the root element must always be called **data**.

```xml
<?xml version="1.0"?>
<data id="startGameModal">
    <visibility>VISIBLE</visibility>
    <verticalAlignment>BOTTOM</verticalAlignment>
    <horizontalAlignment>CENTER</horizontalAlignment>
    <children length="2">
    	<value class="org.mini2Dx.ui.element.Row" id="newGameRow">
            <visibility>VISIBLE</visibility>
            <children length="1">
                <value class="org.mini2Dx.ui.element.TextButton" id="newGameButton">
            	    <visibility>VISIBLE</visibility>
                    <children length="1">
                        <value class="org.mini2Dx.ui.element.Label">
                            <visibility>VISIBLE</visibility>
                            <text>New Game</text>
                            <horizontalAlignment>CENTER</horizontalAlignment>
                        </value>
                    </children>
            	</value>
            </children>
        </value>
    	<value class="org.mini2Dx.ui.element.Row" id="quitGameRow">
            <visibility>VISIBLE</visibility>
            <children length="1">
                <value class="org.mini2Dx.ui.element.TextButton" id="quitGameButton">
            	    <visibility>VISIBLE</visibility>
                    <children length="1">
                        <value class="org.mini2Dx.ui.element.Label">
                            <visibility>VISIBLE</visibility>
                            <text>Quit Game</text>
                            <horizontalAlignment>CENTER</horizontalAlignment>
                        </value>
                    </children>
            	</value>
            </children>
        </value>
    </children>
</data>
```

This can then be loaded using standard ```Mdx.xml``` calls.

```java
AlignedModal modal = Mdx.xml.fromXml(Gdx.files.internal("startgamemodal.xml").reader(), AlignedModal.class);
uiContainer.add(modal);
```

If you want to call methods on the UI elements, you look look them up by their ID.

```java
TextButton newGameButton = (TextButton) modal.getElementById("newGameButton");
```

Information on what XML fields are supported by different UiElements can be found on the [UiElements XML wiki page](https://github.com/mini2Dx/mini2Dx/wiki/UiElements-XML).