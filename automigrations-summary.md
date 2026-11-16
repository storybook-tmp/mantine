# Automigrations summary

These files could not be migrated automatically.
Update them by hand.
A section disappears once its migration runs again without failures.
Delete this file when you are done.

## story-sort-to-main

| File | Reason |
| ---- | ------ |
| `.qa-scratch/orig/.storybook/main.ts` | Cannot automigrate storySort: Cannot mutate mixed default and named config exports. Storybook no longer reads parameters.options.storySort from the preview. Move it to storySorts in the main config manually and remove the preview property. |
