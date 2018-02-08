# How to use
    require 'xTags.php';
    $xt = new xTags();
    echo $xt->h1('Hello World');

Which will render as:

`<h1>Hello World</h1>`

# Nesting

    $td = $xt->td('Some Data');
    $tr = $xt->tr($td);
    echo $xt->table($tr);

This will render:

    <table>
        <tr>
            <td>Some Data</td>
        </tr>
    </table>

# Adding Attributes

**With String:**

    echo $xt->div('Hello World','id:hello,class:world');

String have specific break constants, like ':', ',' and others used to break the text as an associative array to then be turned into `attributes="parameters"`. To avoid breaking code or losing attributes you can use `$xt->processText()` method.

    echo $xt->div('Hello World','id:hello,class:world,style:' . $xt->processText('display:block;'));

This method will turned any predefined break characters, use it for inline styles, events or URLs.

**With Array or Object:**

    echo $xt->div('Hello World',array('id'=>'hello', 'class'=>'world', 'style'=>'display: block;'));

**With Json:**

    echo $xt->div('Hello World','{"id":"hello", "class":"world", "style":"display: block;"}');

All of this methods will render:

    <div id="hello" class="world" style="display: block;">Hello World</div>