# component:entity

```
$ jbuilder component:entity -h

Usage:
  component:entity [options] [--] <component>

Arguments:
  component             The component name (e.g. com_todo)

Options:
      --name=NAME       The new entity name
      --frontend        Generate only the frontend
      --backend         Generate only the backend
      --use[=USE]       What table generator do you want to use for this entity? (['default', 'builder', 'none'])
  -q, --quiet           Do not output any message
  -n, --no-interaction  Do not ask any interactive question

Help:
 Generate a new component entity (e.g. todos)
```