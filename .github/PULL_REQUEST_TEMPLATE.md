## Summary

Describe the change and its motivation.

## Verification

- [ ] `docker build -t image .`
- [ ] `docker run --rm image:latest sh -c 'go version && golangci-lint version && buf --version && protoc --version && make --version && gcc --version && node --version && npm --version && npx --version && prettier --version && git --version'`

Include relevant output and explain any checks that were not run.
