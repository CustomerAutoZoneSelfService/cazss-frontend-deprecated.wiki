Available in the dev branch (2025-05-02).

## Usage
The UsernameButton is a formatted container with the AccountDropdownMenu and the username + icon button. It takes the following parameters:
<table>
  <tr>
    <th>Prop Name</th>
    <th>Optional?</th>
  </tr>
  <tr>
    <td>isSidebarCollapsed</td>
    <td align="center">Yes ✅<p>Default: false</p></td>
  </tr>
</table>

Example usage:
```
<script lang="ts">
  import UsernameButton from '$lib/components/UsernameButton.svelte';
  let isSidebarCollapsed = false;
</script>
<UsernameButton isSidebarCollapsed={isSidebarCollapsed}/>
```
Optional properties do not need to be included in the snippet if not needed.