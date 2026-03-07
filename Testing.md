# Testing

## Run Tests in Xcode

Use `Product > Test` on the `ora` scheme.

## Run Tests from the CLI

```bash
xcodebuild test -scheme ora -destination "platform=macOS"
```

## Expectations

- New features should include appropriate coverage
- Existing tests should continue to pass
- Changes should build cleanly

## Related

- [Development Setup](Development-Setup)
- [Contributing](Contributing)
