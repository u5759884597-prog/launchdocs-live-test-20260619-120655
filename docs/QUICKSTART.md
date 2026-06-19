# Quickstart

Complete these steps to verify the main workflow.

## Install

```bash
pip install launchcart
launchcart init
```

## Steps

1. Create a product brief JSON file.
2. Run `launchcart compile --input sample_product_brief.json --platform github`.
3. Run `launchcart validate --pack output_pack/github`.
4. Run a dry-run install plan before opening a PR.

## Expected result

You should have a working local setup and a clear path to examples in docs/EXAMPLES.md.
