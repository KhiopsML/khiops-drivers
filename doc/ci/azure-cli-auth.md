# CI - Azure CLI authentication

It is complex but feasible to enable the drivers to access the Azure cloud session obtained by the action `azure/login`.

- The Azure CLI tool, `az`, is used by the action `azure/login` to authenticate to the Azure cloud.
- The Azure C++ SDK, used by the Azure driver, internally runs `az` as a subprocess to retrieve the Azure cloud session.

When run, `az` uses, as a configuration directory, `$AZURE_CONFIG_DIR`, if `AZURE_CONFIG_DIR` env var is set and not empty, `~/.azure` otherwise.
`~` is resolved to `$HOME` if `HOME` is defined, otherwise to the user's home directory (for example, on Linux, it is the directory specified in `/etc/passwd`).

In CI environment, `HOME` is set to some value and, on Windows only, `AZURE_CONFIG_DIR` to some (other) value.

The SDK runs the `az` subprocess with a limited environment where environment variables `HOME` and `AZURE_CONFIG_DIR` are not transmitted from the SDK's environment.
This means that the `az` subprocess will have no `HOME` env var defined and that `~` will be resolved to some path that may be different than the value of the `HOME` env var set in the CI environment.

The environment variables that are transmitted by the SDK to the `az` subprocess are:

  - on Linux and macOS: only `PATH`
  - on Windows: `$env:PATH`, `$env:SystemRoot` and `$env:USERPROFILE`

So, by default (without explicitly setting any environment variable):

|                                          | Linux                 | macOS                  | Windows                       |
|-----------------------------------------:|:----------------------|:-----------------------|:------------------------------|
|      `AZURE_CONFIG_DIR` env var (CI env) | *not set*             | *not set*              | `C:\azureCli`                 |
|                  `HOME` env var (CI env) | `/github/home`        | `/Users/runner`        | `c:/Users/runneradmin`        |
|           `USERPROFILE` env var (CI env) | *not set*             | *not set*              | `C:\Users\runneradmin`        |
| `AZURE_CONFIG_DIR` env var (limited env) | *not set*             | *not set*              | *not set*                     |
|             `HOME` env var (limited env) | *not set*             | *not set*              | *not set*                     |
|      `USERPROFILE` env var (limited env) | *not set*             | *not set*              | `C:\Users\runneradmin`        |
|            User's home dir (limited env) | `/root`               | `/Users/runner`        | `C:\Users\runneradmin`        |
|                          ~ (limited env) | `/root`               | `/Users/runner`        | `c:/Users/runneradmin`        |
|                  Action's `az` writes to | `/github/home/.azure` | `/Users/runner/.azure` | `C:\azureCli`                 |
|                    SDK's `az` reads from | `/root/.azure`        | `/Users/runner/.azure` | `C:\Users\runneradmin\.azure` |
|                                   Match? | No                    | Yes                    | No                            |

As we can see, on Linux and Windows, by default, the SDK will not be able to detect the Azure session obtained by the action `azure/login`.
So, we have to make sure that the Azure configuration directory paths used by the action's `az` process and by the SDK's `az` process match.