## The REST API
The resources that can be accessed or modified with the API include users, employees, roles, and groups. Following is a list of the resources and the available calls.

<br></br>
## User
### `GET`  /api/user 
- Retrieves a user by id

#### Parameters
| **Name** | **Description** |
| -------- | --------------- |
| **id** [integer] | An id to be used to query for a corresponding employee. |
| **include** array [string] | A list of employee attributes to include in the response. |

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
  "employee": {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "username": "john"
    "email": "john@mail.com",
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

<br></br>
## Employee
### `GET`  /api/employee 
 - Retrieves an employee by id

#### Parameters
| **Name** | **Description** |
| -------- | --------------- |
| **id** [integer] | An id to be used to query for a corresponding employee. |
| **include** array [string] | A list of employee attributes to include in the response. |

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
  "employee": {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john@mail.com",
    "roles": [1, 2, 3]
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

<br></br>
## Role
### `GET`  /api/role 
 - Retrieves a role by id

#### Parameters
| **Name** | **Description** |
| -------- | --------------- |
| **id** [integer] | An id to be used to query for a corresponding role. |
| **include** array [string] | A list of role attributes to include in the response. |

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
  "role": {
    "id": 1,
    "name": "Marketing",
    "groups": [1, 2, 3]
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

<br></br>
## Group
### `GET`  /api/group 
 - Retrieves a group by id

### `GET`  /api/employee 
 - Retrieves an employee by id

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
