
# About
The **[mpeghuitranslator][]** repository provides command-line program for debugging and testing purposes that validates a given JSON file against the [JSON Schema][] files defined via its command-line arguments (e.g. the proposed JSON format for application standards defined in the `json_schema/` folder of this project).

```
NOTE: The validator does not fully support the JSON Schema standard, but only the functionality required to validate the JSON Schema used in this project.
```

# How to build

To build `schema_validator` set `mpeghuitranslator_BUILD_BINARIES` variable while configuring the project using CMake:
```
$ cmake -S mpeghuitranslator -B build -DCMAKE_BUILD_TYPE=Release -Dmpeghuitranslator_BUILD_BINARIES=ON
```
Read [build instructions](Build-instructions) to learn how to configure and build the project.

If the build process is successfully finished, **schema_validator** can be found in the _build/bin_ folder

# Usage
```
schema_validator <json file> <schema files>...
```

# Arguments

<dl>
  <dt><strong>&lt;json file&gt;</strong></dt>
  <dd>The JSON file to read and validate against the JSON Schema specified.</dd>
  <dt><strong>&lt;schema files&gt;</strong></dt>
  <dd>The list of JSON Schema files specifying the schema which the JSON file is tested against.</dd>
</dl>

# Example

```
schema_validator file.json json_schema/POST/*.json
```

[mpeghuitranslator]: https://github.com/Fraunhofer-IIS/mpegh-ui-translator
[JSON Schema]: https://json-schema.org/
