<p>Visit the `team-5-dev` branch for the most recent version.</p>

# Usage
The Input component is a standardized input, which is a single-line text box (for the multi-line text box, see the [TextArea]() component). It accepts several of the same parameters a normal input tag would accept. It currently accepts the following properties:

<table>
  <tr>
    <th>Prop Name</th>
    <th>Optional?</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>type</td>
    <td>Yes ✅</td>
    <td>Text/Checklist/Date...</td>
  </tr>
  <tr>
    <td>value</td>
    <td>No ❌</td>
    <td>Text inside</td>
  </tr>
  <tr>
    <td>disabled</td>
    <td>Yes ✅</td>
    <td>Whether you can write in it or not</td>
  </tr>
  <tr>
    <td>placeholder</td>
    <td>Yes ✅</td>
    <td>Text before typing anything</td>
  </tr>
  <tr>
    <td>handleInput</td>
    <td>Yes ✅</td>
    <td>Function to run every time the input is altered</td>
  </tr>
  <tr>
    <td>handleChange</td>
    <td>Yes ✅</td>
    <td>Function to run after the input is altered and it loses focus</td>
  </tr>
</table>

For information on what values `types` accepts, see the [MDN Docs input tag types section](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input#input_types).

Example usage:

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