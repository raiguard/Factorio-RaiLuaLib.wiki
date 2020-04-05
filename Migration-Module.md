`local migration = require('__RaiLuaLib__.lualib.migration')`.

The migrations module is the simplest module in RaiLuaLib, but it is no less useful. This module aims to solve all of the headaches and complexities surrounding migrations. In fact, all of the other modules in the lualib use this one to do their own migrations!

## Functions
### migration.run(old_version, migrations_table, ...)
Runs migrations on the given table.
#### Parameters
- old_version :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): The old version that will be compared against. Migrations will be run for any versions newer than this.
- migrations_table :: [MigrationsTable](#migrationstable): The migrations to run.
- (any additional parameters will be passed to the individual migration functions).
#### Usage
```LUA
migration.run('6', {
  ['5'] = function()
    global.foo = 'bar'
    global.players[3] = nil
  end,
  ['7'] = function()
    global.foo = nil
  end
})
```
This function will iterate over every entry in the table, comparing the table's key to the `old_version` that you provided. For every version that is newer than that old version, it runs that function. So in this case, the function would run the function for `'7'`, but not the one for `'5'`.

### migration.on_config_changed(e, migrations_table, ...) -> [boolean](https://lua-api.factorio.com/latest/Builtin-Types.html#string)
For use in `on_configuration_changed`: Retrieves the mod version from the event, and runs any necessary version migrations.
#### Parameters
- e :: EventData: The event table as provided from the event.
- migrations_table :: [MigrationsTable](#migrationstable): The migrations to run.
- (any additional parameters will be passed to the individual migration functions).
#### Returns
- run_generic_migrations :: [boolean](https://lua-api.factorio.com/latest/Builtin-Types.html#boolean): Whether to run generic migrations or not.
#### Usage
```LUA
event.on_configuration_changed(function(e)
  if
    migration.on_config_changed(e, {
      ['1.1.0'] = function()
        global.foo = 'bar'
      end,
      ['3.18.6'] = function(foo)
        global.bar = foo
        global.foo = nil
      end
    }, 42)
  then
    log('Running generic migrations')
    foo.bar()
    refresh_all_guis()
  end
end, {insert_at_front=true})
```
_Generic migrations_ are things you need to do when _any_ mods are changed or updated. This would include things like refreshing a list of recipes, destroying and recreating GUIs, etc. The return value of `migration.on_config_changed` will tell you whether or not you need to run these migrations.

## Concepts
### MigrationsTable
Dictionary [MigrationVersion](#migrationversion) -> function:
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

### MigrationVersion
A [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string) containing at least one number. Numbers may be separated by periods (`.`) to form version strings. Any amount of numbers and periods are supported. Factorio itself (and all mods) use three numbers.

#### Examples
`'1'`  
`'0.1.2'`  
`'2020.4.3.1000.69'`