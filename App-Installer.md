## Json Config Format
The `app-install-config.json` file has 3 objects inside, and each one contains a collection of configs to install apps using different approaches:
- `winget-packages`: Collection of app configs installed using `winget`.
  - `package-id`*[string]*:
  - `package-alias`*[string]*:
  - `silent`*[bool]*:
  - `location`*[string]* **(optional)**:
  - `package-extra-parameters`*[string]* **(optional)**:
  - `post-install-script-path`*[string]* **(optional)**:
  - `post-install-script-requires-admin`*[bool]* **(optional)**:
- `win-store-installers`
  - `app-id`
  - `app-alias`
- `standalone-installers`
  - `requires-admin`
  - `app-alias`
  - `script-path`
  - `installation-path`