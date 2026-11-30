# es-engine-action

Test, plan and deploy [es-engine](https://es-engine.gerberservices.com) definition files from GitHub Actions.

```yaml
- uses: actions/checkout@v4
- uses: gerber-services/es-engine-action@v1
  with:
    command: plan            # test, plan or deploy
    files: engine            # definition files or directories
    # tests: engine/tests    # command test: a test file or directory
    api-key: ${{ secrets.ENGINE_API_KEY }}
```

A complete workflow: https://es-engine.gerberservices.com/cli/definitions.yml. Docs: https://es-engine.gerberservices.com/docs/.
