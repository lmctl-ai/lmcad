# Build and test

This checkout validates examples against released hosts. The commands below passed locally with `lmscript` and the required hosts available.

From the checkout root, syntax-check the installer and check every tracked example.

```sh
bash -n scripts/install-hosts.sh
git ls-files -z 'examples/*.lms' | xargs -0 -r -n 1 lmscript --check
```

From an empty directory, run the example using its absolute path. The verified run wrote `images/box-volume.png` and passed the example's volume assertion.

```sh
lmscript /path/to/lmcad/examples/box-volume.lms
```

The [public workflow](../.github/workflows/public-ci.yml) runs on manual dispatch. It sets up Node.js 24, installs the pinned lmctl package and released hosts, validates README links and autorun targets, and checks examples with `lmscript --check`. It pins lmctl 0.2.420, which lacks `run_lmcode`, so the example check is expected to fail on the current examples until the pin is raised. The workflow's README validation step also passed locally.

The [README](../README.md#test) describes implementation tests and a CMake sanitizer build. Those commands require the private source checkout.
