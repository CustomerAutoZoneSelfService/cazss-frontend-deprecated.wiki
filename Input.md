<p>Visit the `team-5-dev` branch for the most recent version.</p>

# Usage
The Input component is a standardized input, which is a single-line text box (for the multi-line text box, see the [TextArea]() component). It accepts several of the same parameters a normal input tag would accept. It currently accepts the following properties:

<table>
  <tr>
    <th>Prop Name</th>
    <th>Optional?</th>
  </tr>
  <tr>
    <td>type</td>
    <td>Yes ✅</td>
  </tr>
  <tr>
    <td>value</td>
    <td>No ❌</td>
  </tr>
  <tr>
    <td>disabled</td>
    <td>Yes ✅</td>
  </tr>
  <tr>
    <td>placeholder</td>
    <td>Yes ✅</td>
  </tr>
  <tr>
    <td>handleInput</td>
    <td>Yes ✅</td>
  </tr>
  <tr>
    <td>handleChange</td>
    <td>Yes ✅</td>
  </tr>
</table>

`types` accepts all those that the standard html input tag does. This includes:
* 'button'
* 'checkbox'
* 'color'
* 'date'
* 'datetime-local'
* 'email'
* 'file'
* 'hidden'
* 'image'
* 'month'
* 'number'
* 'password'
* 'radio'
* 'range'
* 'reset'
* 'search'
* 'submit'
* 'tel'
* 'text'
* 'time'
* 'url'
* 'week'

For information on each of these types, see the [MDN Docs input tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input#input_types) or this project's `$lib/src/lib/types/InputStyles` `InputType`; but be aware that the component wasn't made with most types in mind.

Example application:

```
<script lang="ts">
  let type = "text";
  let text = '';
  let disabled = false;
  let placeholder = 'My placeholder...';
  
  function handleInput() {
    console.log("On input, print ${text}";
  }

  function handleChange() {
    console.log("On input + unfocus, print ${text}");
  }
</script>

<Input
  type={type}
  bind:value={text}
  disabled={disabled}
  placeholder={placeholder}
  handleInput={handleInput}
  handleChange={handleChange}
/>
```

<p>
Optional properties do not need to be included in the snippet if not needed. You can work with just an `<Input bind:value={yourTextVariable}`.
</p>

**Note:** if you want to access the text from the parent component, use `bind:value`.