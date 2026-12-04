# Setup Trypillia

A GitHub Action to set up the Trypillia programming language environment. It automatically builds the Trypillia compiler natively and adds it to your `$PATH`.

## Usage

Use this action in your GitHub Actions workflows to easily run Trypillia scripts or tests.

```yaml
name: Trypillia CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Trypillia
        uses: trypillia/setup-trypillia@v2
        with:
          version: 'latest'
          
      - name: Run Tests
        run: trypillia test.try
```

## Inputs

| Name | Description | Default |
| --- | --- | --- |
| `version` | Version, branch, or commit SHA of `trypillia-language` (`latest` tracks `main`) | `latest` |
| `cache` | Cache compiled `trypillia` and `trypillia-test` binaries via `actions/cache` | `true` |

## Outputs

| Name | Description |
| --- | --- |
| `sha` | Resolved commit SHA of `trypillia-language` |
| `cache-hit` | Whether compiled binaries were restored from cache (`true` / `false`) |

## How it works

1. Resolves the target commit SHA of `trypillia-language` using `git ls-remote` (without cloning).
2. Looks up compiled binaries in `actions/cache` keyed by `trypillia-<os>-<arch>-<sha>`.
3. On a cache miss, performs a shallow fetch (`--depth 1`), compiles `trypillia` and `trypillia-test` in `Release` mode (using Ninja when available), and caches them in `~/.trypillia/bin`.
4. Installs both binaries into `~/.local/bin` and adds `~/.local/bin` to `$GITHUB_PATH`.

## Contributing

Contributions are welcome and appreciated! Here's how you can contribute:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing coding style.

## License

This project is licensed under the CSSM Unlimited License v2.0 (CSSM-ULv2). See the [LICENSE](LICENSE) file for details.
