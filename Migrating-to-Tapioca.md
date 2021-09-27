# Migrating to Tapioca

When adopting types, developers might start by using `sorbet-typed`, `sorbet-rails` or other solutions and combinations to get accurate typing information for DSLs and gems. Tapioca aims to provide the complete tooling for generating RBIs for gems and DSLs and does not require being combined with other gems. This document contains the rough steps to migrate to Tapioca.

1. [Remove current RBIs](#remove-current-rbis)
2. [Remove other solutions](#remove-other-solutions)
3. [Add Tapioca](#add-tapioca)
4. [Run Tapioca init](#run-tapioca-init)
5. [Run Tapioca gem](#run-tapioca-gem)
6. [Run Tapioca DSL](#run-tapioca-dsl)
7. [Run Tapioca todo](#run-tapioca-todo)
8. [Bump strictness on files](#bump-strictness-on-files)

### Remove current RBIs

Tapioca does not require other solutions to work. Therefore all gem and DSL RBIs should be generated with it and not an alternative solution. The easiest way to adapt is to start over by removing the entire `sorbet/rbi` folder.

**Note**: if your application has shims (hand written RBI files), keep them saved somewhere in case you need to restore some of them. Chances are, less shims will be needed after transitioning to Tapioca.

Additionally, don't forget to keep your `sorbet/config` file too.

If the previously used alternatives had their own configuration files, remove them as well.

### Remove other solutions

As mentioned, Tapioca is meant to be used on its own. Remove `sorbet-rails` or other such alternative solutions from the `Gemfile`.

### Add Tapioca

Add Tapioca to the Gemfile.

```rb
group :development do
  gem "tapioca"
end
```

### Run Tapioca init

Re-initialize the `sorbet` folder structure with `bundle exec tapioca init`. You still need to run this step if you kept the shims around.

### Run Tapioca gem

This step is the iterative process to generate the RBIs necessary for your application's gems. This part may vary depending on your setup.

1. Run `bin/tapioca gem`. This generates RBIs for the gems in your application (Use `--all` flag to **regenerate** RBIs for all gems)
2. Try to run the type checker (`bundle exec srb tc`)
3. If you notice that definitions are missing for gems, you might need to add the gem for which those definitions belong to in `sorbet/tapioca/require.rb`. Before manually adding requires, try running `bin/tapioca require` so that Tapioca can figure out the requires. If this still does not work, proceed to write manual requires
4. After requiring the gems inside that file, go back to 1. until there are no more errors coming from gems

### Run Tapioca DSL

With all the gem RBIs in place, now Tapioca can generate DSL RBIs. DSL RBIs are definitions that only exist in runtime. For example,
```rb
class Post < ApplicationRecord
  # Belongs to will create a few methods in this class
  # to be able to access the associated author. Sorbet
  # does not know about them, since they only exist during
  # runtime. Tapioca can generate the definitions in RBIs
  # for methods like this one.
  belongs_to :author
end
```
Run `bin/tapioca dsl` to generate the runtime definitions for your application.

While going through steps 5. and 6., you might realize that some shims have become obsolete or incorrect. Make sure to edit or remove existing shims that are causing errors.

### Run Tapioca todo

After steps 5. and 6., if there are still errors for missing definitions, you may want to try bringing back the shims you saved for later.

If the previous shims do not satisfy all errors, you can also skip fixing them for later with the todo command. Running `bin/tapioca todo` will generate a file with empty definitions, and allows developers to track which definitions are still missing. This is optional, you might want to actually write the complete signatures in shims.

### Bump strictness on files

After all the RBIs are generated and no type errors are occurring, some files might actually be ready to move from `typed: false` to `typed: true`. [Spoom](https://github.com/Shopify/spoom) can automatically bump files to `true` if doing so produces no new typing errors.

To bump all possible files to `true`, simply run `bundle exec spoom bump`.

### Things that do not need to happen

Here are some things that do not need to be run for the migration (or ever in some cases).

1. `bin/tapioca sync`: this command is meant to be used **after** the initial setup is complete to update RBIs for gems that have been upgraded. It does not need to be used as part of the migration process, but should be used later
2. `bundle exec srb rbi hidden-definitions`: not necessary at all, ever
3. `bundle exec srb rbi suggest-typed`: not necessary at all, ever. Prefer `bundle exec spoom bump`

Done! Your application should be all set and type checking should pass.