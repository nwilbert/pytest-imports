# TODO

## Now

## Next

- [ ] Support convenient test writing via iterators over all packages, and maybe parameterized fixtures?
- [ ] Broaden support for `__lazy_modules__`, the backwards compatible lazy imports form. Today only an assignment of a list, tuple or set literal of strings directly in the module body counts (`_update_lazy_modules`). Augmented assignments (`+=`) and non-literal values are ignored with a warning, and assignments nested in a module-level `if` / `try` are skipped without one.

## Later
