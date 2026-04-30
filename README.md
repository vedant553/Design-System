# Design System Handover

This folder contains the complete Design System package extracted from the main workspace, ready to be uploaded to a separate GitHub repository.

## Contents

- `ui/`: Reusable UI component library (`@hryantra/ui`)
- `ui-audit/`: Audit and refactor documentation

## Recommended GitHub Upload Steps

1. Create a new GitHub repository (for example: `hryantra-design-system`).
2. Upload all files from this `design-system-handover` folder.
3. Keep the folder structure unchanged.

## Local Installation (inside another app)

After publishing this package to npm or using it as a Git dependency:

```bash
npm install <your-design-system-package>
```

Then import components from the package entrypoint.
