# XcodeGen Workflow

Ora uses XcodeGen to generate `Ora.xcodeproj` from `project.yml`.

## Rule

Treat `project.yml` as the editable project definition. Do not hand-maintain generated project settings in `Ora.xcodeproj`.

## Common Workflow

1. Update `project.yml`
2. Regenerate the project
3. Open Xcode and verify the change

```bash
xcodegen
open Ora.xcodeproj
```

## What Lives in `project.yml`

- package dependencies
- target settings
- build configurations
- entitlements and Info.plist values
- scheme configuration

## Related

- [Development Setup](Development-Setup)
- [Project Structure](Project-Structure)
