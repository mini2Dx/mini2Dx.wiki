**This documentation is for 1.8.x or above. For 1.3.x, see [here](https://github.com/mini2Dx/mini2Dx/wiki/UiElements-1.3.0). For 1.4.x to 1.7.x, see [here](https://github.com/mini2Dx/mini2Dx/wiki/UiElements-1.4.0)**

## UI elements

All ui elements extend the [UiElement](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/UiElement.html) class. The following UI elements are currently supported by the framework:

* [AnimatedImage](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/AnimatedImage.html)
* [Button](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Button.html)
* [Checkbox](http://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Checkbox.html)
* [CustomUiElement](http://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/CustomUiElement.html)
* [Image](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Image.html)
* [Label](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Label.html)
* [ProgressBar](http://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ProgressBar.html)
* [RadioButton](http://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/RadioButton.html)
* [ScrollBox](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ScrollBox.html)
* [Select](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Select.html)
* [Slider](http://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Slider.html)
* [TabView](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/TabView.html)
* [Tab](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Tab.html)
* [TextBox](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/TextBox.html)

There are also two utility classes for working with Buttons that contain a Label or Image:
* [ImageButton](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/ImageButton.html)
* [TextButton](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/TextButton.html)

On top of these elements, there is a layout element for structuring the UI.

* [Div](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Div.html)
* [FlexRow](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/FlexRow.html)

Finally, to add your elements to the [UiContainer](https://github.com/mini2Dx/mini2Dx/wiki/UiContainer), you must use a Container:

* [Container](https://mini2dx.org/javadoc/1.9.2/org/mini2Dx/ui/element/Container.html)

## Loading UIs through XML

To simplify creating your UIs, all elements can be loaded and saved using ```Mdx.xml```. The following example shows an AlignedModal which contains two Rows that have a TextButton each.

Note: the root element must always be called **data**.

```xml
<?xml version="1.0"?>
<data id="startGameModal" x="0" y="0" width="320" height="280">
    <visibility>VISIBLE</visibility>
    <children length="2">
    	<value class="org.mini2Dx.ui.element.FlexRow" id="newGameRow">
            <visibility>VISIBLE</visibility>
            <children length="1">
                <value class="org.mini2Dx.ui.element.TextButton" id="newGameButton">
            	    <visibility>VISIBLE</visibility>
            	    <flexLayout>flex-column:xs-12c</flexLayout>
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
    	<value class="org.mini2Dx.ui.element.FlexRow" id="quitGameRow">
            <visibility>VISIBLE</visibility>
            <children length="1">
                <value class="org.mini2Dx.ui.element.TextButton" id="quitGameButton">
            	    <visibility>VISIBLE</visibility>
            	    <flexLayout>flex-column:xs-12c</flexLayout>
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
Container container = Mdx.xml.fromXml(Gdx.files.internal("startgamemodal.xml").reader(), Container.class);
uiContainer.add(container);
```

If you want to call methods on the UI elements, you look look them up by their ID.

```java
TextButton newGameButton = (TextButton) modal.getElementById("newGameButton");
```

Information on what XML fields are supported by different UiElements can be found on the [UiElements XML wiki page](https://github.com/mini2Dx/mini2Dx/wiki/UiElements-XML).