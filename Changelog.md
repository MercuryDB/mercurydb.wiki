# Changelog
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).


## [Unreleased 0.6.3][unreleased]
### Added
* HgQueryGraph for complex or recursive queries

### Changed
* All dependencies have specific versions to make Maven Central happy

### Fixed
* Improvements to Gradle build script stability
* HgValues no longer query inherited methods
* Performance improved by using IdentityHashSet instead of List for table entries


## [0.6.2] - 2015-05-05
### Added
* Ability to publish artifacts to Maven Central
* Corresponding [hgdb-examples](https://github.com/MercuryDB/hgdb-example) project
* Suggested build script can now depend on our library in Maven Central

### Changed
* Moved from a personal Github account to an organization account to group projects and reflect that this was designed and developed by a group

### Fixed
* Improvements to Gradle build script stability
* Bug in predicate sort function (see [1475b1e](https://github.com/MercuryDB/mercurydb/commit/1475b1e78f97df8cdf9d2530aada90fdd5c16b65))


## [0.6.1] - 2015-04-23
### Added
* Main API frozen, should change infrequently enough that it can be used significant without worry of incompatible changes
* Queries
* Joins
* Table Aliases for self-joins
* Code generation for table classes from schema classes
* Value and Update annotations for describing a schema
* Ordered and unordered indexes
* Basic join order optimizations (predicate sorting)
* Multiple join algorithms used depending on situation


[unreleased]: https://github.com/mercurydb/mercurydb/compare/0.6.2...HEAD
[0.6.2]: https://github.com/mercurydb/mercurydb/compare/0.6.1...0.6.2
[0.6.1]: https://github.com/MercuryDB/mercurydb/compare/269e9461...0.6.1