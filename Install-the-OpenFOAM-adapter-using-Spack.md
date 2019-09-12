:construction: **This page is under construction!** :construction: 

## Installing OpenFOAM and the OpenFOAM-adapter

One we have [preCICE installed through Spack](https://github.com/precice/precice/wiki/preCICE-with-Spack), we can also use Spack to install the OpenFOAM-adapter:

```bash  
$ spack install of-precice
```

If we don't want to build openFOAM from source, but rather use the one already present in the system (or install with the package manager) we need to add configuration in the `~/.spack/packages.yaml` as follows:
```yaml
packages:
  ...
  ...
  ...
  openfoam-org:
      paths:
        openfoam-org@5.0: /opt/openfoam5
      buildable: False
```

Openfoam is a [virtual dependency](https://spack.readthedocs.io/en/latest/basic_usage.html#virtual-dependencies)  (meaning it can satisfied both by `openfoam-com` and `openfoam-org`), so we want to select the provider for it.
```
$ spack install openfoam-org
```
*Note*: [Spack directly interprets `openfoam` as `openfoam-com`](https://spack.readthedocs.io/en/latest/package_list.html#openfoam). Beware that this can be problematic when combining `openfoam` and `openfoam-org` expressions.

As the OpenFOAM-adapter depends on preCICE, we might want to instruct spack to use the preCICE version we just built for installing `of-precice`. For this we can either supplement `spack install of-precice` with the identical specifications we used before (with selected boost libraries and Eigen versions and options ), or refer to the recent precice install by its hash:

```bash
$ spack find --long precice
-- linux-ubuntu18.04-x86_64 / gcc@7.3.0 -------------------------
dlukq7q precice@develop
```

Note that precice package we just installed is identified by the hash `dlukq7q`. Therefore we can reference it when installing the openfoam-adapter with:
```bash
$ spack install of-precice ^openfoam-org@5.0 ^/dlukq7q
```

# Troubleshooting

See our [Spack Troubleshooting in the preCICE wiki](https://github.com/precice/precice/wiki/preCICE-with-Spack).

