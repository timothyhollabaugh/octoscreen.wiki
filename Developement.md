So you want to help out? Great!

Take a look at [TODO.md](TODO.md) to see what needs to be done.

## Important technical information

**Familiarize yourself with [Kivy](https://kivy.org/#home)**

It is used not only for graphics, but kivy Properties are used to store information as well.

**The `get(obj, indexes, e, debug = False)` function**

This is used to get elements of dictionaries, lists, or objects and deals with None and nonexistent keys gracefully.

`obj`: The object, dict, or list to get data from. For example, `app.client.job`.

`indexes`: A list of indexes to use to get from the object, dict, or list. For example, `['file', 'name']`.

`e`: What to return if there is a `None` or a nonexistent key involved. For example, `"No File"`

Example: `get(app.client.job, ['file', 'name'], "No File")` will get the name of the currently loaded file from Octoprint, and give "No File" if there is no loaded file or Octoprint is not connected. This is equivilant to doing `app.client.job['file']['name']`, but with added error handling.