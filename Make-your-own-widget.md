Widgets provide access to the variable items using java script code. They consist of Twig/html macros which can be augmentented by java script. You should place your own widgets in the dropins/widgets or pages/(yourpages)/widgets folder. Don't use the dropins/widgets folder if you are using the auto page generation function in smarthomeNG (plugin visu_smartvisu) with enabled widget handling since this plugin empties the folder first before putting smarthomeNG plugins widgets there.

## Simple Twig macros 
These widgets assemble standard widgets into combined visualisation elements. Here is a simple dimmer widget as example:

**The head describes the macro parameters for documentation purposes** 
```
/**  
* Standard dimmer with switching and dimming function  
*  
* @param {id=} unique id for this widget (optional)  
* @param {text=} name of the dimmer  
* @param {item} an item for switching  
* @param {item} an item for dimming  
* @param {value=0} the minimum value if the slider is moved to total left (optional, default: 0)  
* @param {value=255} the maximum value if the slider is moved to total right (optional, default: 255)  
* @param {value=5} step between two values (optional, default: 5)  
* @param {image=light_light} the pic for the 'on' state (optional)  
* @param {image=light_light} the pic for the 'off' state (optional)  
* @param {color=icon1} the color for the 'on' state (optional)  
* @param {color=icon0} the color for the 'off' state (optional)  
* @param {text(input,handle,both,none)=none} how should the value be shown; possible options: 'input', 'handle', 'both', 'none' (optional, default 'none')  
* @param {value=} the minimum value to display if the slider is moved to total left if this should differ from sent/received value (optional, default like min)  
* @param {value=} the maximum value to display if the slider is moved to total right if this should differ from sent/received value (optional, default like max)  
*/
```
Additional information can be found here: https://github.com/Martin-Gleiss/smartvisu/blob/develop/dropins/README.md#widgets

**Macro definition with parameters**  
The macro name and parameter field is being defined here. Later, the widget will be called with filename.macro if filename.html is imported as "filename" in your html page. E.g. if the macro is stored in "device.html" the call is "{{ device.dimmer (..<params>..) }} "  
Other widgets used in the macro must be imported explicitely.
```
{% macro dimmer(id, txt, item_switch, item_value, min, max, step, pic_on, pic_off, color_on, color_off, value_display, min_display, max_display) %}
{% import "basic.html" as basic %}
```
Now the function of the macro is defined. css formats are adressed via the "class" statement and a unique id must be defined. See the inline documentation for standard widget functions and parameters
```
  <div class="dimmer" data-widget="device.dimmer"{% if not id is empty %} id="{{ uid(page, id) }}"{% endif %}>
    {{ basic.stateswitch('', item_switch, 'icon', '', [ pic_off|default('light_light.svg'), pic_on|default('light_light.svg') ], '', [ color_off , color_on|default('icon1') ]) }}
    <p>{{ txt|e }}</p>
    {{ basic.slider('', item_value, min, max, step, 'horizontal', value_display|default('none'), min_display, max_display) }}
  </div>
{% endmacro %}
```

## Widgets with java script 

Head section, macro definition and import of other widgets (if necessary) is made like above.
Now instead of calling other widgets, the parameter handshake for the java script macro is set up:
```
  <div {% if not id is empty %} id="{{ uid(page, id) }}"{% endif %} 
  data-widget="foo.bar" data-item="{{ item1 }},{{ item2 }}"
  data-min="{{ value_top|default('0') }}" data-max="{{ value_bottom|default('255') }}" 
  data-step="{{ step|default(5) }}">
```
The HTML tag must have an attribute called "data-widget" which corresponds to the widget name and "initSelector" in the java script section in "foo.js". The attribute "data-item" carries the item names which appear as "response[0, 1, ...] in the update method on the java side. If numerous items are used, data-item should be filled via the Twig-function {{ implode(itemlist) }}. Further options may be defined which appear in the option method in java widget.
```
  $.widget("sv.foo_bar", $.sv.widget, {
    initSelector: 'div[data-widget="foo.bar"]',
    options: {
      min: 0,
      max: 255,
      step: 5,
      },

    _update: function(response) {
      if (response[1] !== undefined) {
        var a = response[1];
	}
	var h = parseInt(Math.min(Math.max((response[0] - min) / (max - min), 0), 1) * 13 * 14);
        ...
```
The java code is used to dynamically change the page contents according to the item values. The composition of the different methods can't be described here in detail. 

Additional information can be found here: https://github.com/Martin-Gleiss/smartvisu/blob/develop/dropins/README.md#widgets

