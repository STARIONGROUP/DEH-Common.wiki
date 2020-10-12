## Development Environment

The DEHP Common Library is developed using Visual Studio 2019.

The following tools are used by the RHEA development team:

  - Visual Studio 2019 Professional (Community Edtion will work as well)
  - Resharper Ultimate 2019.3 or later
  - Git Extensions

## Build

The DEHP Common Library solution contains two *build* configurations:

  - debug: used while developing new features
  - release: used to create a build for release

### Modifying the Github Token

  - Create an access token that has the right to publish packages.
    - This token should belong to a machine user
    - Encrypt the generated token with [AppVeyor](https://ci.appveyor.com/tools/encrypt)
    - Replace the newly encrypted token in the AppVeyor configuration file
