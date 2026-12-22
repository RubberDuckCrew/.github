# Conventions

## Commit messages

Start commit messages with an emoji from [gitmoji](https://gitmoji.dev/) that shows the intention of the change, followed by a short description:

- `🐛 Fix error while user image is loading`
- `✨ Add editing todos`
- `📝 Update README with new installation instructions`

## Branch names

Start branch names with one of these prefixes, for example `feature/user-authentication`. Pull requests get the matching label automatically, except those from forks, where maintainers add it by hand.

| Prefix      | Use for                                                | Label            |
| ----------- | ------------------------------------------------------ | ---------------- |
| `feature/`  | New features or major functionality                    | ✨ Enhancement   |
| `fix/`      | Fixes for bugs, issues or regressions                  | 🐛 Bug           |
| `docs/`     | Documentation                                          | 📝 Documentation |
| `test/`     | Tests                                                  | 🧪 Testing       |
| `refactor/` | Code changes that don't affect the behavior            | ♻️ Refactor      |
| `ui/`       | User interface and experience                          | 💄 UI/UX         |
| `ci/`       | CI/CD and automation                                   | 👷 CI/CD         |
| `config/`   | Configuration files                                    | 🔧 Configuration |
| `security/` | Security fixes and improvements                        | 🔒️ Security      |
| `chore/`    | General maintenance, dependency updates, tooling, etc. | 🛠️ Maintenance   |

More labels, such as 🚑️ Hotfix, are listed in [`labels.yml`](../configs/conventions/labels.yml). Add them by hand where they fit.
