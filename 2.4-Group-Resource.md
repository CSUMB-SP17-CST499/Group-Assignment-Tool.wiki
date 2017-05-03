## Group
### `GET`  /api/group 
 - Retrieves a group by id

#### Parameters
| **Name** | **Description** |
| -------- | --------------- |
| **id** [integer] | An id to be used to query for a corresponding employee. |
| **include** array [string] | A list of group attributes to include in the response. |

#### Responses
<table>
 <tr> 
  <th>Code</th> 
  <th>Description</th>
 </tr>
 <tr>
  <td>200</td>
  <td>
   <pre>
{
  "ok": true
  "group": {
    "id": 1,
    "name": "sales"
   }
}
   </pre>
  </td>
 </tr>
 <tr>
  <td>400</td>
  <td>
<pre>
{
  "ok": false,
  "error": "no_args"
}
</pre>
  </td>
 </tr>
</table>