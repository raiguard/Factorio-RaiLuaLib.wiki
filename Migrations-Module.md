`local migrations = require('__RaiLuaLib__/lualib/migrations')`.

The migrations module is one of the simplest modules in RaiLuaLib, but it is no less useful. This module aims to solve all of the headaches and complexities surrounding migrations. In fact, all of the other modules in the lualib use this one to do their own migrations!

## Functions
### migrations.generic(old_version, migrations_table, ...)
Runs migrations on the given table.
#### Parameters
- old_version :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string]_: The old version that will be compared against. Migrations will be run for any versions newer than this.
- migrations_table :: _[MigrationsTable](#migrations-table)_: The migrations to run.
- (any additional parameters will be passed to the individual migration functions).

### migrations.on_config_changed(e, migrations_table, ...)
For use in `on_configuration_changed`: Retrieves the mod version from the event, and runs any necessary version migrations.
#### Parameters
- e :: _EventData_: The event table as provided from the event.
- migrations_table :: _[MigrationsTable](#migrations-table)_: The migrations to run.
- (any additional parameters will be passed to the individual migration functions).
#### Returns
- run_generic_migrations :: _[boolean](https://lua-api.factorio.com/latest/Builtin-Types.html#boolean)_: Whether to run generic migrations or not.
#### Usage
```LUA
event.on_configuration_changed(function(e)
  if
    migrations.on_config_changed(e, {
      ['1.1.0'] = function()
        global.foo = 'bar'
      end,
      ['3.18.6'] = function(foo)
        global.bar = foo
        global.foo = nil
      end
    })
  then
    log('Running generic migrations')
    foo.bar()
    refresh_all_guis()
  end
end, {insert_at_front=true})
```
The return value of this function will tell you whether or not you need to run _generic migrations_. These are migrations that you need to run when _any_ mods are changed, with the exception of when your mod has just been added (in which case setup is handled in _on_init_).

## Migrations table
The module works by iterating over a _migrations table_. This table is formatted with a version string as the key, and a function as the value:
```LUA
{
  ['1.1.0'] = function()
    global.foo = 'bar'
  end,
  ['3.18.6'] = function(foo)
    global.bar = foo
    global.foo = nil
  end
}
```
The module will iterate over the table in order, and check each version to see if it is greater than the _old version_ that you provided as the first parameter. In the above example, if the old version is `1.0.6`, then it will run both of those migrations since both of those versions are newer. However, if the old version is `2.1.5`, it will only run the second migration, since the first migration is even older than the old version.

## Version number format
Factorio mod version are always formatted with three numbers, separated by dots. The migrations module can handle any amount of numbers separated by dots. For example, `2`, `6.2.4778.2.8`, and `00001.00002.00003` will all work. This allows you to use the migrations module not only for your actual mod version, but for other things inside of your mod that you define yourself.

For example, in a production planner mod, you might add support for importing/exporting production lines via exchange strings. You could add a version number at the beginning of this string, it could be as simple as one number. Then you could use the migrations module to handle migrating old strings if the user gives you one. You would use the `migrations.generic()` function in this case.