_JCF: as of Nov-12-2025, the `grpc` which is Spack-installed on `/cvmfs` is v1.65.1, while the `grpc` in the Python `.venv` is v1.75.0. It's the former which is used to generate `druncschema` code off of `druncschema`'s `*.proto` files; while updating the `/cvmfs` installation of `grpc` to v1.75.0 would have undesirable knock-on effects right now, it's possible to locally install it as described here._

```
. /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
dbt-create -s -n last_fddaq   # The -s enables local Spack installations
cd <created work area>
source ./env.sh
cp -rp /cvmfs/dunedaq.opensciencegrid.org/spack/externals/ext-v2.2/spack-0.22.0/spack-repo-externals/packages/grpc .spack/spack-repo/packages/
cp -rp /home/nfs/jcfree/daqbuild_nov12/.spack/var/spack/repos/builtin/packages/abseil-cpp .spack/spack-repo/packages/
```
Now - keeping in mind Python's whitespace rules - add this to `.spack/spack-repo/packages/grpc/package.py`:
```
version("1.75.0", sha256="31d6c01c3bfa0a3584532665715e487703eb10d76bb30b4875e57d139c13bbf9")
```
and add this to `.spack/spack-repo/packages/abseil-cpp/package.py`:
```
version(
        "20240722.0", sha256="f50e5ac311a81382da7fa75b97310e4b9006474f9560ac46f54a9967f07d4ae3"
    )
```
and now install like this:
```
spack install grpc@1.75.0 ^abseil-cpp@20240722.0
```
The installation will take a couple of minutes. 

Once installed, you can load in `grpc` so if you build `druncschema` using `dbt-build` the `grpc_cpp_plugin` corresponding to the new installation will be picked up:
```
spack load grpc@1.75.0
spack load gcc@13.2.0
```
