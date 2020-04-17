# User Roles and Privileges

Each user in the system shall have one of three possible roles:
  * Admin - users have control across the entire site
  * Org Admin - users have control within a single organization
  * User - users have read-only access within a single organization

Notes:

* All users create their user record by signing up and are added with the User role and no organization assigned.
* At least one user is upgraded to the Admin role via manual update of the database.
* All users, regardless of role, are assigned to exactly one organization. For those with the admin role, this assignment only serves to limit the list of clusters and ventilators displayed in the dashboard. However, an admin can easily change their assigned organization.
* All delete operations are restricted to resources which have no children. In other words, in order to delete a Cluster, all of the ventilators must be deleted or assigned to another Cluster first.
* The Admin can create clusters in any org or ventilators in any cluster, but it defaults to the Org or Cluster that the user navigated from.
* An Org Admin can create ventilators in any cluster, but it defaults to cluster they navigated from.

## Symbols Used

|     | Meaning |
|:---:| :---    |
|  ✔  | The operation to the left is allowed by someone with the role above for all organization |
|  Ө  | The operation to the left is allowed by someone with the role above, but only for the operation to which they are assigned. |


## Operations on Organizations

|        | Admin | Org Admin | User |
|:---    | :---: |   :---:   |:---  |
| List   |   ✔   |           |      |
| Show   |   ✔   |     Ө     |      |
| Create |   ✔   |           |      |
| Edit   |   ✔   |           |      |
| Delete |   ✔   |           |      |

## Operations on Clusters

|        | Admin | Org Admin | User |
|:---    | :---: |   :---:   |:---  |
| List   |   ✔   |     Ө     |  Ө   |
| Show   |   ✔   |     Ө     |  Ө   |
| Create |   ✔   |     Ө     |      |
| Edit   |   ✔   |     Ө     |      |
| Delete |   ✔   |     Ө     |      |

## Operations on Ventilators

|        | Admin | Org Admin | User |
|:---    | :---: |   :---:   |:---  |
| List   |   ✔   |     Ө     |  Ө   |
| Show   |   ✔   |     Ө     |  Ө   |
| Create |   ✔   |     Ө     |      |
| Edit   |   ✔   |     Ө     |      |
| Delete |   ✔   |     Ө     |      |

## Operations on Users

|                                  | Admin | Org Admin | User |
|:---                              | :---: |   :---:   |:---  |
| List                             |   ✔   |     Ө     |      |
| Show other users                 |   ✔   |     Ө     |      |
| Show their own profile           |   ✔   |     ✔     |   ✔  |
| Create others                    |       |           |      |
| Create their own user record     |   ✔   |     ✔     |   ✔  |
| Edit others                      |   ✔   |     Ө     |      |
| Edit their own profile           |   ✔   |     ✔     |   ✔  |
| Delete others                    |       |           |      |
| Delete their own user record     |   ✔   |     ✔     |   ✔  |
| Assign/Unassign user to Org      |   ✔   |           |      |

## Todo

Clarify the privileges of an Org Admin or User when they are not assigned to an organization.