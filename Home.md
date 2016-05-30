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
