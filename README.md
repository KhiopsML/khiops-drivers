# Khiops Drivers

This repository contains cloud storage drivers for the [Khiops](https://khiops.org/) AutoML suite.
There are drivers for:
- Microsoft Azure Cloud Storage;
- Google Cloud Storage (also known as GCS);
- Amazon S3 Cloud Storage.

Each driver is implemented as a cross-platform C++ library.
Each driver is a layer above the corresponding C++ cloud storage library, exposing the storage access functions as a shared library conforming to the Khiops storage driver interface.

## Features

Some functions exposed by the driver libraries mimics functions of C's standard library. Other mimics common shell commands.

| Feature                           | Azure driver | GCS driver | S3 driver |
| --------------------------------- | :----------: | :--------: | :-------: |
| Read/write access to remote blobs | ✔            | ✔          | ✔         |
| Read/write access to remote files | ✔            |            |           |
| Log to file or standard streams   | ✔            | ✔          | ✔         |

## Repository layout

- `/.github/`: CI scripts.
- `/doc/`: technical documentation on specific topics.
- `/khiops_data/`: test data used by the GoogleTest test suites. They contain the Adult dataset as does Khiops's own test data, but some files are split as "multifiles". These data are in this repo for the sole purpose of re-uploading them to cloud storage services if needed.
- `/LearningTestTool/`: the LearningTest Tool as used by Khiops's own tests.
- `/python-packaging/`: scripts and configuration files to allow packaging the drivers as separate Python packages.
- `/src/`: source code of the drivers.
- `/test/`: source code of the tests.
- `/vcpkg/`: the vcpkg Git submodules of each driver.

## Installing the drivers

The [Releases](https://github.com/KhiopsML/khiops-drivers/releases) page allows you to download the drivers in various package formats for various operating systems.
On [this page](https://khiops.org/setup), you can look for the drivers' section of the Khiops documentation for detailed installation instructions.
If Khiops is installed, the command `khiops -s` lists the installed drivers.

## Using the drivers

To use the drivers you need to authenticate to the cloud storage services you want to access; see the [authentication section](#authenticating-to-cloud-storage-services) for instructions.

The drivers can log to files or standard streams. This can be useful if you encounter difficulties using them. See the [logging section](#logging-to-files-or-standard-streams) for instructions.

### Authenticating to cloud storage services

This section explains how to authenticate to the cloud storage services supported by the drivers.
You will have to authenticate before using Khiops and its drivers, otherwise errors will arise, telling you that you do not have access to the remote data objects.

#### Authenticating to Microsoft Azure cloud storage services

The supported methods of authentication are:

- connection string
- environment credentials (client ID + client secret or certificate environment variables)
- workload identity credentials
- managed identity credentials
- Azure CLI credentials

The documentation of the Azure CLI is [here](https://learn.microsoft.com/en-us/cli/azure/?view=azure-cli-latest).
Its most basic authentication usage is a simple shell command: `az login`.

#### Authenticating to Google Cloud Storage services

In order to access the data stored on a GCS bucket, in most cases a valid authentication is required. The Khiops GCS driver by default uses the standard [Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc) authentication. This means that once you have valid credentials setup in your environment, Khiops will be using these exactly like your Python script or Google provided tools like gcloud or gsutil.

In order to setup your local environment with these credentials (assuming you have installed the [gcloud CLI](https://cloud.google.com/sdk/docs/install)), you will have to do the following:

    gcloud init
    gcloud auth application-default login

Voilà! You now have access to your data in GCS buckets!
The exact same authentication mechanism will allow a containerized Khiops script to run on the Google infrastructure.

#### Authenticating to Amazon S3 cloud storage services

In order to access the data stored on a S3 bucket, in most cases a valid authentication is required. Generally speaking, the Khiops S3 driver supports the same configuration options as the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html#welcome-versions-v2). More specifically, the Khiops S3 driver supports credentials and configuration options provided either via configuration files or environment variables - please refer to the Amazon documentation for the detailed explanations. This means that once you have valid credentials setup in your environment, Khiops will be using these exactly like your Python script or Amazon provided tools.

A typical file-based configuration is composed by the pair of `config` and `credentials` files located in the _$HOME/.aws_ folder.

> **Note:** On Windows, you may need to declare the `HOME` environment variable (to the same value as `USERPROFILE` or any directory where you put the config and credential files).

`config`

    [default]
    region=us-east-1
    endpoint_url = https://my-server.cloudprovider.com

`credentials`

    [default]
    aws_access_key_id = AKIAIOSFODNN7EXAMPLE
    aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

Alternatively you can use pass the configuration options and credentials via environment variables (this way you do not need the `HOME` environment variable declared):

    export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
    export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
    export AWS_DEFAULT_REGION=us-east-1
    export AWS_ENDPOINT_URL=https://my-server.cloudprovider.com

Voilà! You now have access to your data in S3 buckets!

### Logging to files or standard streams

You can log information, warnings, errors and debug traces to a file using the following environment variables (they must both be defined to log anything):
- `<driver name>_DRIVER_LOGFILE`: path to the log file (which does not have to already exist);
- `<driver name>_DRIVER_LOGLEVEL`: available values are `off`, `critical`, `error`, `warning`, `info`, `debug`, `trace` (they are actually the values of the _spdlog_ logging library).
Replace `<driver name>` with the correct value depending on the driver from which you want the logs:

| Driver        | `<driver name>_DRIVER_LOGFILE` | `<driver name>_DRIVER_LOGLEVEL` |
| ------------- | ------------------------------ | ------------------------------- |
| Azure driver  | AZURE_DRIVER_LOGFILE           | AZURE_DRIVER_LOGLEVEL           |
| GCS driver    | GCS_DRIVER_LOGFILE             | GCS_DRIVER_LOGLEVEL             |
| S3 driver     | S3_DRIVER_LOGFILE              | S3_DRIVER_LOGLEVEL              |

You can define `<driver name>_DRIVER_LOGFILE` to be `/dev/stderr` or `/dev/stdout` if you want to log to standard error or standard output, respectively.

For example, if we want the Azure driver to log warnings and more critical information to stderr, we have to set two environment variables before using Khiops:
~~~ bash
export AZURE_DRIVER_LOGFILE=/dev/stderr
export AZURE_DRIVER_LOGLEVEL=warning
~~~

## Advanced usage

This section explains advanced usage such as building, packaging or working on the drivers.

Minimal C++ version needed to compile each driver: C++ 14.

Testing library: GoogleTest.

CMake is used to generate the build systems for each driver.

CMake presets are available, using Ninja as the default generator.

> **Multiconfiguration generators are not supported.**

Each driver must have its own build system because they have different vcpkg toolchains.
The reason for this is that they depend on different versions of vcpkg.
Thus, this repository contains three Git submodules, each referencing a different revision of vcpkg.

Building the drivers in debug mode on GNU/Linux enables sanitizers. This may be useful, for example, to detect memory leaks.

### Building the drivers

The repository exposes a single top-level `CMakeLists.txt` and a single top-level `CMakePresets.json`.

The presets configure one driver at a time. This keeps the three dedicated `vcpkg` versions isolated.

Available configure presets:

- `azure-dbg`
- `azure-dbg-testing`
- `azure-rel`
- `azure-rel-testing`
- `gcs-dbg`
- `gcs-dbg-testing`
- `gcs-rel`
- `gcs-rel-testing`
- `s3-dbg`
- `s3-dbg-testing`
- `s3-rel`
- `s3-rel-testing`

See the section [Working on the drivers](#working-on-the-drivers) for detailed instructions on how to build and test the drivers.

### Packaging the drivers

All package formats use CPack, with the exception of Python packaging.
Python packaging still uses CMake to configure and build the drivers but CMake is not called directly; instead, the Python package build system *scikit-build-core* calls CMake.

### Working on the drivers

#### Convenience shell aliases

On GNU/Linux (and probably macOS), you can run `source ./dev.sh` to load handy aliases into your current shell session.

This is merely to save some typing but could safely been removed if not used.

The file [dev.sh](./dev.sh) contains aliases to:
- generate the build system with CMake
- build the drivers with CMake
- execute tests with CTest.

#### Building and testing the drivers

It is convenient to use the CMake presets defined in the _CMakePresets.json_ file to build and test the drivers.
The presets will ease your work a lot by setting:
- the generator (Ninja);
- an output path that will avoid conflicts between drivers;
- the path to the toolchain file of the vcpkg revision that is specific to each driver;
- the path to the directory containing the vcpkg manifest file;
- the driver-specific URL prefix of the URLs used in tests;
- _and more..._

This is an example workflow for the Azure driver:
1. Generate the build system with tests enabled (so that building will compile the tests too, not just the driver):
   ~~~ bash
   cmake --preset azure-dbg-testing
   ~~~
2. Build the driver and the (previously enabled) tests, with parallelization enabled (note that the `-j` option is unnecessary with Ninja which enabled parallelization by default):
   ~~~ bash
   cmake --build --preset azure-dbg-testing -j
   ~~~
3. Launch the tests, stopping on first failure, using the test blob storage service.
   ~~~ bash
   ctest --preset azure-dbg-testing-blob --stop-on-failure
   ~~~

And now, the same with the help of the aliases:
1. Generate the build system with tests enabled (so that building will compile the tests too, not just the driver):
   ~~~ bash
   cmg-azure-dbg
   ~~~
2. Build the driver and the (previously enabled) tests, with parallelization enabled:
   ~~~ bash
   cmb-azure-dbg
   ~~~
3. Launch the tests, stopping on first failure, using the test blob storage service.
   ~~~ bash
   cmt-azure-dbg-blob
   ~~~