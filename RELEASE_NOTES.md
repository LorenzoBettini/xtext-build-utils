# Xtext Build Utils: Release notes

This page describes each release's noteworthy improvements and possible required manual changes to be applied.

## 0.27.0

* Xtext 2.45.0, MWE2 2.28.0, Eclipse 2026-12
* The example DSL POMs declare the Xtext generator dependencies under `exec-maven-plugin` and use the plugin classpath for MWE2 generation, matching the Xtext project wizard.

## 0.26.0

* Java 25
* Xtext 2.44.0, MWE2 2.27.0, Eclipse 2026-09
* Tycho 5.0.4
* Removed the Xtext web example, which is no longer supported
* Closed issues: https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.26.0
* Closes PRs: https://github.com/LorenzoBettini/xtext-build-utils/pulls?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.26.0

## 0.25.0

* Java 21
* Xtext 2.43.0, MWE2 2.26.0, Eclipse 2026-06
* Tycho 5.0.3
* Closed issues: https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.25.0
* Closes PRs: https://github.com/LorenzoBettini/xtext-build-utils/pulls?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.25.0

## 0.24.0

* Xtext 2.42.0, MWE2 2.25.0, Eclipse 2026-03
* Tycho 5.0.2
* Closed issues: https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.24.0
* Closes PRs: https://github.com/LorenzoBettini/xtext-build-utils/pulls?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.24.0

## 0.23.0

* Xtext 2.41.0, MWE2 2.24.0, Eclipse 2025-12
* Tycho 5.0.1 (Use the `org.eclipse.tycho:tycho-eclipse-plugin:eclipse-run` instead of the one from extras, which has been removed)
* https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.23.0

## 0.22.0

* Xtext 2.40.0, MWE2 2.23.0, Eclipse 2025-09
* Tycho 5.0.0
* https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.22.0

## 0.21.0

* Xtext 2.39.0, MWE2 2.22.0, Eclipse 2025-06
* Tycho 4.0.13
* https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.21.0

## 0.20.0

* Deploy to the new Central repository
* https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.20.0

## 0.19.0

* Xtext 2.38.0, MWE2 2.21.0, Eclipse 2025-03
  * Remember to add
    ```xml
    <targetJRE path="org.eclipse.jdt.launching.JRE_CONTAINER/org.eclipse.jdt.internal.debug.ui.launcher.StandardVMType/JavaSE-21"/>
    ```
    in the `.target` file.
* Tycho 4.0.12
* https://github.com/LorenzoBettini/xtext-build-utils/issues?q=is%3Aissue%20state%3Aclosed%20milestone%3A0.19.0

## 0.18.0

* Xtext 2.37.0, MWE2 2.20.0, Eclipse 2024-12
* Tycho 4.0.10

### Manual changes

* Use `org.eclipse.xtext.xtext.generator.dependencies` in the `build.properties` of the DSL project in `additional.bundles` removing all the listed dependencies the wizard used to generate.

## 0.17.0

* Xtext 2.36.0, MWE2 2.19.0, Eclipse 2024-09
* Tycho 4.0.9

### Manual changes

* Remove from MANIFESTs possible occurrences of old and removed bundles `org.eclipse.xtext.junit4` and `org.eclipse.xtext.xbase.junit`.
* In the DSL `build.properties`, change `org.apache.commons.logging` to `org.apache.commons.commons-logging`.
* In the `.target` file, in the 2024-09 location, add
```xml
<unit id="org.apache.commons.commons-logging" version="0.0.0"/>
```
.
