The `setup.yml` is a file which includes the properties of a package that is posted on the scoop repository. 

An example file is shown below:

```yml
package_name: "Generic"
package_version: "1.0.0"
description: "Lorem ipsum Dolor"
package_location: "https://packages.blazehosted.ml/dynex/generic.zip"
publisher_website: "https://example.com"
type: "backend/bundle" # Could be either [backend/bundle, backend/binary], PAKCHUNK or DLL. Here it is set as backend/bundle
create_shortcut: True # TBD. This property is unsupported at this time
```

## `Type`

The `type` property is what describes what type of package this is. There are a total of **THREE** types of packages which can currently be posted to Scoop.

### Types

- Backend
  - `backend/binary`
  - `backend/bundle`
- PAKCHUNK
- DLL


## Backend Type

For backend there are **two** subtypes which may be put. 

- In the case of `backend/binary`, it is to be put only when **the backend does not consist of loose files/source code.** Something like [**Rift**](https://discord.gg/RiftFN), where everything is encased into a single, compiled executable file.

- In the case of `backend/bundle`, it is to be put only when **the backend DOES include loose files/source code.** Something like [**Dynamite**](https://github.com/Trail-Blaze/dynamite-core), where everything is run off of the source code.

