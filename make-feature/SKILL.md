---
name: make-feature
description: Create a Laravel feature under app/Features with a shared model and Admin or Public CRUD classes. Use when asked to scaffold a feature in the currently open Laravel project.
---

# Make a feature

Work in the currently open Laravel project. This skill generates files directly from its own bundled stubs; the project does not need `MakeFeatureCommand.php` or a `stubs/feature` directory. Do not install those files or invoke `php artisan make:feature` as part of this workflow.

## Ask before creating files

When this skill is triggered, ask the user both questions and wait for both answers before creating a branch or feature files:

1. Should I create a new GitHub branch for this feature? (Yes or no.)
2. Is this feature for Public or Admin?

If the user already answered either question in the current request, use that answer and ask only the unanswered question. If they choose a new branch, create it in the current project before generating files. Use the project's branch naming convention if one exists; otherwise use `feature/<feature-name-in-kebab-case>`. Check that the branch does not already exist, and do not switch branches over uncommitted work that would be lost. Push the new branch to GitHub only when a GitHub remote is configured and the user authorized a GitHub branch. If branch creation or publishing fails, report the problem and wait before generating files on a different branch. If they decline, stay on the current branch.

Convert the requested feature name to StudlyCase, following Laravel's `Str::studly` behavior. Create the feature under `app/Features/<Feature>/`. Inspect the target project's PHP version, namespace, feature layout, model and database conventions, authorization, and response style. Adapt generated code to those conventions.

## Generate the scaffold

- Create `Models` and the selected side's `Controllers`, `Requests`, `DTOs`, `Queries`, `Actions`, and `Resources` directories under `Admin` or `Public`.
- When a full feature is requested, also create `Services`, `Events`, `Listeners`, `Exceptions`, and `Enums`.
- Read [stubs/model.stub](stubs/model.stub) from this skill and render it as `Models/<Feature>.php`.
- For each operation, render the applicable templates in `stubs/admin/`. Map `controller`, `request`, `dto`, `action`, `query`, and `resource` to `<Side>/Controllers/<Operation><Feature>Controller.php`, `<Side>/Requests/<Operation><Feature>Request.php`, `<Side>/DTOs/<Operation><Feature>DTO.php`, `<Side>/Actions/<Operation><Feature>Action.php`, `<Side>/Queries/<Operation><Feature>Query.php`, and `<Side>/Resources/<Operation><Feature>Resource.php`, respectively. `<Side>` is the user's Public or Admin choice. Use these exact file sets:

| Operation | Templates |
| --- | --- |
| Store, Update | controller, request, dto, action |
| Delete | controller, request, action |
| Show, List | controller, request, dto, action, query, resource |

Read the templates from this skill's `stubs/admin/` directory. Replace `{{ feature }}` with the StudlyCase feature name and `{{ operation }}` with the operation name. For Public features, replace `Admin` namespace segments with `Public` in the rendered files. Preserve existing files and report any skipped paths. Keep the stubs and command asset inside the skill; write only the generated feature files into the project.

## Complete the feature when requested

The generic stubs are safe scaffolds. They use Eloquent's model defaults, hold DTO input without coercing unknown fields, deny requests until authorization is decided, and throw for unimplemented behavior. Do not replace these safeguards with guessed table names, unrestricted mass assignment, empty validation, or empty responses.

When the user asks for working CRUD, implement each operation from the target project's schema and conventions. Configure the model's allowed mass-assignment fields, table name, and timestamps only as needed. Make Store and Update DTOs represent validated fields; make Show use a validated route identifier and return one model or a 404; make List return a collection or bounded paginator with a matching return type. Set request rules and authorization deliberately. Connect controllers, actions, queries, and resources, and remove their placeholder exceptions. If the project lacks the necessary domain details, leave the affected handlers explicitly unimplemented and report what is missing.
