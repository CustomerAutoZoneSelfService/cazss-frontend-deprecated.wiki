<p><s>Available in the dev branch (2025-05-02).</s> Was held back due to possible incompatibilities. Currently only available in team-5-dev.</p>

# Usage
The Input component is a standardized input, which is a single-line text box (for the multi-line text box, see the [TextArea]() component). It accepts several of the same parameters a normal input tag would accept. It currently accepts the following:

<table>
  <tr>
    <th>Prop Name</th>
    <th>Optional?</th>
    <th>Description</th>
    <th>Accepted Values</th>
  </tr>
  <tr>
    <td>type</td>
    <td align="center">Yes ✅<p>Default: 'text'</p></td>
    <td>Whether it's a text/checkbox/date...</td>
    <td>String value or variable from the list of <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input#input_types">MDN Docs input tag types</a></td>
  </tr>
  <tr>
    <td>value</td>
    <td align="center">No ❌</td>
    <td>User written text</td>
    <td>String value or variable</td>
  </tr>
  <tr>
    <td>boxSize</td>
    <td align="center">Yes ✅<p>Default: 'sm'</p></td>
    <td>Size of the input</td>
    <td><ul>
      <li>'sm' (stands for the 'w-80' class)</li>
      <li>'md' (stands for 'w-lg' class)</li>
      <li>'full' (stands for the 'w-full' class)</li>
  </ul></td>
  </tr>
  <tr>
    <td>disabled</td>
    <td align="center">Yes ✅<p>Default: 'false'</p></td>
    <td>Whether you can write in it or not</td>
    <td>Boolean value or variable</td>
  </tr>
  <tr>
    <td>placeholder</td>
    <td align="center">Yes ✅<p>Default: ''</p></td>
    <td>Displayed text before typing anything</td>
    <td>String value or variable</td>
  </tr>
  <tr>
    <td>handleInput</td>
    <td align="center">Yes ✅<p>Default: <i>none</i></p></td>
    <td>Function to run every time the input is altered</td>
    <td>Function</td>
  </tr>
  <tr>
    <td>handleChange</td>
    <td align="center">Yes ✅<p>Default: <i>none</i></p></td>
    <td>Function to run after the input is altered and it loses focus</td>
    <td>Function</td>
  </tr>
</table>

Example usage:

```
<script lang="ts">
  let text = '';
  let isFieldDisabled = false;
  
  function handleInput() {
    console.log("On input, print ${text}";
  }

  function handleChange() {
    console.log("On input + unfocus, print ${text}");
  }
</script>

<Input
  type="text"
  bind:value={text}
  disabled={isFieldDisabled}
  placeholder="Some placeholder"
  handleInput={handleInput}
  handleChange={handleChange}
/>
```

Optional properties do not need to be included in the snippet if not needed.

**Note:** to access the text from the parent component, you need `bind:value` due to how the standard html input works.