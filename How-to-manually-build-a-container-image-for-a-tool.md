# The normal way


# Building a container image with Planemo
If the approach above fails, you can try to build the container from scratch. The most convenient way to do this is with the help of [Planemo](https://planemo.readthedocs.io/en/latest/). If you have Docker (and Docker access) on your own machine, you can install Planemo there, but Planemo has also been installed in the home directory of the SysAdmin user on `test.usegalaxy.no`:

```bash
ssh sysadmin@test.usegalaxy.no

cd planemo
source .venv/bin/activate
```
Obtain the XML tool wrapper file for the tool and execute the following command to create a docker image based on the `<requirements>` listed in the wrapper. Note thay you may need to run this command, and other Docker commands below, as `sudo` (at least if you are sysadmin at test.usegalaxy.no).

```bash
planemo mull <toolwrapper.xml>
```
If some of the required packages are in non-standard Conda channels, such as e.g. HCC, you can use the `--conda_channels` option to explicitly list them:

```bash
planemo mull --conda_channels "HCC,iuc,conda-forge,bioconda,defaults" <toolwrapper.xml>
```

