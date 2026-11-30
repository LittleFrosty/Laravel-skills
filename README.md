# Laravel skills

This repository contains the `make-feature` skill for scaffolding a feature in an existing Laravel project. The skill reads its bundled templates and creates files under that project's `app/Features/` directory.

## Install the skill

Clone this repository and copy the **skill folder** into your local Codex skills directory:

```bash
git clone git@github.com:LittleFrosty/Laravel-skills.git
cd Laravel-skills
mkdir -p ~/.codex/skills
cp -R make-feature ~/.codex/skills/
```

Restart Codex after installing the skill. Open the **Laravel application** as your working project before invoking it; running the skill from this repository would put generated files in the wrong project.

```bash
cd /path/to/your-laravel-app
```

## Invoke `make-feature`

Ask for this specific skill by name. For example, from your Laravel project:

```text
Use $make-feature to scaffold an Admin Product feature. Stay on the current branch. Create the standard scaffold only.
```

For a Public feature with working CRUD, use a prompt such as:

```text
Use $make-feature to create a Public Product feature with working CRUD. Create a new GitHub branch. Use my project's product table, routes, authorization, validation, and response conventions.
```

Include both the **Admin or Public** choice and whether to create a **new GitHub branch** (or stay on the current branch). If either is missing, the skill asks before creating files. A new branch is pushed only when a GitHub remote is configured and you authorized a GitHub branch.

The standard scaffold creates a shared model and Store, Update, Delete, Show, and List classes for the chosen side. Ask for a **full feature** to add `Services`, `Events`, `Listeners`, `Exceptions`, and `Enums` directories. Generated handlers are placeholders until their validation, authorization, schema, and behavior are implemented. Ask for **working CRUD** and provide the domain details needed to complete them.

There is no `php artisan make:feature` setup step. `make-feature/assets/MakeFeatureCommand.php` is a reference asset; this skill renders its own templates directly.

## Folders

| Folder | Description |
| --- | --- |
| `make-feature/` | The installable skill and its instructions in `SKILL.md`. |
| `make-feature/assets/` | A reference Laravel Artisan command, unused by the skill workflow. |
| `make-feature/stubs/` | Template for the shared Eloquent model. |
| `make-feature/stubs/admin/` | Controller, request, DTO, action, query, and resource templates; the skill also adapts these for Public features. |
| `.git/` | Git history and repository metadata. |
| `.agents/` | Empty local agent environment folder; not part of the skill. |
| `.aws/` | Empty local AWS environment folder; not part of the skill. |
| `.codex/` | Empty local Codex environment folder; not part of the skill. |

The generated feature belongs in the target Laravel app at `app/Features/<Feature>/`. Its `Models/` folder holds the shared model. The selected `Admin/` or `Public/` side contains `Controllers/`, `Requests/`, `DTOs/`, `Actions/`, `Queries/`, and `Resources/`. Full features also get the five shared folders listed above.
