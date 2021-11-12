# The normal way


# Building a container image with Planemo
If the approach above fails, you can try to build the container from scratch. The most convenient way to do this is with the help of [Planemo](https://planemo.readthedocs.io/en/latest/). If you have Docker (and Docker access) on your own machine, you can install Planemo there. But Planemo has also been installed in the home directory of the SysAdmin user on `test.usegalaxy.no`:

```bash
ssh sysadmin@test.usegalaxy.no

cd planemo
source .venv/bin/activate
```
