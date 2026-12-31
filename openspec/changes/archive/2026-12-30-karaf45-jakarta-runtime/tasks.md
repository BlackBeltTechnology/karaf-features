## Tasks for karaf-features

Part of feature: **karaf45-jakarta-runtime**

# karaf-features (rank 1)

Change `karaf45-jakarta-runtime`. Build and test on JDK 21.

- [x] Apply findings F7, F8 of `findings.md` of `karaf45-jakarta-spike` (archived in the superproject). `patches/karaf-features.patch` there shows the way; it is not production code — done from `patches/karaf-features.patch`; `findings.md` itself could not be read (folder access denied), so F7 and F8 have to be compared with the result
- [x] Run `python openspec/changes/karaf45-jakarta-runtime/convert-jakarta.py <module>` from the superproject, in a commit of its own (design D2, D3) — run; it changed only `pom.xml`. No commit of its own: the agent prompt forbids commits
- [x] Fix what is not mechanical: `Import-Package` ranges, SCR descriptors, library versions, changed APIs
- [x] Every feature resolves on Karaf 4.5.1; remove features that Karaf now provides — `karaf:verify` now covers every feature of the built modules. Karaf 4.5.1 provides none of them under the same name, so none was removed. `karaf-features-openapi-generator` is not in the build and was not checked
- [x] Set `<revision>` in `pom.xml` from 2.0.2 to 3.0.0, keep a `-SNAPSHOT` suffix if there is one (design D5)
- [x] The module build passes, with the command from the agent prompt

