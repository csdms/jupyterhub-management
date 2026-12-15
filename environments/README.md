# environments

Conda environment files that map to Jupyter kernels on EarthscapeHub.

## Install

### Python

For Python kernels,
the environment must contain the *ipykernel* package.

To install the kernel, run the following from within the activated environment:
```sh
sudo -E python -m ipykernel install --name environment-name --display-name "DisplayName" --prefix /opt/tljh/user
```
The new kernel will be immediately available.

### R

For R kernels,
the environment must contain the *irkernel* (or from conda, *r-irkernel*) package.

To install the kernel, execute the following from within R, using `sudo -E R`:
```r
IRkernel::installspec(name = 'environment-name', displayname = 'DisplayName', user = FALSE, prefix = '/opt/tljh/user', verbose = TRUE)
```
The new kernel will be immediately available.

## Uninstall

List installed kernels:
```sh
jupyter kernelspec list
```

Remove a kernel:
```sh
sudo -E jupyter kernelspec uninstall KERNEL_NAME
```

_Reference:_

* https://jupyter-client.readthedocs.io/en/stable/kernels.html#kernel-specs
* https://discourse.jupyter.org/t/remove-environments-from-the-jupyter-lab-launcher/762/5
