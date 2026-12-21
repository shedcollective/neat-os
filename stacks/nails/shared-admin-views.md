---
name: nails-shared-admin-views
description: When several Nails admin controllers share a component view, load it through the View service with the admin header and footer. Do not add one-line proxy index.php files.
---

# nails-shared-admin-views

`Nails\Admin\Helper::loadView()` only looks under the current controller's own view folder. When several admin controllers share a component view, **load the shared component directly through `Factory::service('View')`, with the admin header and footer**. Do not add one-line proxy `index.php` files in each controller's view folder to reach it.

When loading the shared view, respect the admin controller's `isModal`, `headerOverride`, and `footerOverride`, so a modal request or a controller with its own header or footer renders the same way as `loadView()` would.

## When to use

Building or changing a Nails admin screen whose controller needs a component view that lives outside its own view folder, for example a component shared by several admin controllers.

## Steps

1. Put the shared component in one view location that every controller can name.
2. In the controller, load the admin header, the shared component, and the admin footer through `Factory::service('View')`.
3. Honour `isModal`, and use `headerOverride` and `footerOverride` when the controller sets them.
4. Do not add a one-line proxy `index.php` in the controller's view folder that only includes the shared component.

## Stop

If the view belongs to one controller only, keep it in that controller's view folder and use `loadView()`. If the limit in `loadView()` itself should change, that is shared Nails admin behaviour: follow [fix-at-source.md](fix-at-source.md) for `nails/module-admin`.

**Source.** Recorded in the archive repository.
