# Changelog

## [Unreleased]
### Added
- Spotless plugin

### Changed
- Configure Renovate
- feat: Updated changelog updater user
- Configure Mend Bolt for GitHub
- chore(deps): update plugin io.github.gradle-nexus.publish-plugin to v2
- chore(deps): update cimg/openjdk docker tag to v17.0.11
- chore(deps): update templates orb to v0.7.0
- fix(deps): update dependency org.junit.jupiter:junit-jupiter-api to v5.11.4
- fix(deps): update dependency org.projectlombok:lombok to v1.18.38
- chore(deps): update plugin org.sonarqube to v6.2.0.5505
- chore(deps): update plugin com.diffplug.spotless to v7.2.1
- fix(deps): update dependency org.junit.jupiter:junit-jupiter-api to v5.13.4
- chore(deps): update gradle to v9
- chore(deps): update cimg/openjdk docker tag to v17.0.21
- fix(deps): update dependency org.projectlombok:lombok to v1.18.48
- chore(deps): update plugin org.sonarqube to v6.3.1.5724
- fix(deps): update dependency org.junit.jupiter:junit-jupiter-api to v5.14.5
- fix(deps): update dependency org.spockframework:spock-core to v2.5-groovy-4.0
- chore(deps): update gradle to v9.9.4
- chore(deps): update cimg/openjdk docker tag to v25
- chore(deps): update plugin com.diffplug.spotless to v8
- chore(deps): update plugin org.sonarqube to v7
- fix(deps): update dependency org.junit.jupiter:junit-jupiter-api to v6

### Removed
- Dependency check plugin
- Coveralls plugin

## [0.3.0] - 2022-05-06
### Added
- Dependency check plugin

### Changed
- Publication of artifacts to Sonatype Nexus due to bintray sunset
- Upgraded dependency versions
- Used `publish.gradle` and `checks.gradle` from `gradle-includes`
- Refactored CI pipeline with proper gradle caching

## [0.2.0] - 2020-11-04
### Added
- [Issue 13](https://github.com/devatherock/simple-yaml/issues/13): Static method to generate yaml
- Usage instructions to readme

### Changed
- [Issue 8](https://github.com/devatherock/simple-yaml/issues/8): Rewrote in Java
- [Issue 15](https://github.com/devatherock/simple-yaml/issues/15): Made the fields final

## [0.1.0] - 2020-10-11
### Added
- [Issue 7](https://github.com/devatherock/simple-yaml/issues/7): Unit tests
- [Issue 10](https://github.com/devatherock/simple-yaml/issues/10): Code coverage badge

### Changed
- Used groovy version `2.5.7` to work with `scriptjar`
- Included groovy as a `compileOnly` dependency to prevent runtime version conflicts
- Corrected applying quotes to numeric fields

## [0.0.1] - 2020-04-12
### Added
- Initial version written in groovy. Converts a `java.util.Map` into YAML