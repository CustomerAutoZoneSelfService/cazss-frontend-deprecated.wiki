Currently only available in team-5-dev.

## Usage
The UsernameButton is a formatted container with a user icon & username button and the AccountDropdownMenu. It takes the following parameters:
<table>
  <tr>
    <th>Prop Name</th>
    <th>Optional?</th>
  </tr>
  <tr>
    <td>isSidebarCollapsed</td>
    <td>Yes ✅</td>
  </tr>
</table>

Example application:
```
<script lang="ts">
  let collapsed = false;
</script>
<UsernameButton isSidebarCollapsed={collapsed}/>
```
Optional properties do not need to be included in the snippet if not needed.