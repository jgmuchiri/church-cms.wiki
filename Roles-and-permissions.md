## Roles

* Click on plus icon to add a new role
* Single click to select or double click to edit

## Modules

Modules are components in the applications which you wish to restrict access. For example users, 
* Click on the plus button to register a new module
* Single click to select, double click to edit
** Inverse selection to quickly select/deselect items
** CRUD permissions for the selected module of the selected role

Default modules are shipped with the application and can be generated after using the seed option during
initial setup above.

### Creating and defining roles for new modules
* Create a module example job and register it on modules. 
* Select a role, then click on that module and assign permissions.
> Permissions are stored as `create-job` , `read-job` , `update-job` , `delete-job`

To enforce permission in routes, (/routes/web.php )
`Route::post('jobs', ['middleware' => ['permission:create-job'], 'uses' => 'J
jobsController@store']);`

To enforce permission in controllers (/app/Http/Controllers )

```php
$this->middleware('permission:create-job',['only'=>['store']]);
$this->middleware('permission:read-job',['only'=>['index','show']]);
$this->middleware('permission:update-job',['only'=>['edit','update']]);
$this->middleware('permission:delete-job',['only'=>['destroy']]);
//within code
if(\Trust::can('create-job'){
//your code here
}
```

To enforce permission in views (/resources/views )

```
@permission('create-job')
//your code here
@endpermission
OR
@if(\Trust::can('create-job')
//your code here
@endif
```

Roles can be setup with the same format as above e.g. `role:admin` . Refer to the Santiago’s Laratrust
package at http://laratrust.readthedocs.io for further details.