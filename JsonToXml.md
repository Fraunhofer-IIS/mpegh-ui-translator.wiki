
# About
The **[mpeghuitranslator][]** repository provides a command-line program that takes a JSON (as defined in the `json_schema/` folder of this project) file as input and outputs a list of XML strings containing MPEG-H 3D Audio UI Manager ActionEvents for the changes represented by the input file.
If an additional `<baseline XML file>` command-line argument is given, ActionEvent XML strings are generated for all changes between this baseline MPEG-H 3D Audio UI Manager AudioScene and the given JSON state.
If no additional `<baseline XML file>` command-line argument is specified, ActionEvent XML strings are only generated for changes which do not require an active AudioScene, e.g. changing the interface language.
Refer to the [MPEG-H 3D Audio UI Manager XML format][] specification for which ActionEvents require an active AudioScene.

# How to build

To build `json_to_xml` set `mpeghuitranslator_BUILD_BINARIES` variable while configuring the project using CMake:
```
$ cmake -S mpeghuitranslator -B build -DCMAKE_BUILD_TYPE=Release -Dmpeghuitranslator_BUILD_BINARIES=ON
```
Read [build instructions](Build-instructions) to learn how to configure and build the project.

If the build process is successfully finished, **json_to_xml** can be found in the _build/bin_ folder

# Usage
```
json_to_xml <JSON file> [<baseline XML file>]
```

# Arguments

<dl>
  <dt><strong>&lt;JSON file&gt;</strong></dt>
  <dd>The JSON file path to generate MPEG-H 3D Audio UI Manager ActionEvents for.</dd>
  <dt><strong>&lt;baseline XML file&gt; (optional)</strong></dt>
  <dd>The baseline MPEG-H 3D Audio UI Manager AudioScene XML file to generate ActionEvents for the difference between the JSON file and this reference.</dd>
</dl>

# Example

```
json_to_xml json_file.json
```
```
json_to_xml json_file.json reference_scene.xml
```

[mpeghuitranslator]: https://github.com/Fraunhofer-IIS/mpegh-ui-translator
[MPEG-H 3D Audio UI Manager XML format]: https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-UI-manager-XML-format
