# Error Code Crawler Maven Plugin 2.1.4, released 2026-??-??

Code name: Fixed vulnerability CVE-2026-119078 in commons-codec:commons-codec:jar:1.19.0:compile

## Summary

This release fixes the following vulnerability:

### CVE-2026-119078 (CWE-1068) in dependency `commons-codec:commons-codec:jar:1.19.0:compile`
Apache Commons Codec's Blake3 class documented the output of its doFinalize methods as depending on any previously finalized bytes, so that consecutive calls would return different output. In fact, doFinalize does not change the hash state: calling it again without supplying more input returns the same bytes. The key-derivation example in the class Javadoc, shipped since 1.16.0, derives two keys with two consecutive doFinalize calls. Code that follows it gets identical keys, so the separation between the derived keys is lost. The same applies to any application that calls doFinalize more than once on one instance and expects new output each time.

This issue affects Apache Commons Codec from 1.16.0 before 1.23.0.

Version 1.23.0 corrects the documentation, but the behavior of doFinalize is unchanged. Upgrading alone does not fix affected code. Users should check their applications for repeated doFinalize calls on the same Blake3 instance and derive multiple keys by requesting the combined length in one call and splitting the output, as the updated Javadoc shows.
#### References
* https://guide.sonatype.com/vulnerability/CVE-2026-119078?component-type=maven&component-name=commons-codec%2Fcommons-codec&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1
* http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2026-119078
* https://lists.apache.org/thread.html/ol71kdgopfxwlxgqmkd0jrfcw05wdq5z
* http://www.openwall.com/lists/oss-security/2026/11/09/29

## Security

* #145: Fixed vulnerability CVE-2026-119078 in dependency `commons-codec:commons-codec:jar:1.19.0:compile`

## Dependency Updates

### Compile Dependency Updates

* Updated `com.fasterxml.jackson.dataformat:jackson-dataformat-yaml:2.22.4` to `2.23.0`
* Updated `com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.22.4` to `2.23.0`

### Test Dependency Updates

* Updated `com.exasol:maven-plugin-integration-testing:1.1.5` to `2.0.0`
* Removed `org.apache.maven.shared:maven-verifier:1.8.0`
* Updated `org.jacoco:org.jacoco.agent:0.8.15` to `0.8.16`

### Plugin Dependency Updates

* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.3` to `2.1.4`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`
* Updated `org.apache.maven.plugins:maven-failsafe-plugin:3.6.0` to `3.6.1`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`
