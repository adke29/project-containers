# Changelog

All notable changes to this project will be documented in this file.

## [2.10.0](https://github.com/adke29/project-containers/compare/v2.9.1...v2.10.0) (2026-12-04)

### Features

* migrate minio to rustfs ([b82c2dc](https://github.com/adke29/project-containers/commit/b82c2dc836e94ae8b8c737d21335968d86915831))

## [2.9.1](https://github.com/adke29/project-containers/compare/v2.9.0...v2.9.1) (2026-11-24)

## [2.9.0](https://github.com/adke29/project-containers/compare/v2.8.2...v2.9.0) (2026-11-24)

### Features

* add profiles ([2b70f8b](https://github.com/adke29/project-containers/commit/2b70f8bc9562ea44a3ebd56fa5d1886affb910ed))

## [2.8.2](https://github.com/adke29/project-containers/compare/v2.8.1...v2.8.2) (2026-11-23)

### Bug Fixes

* fix cannot connect to redis because sentinel url ([dd97116](https://github.com/adke29/project-containers/commit/dd9711614ee6204766dff25f55e1cb764eb6dfb1))
* fix error redis cannot start because port 6379 used ([baaafdd](https://github.com/adke29/project-containers/commit/baaafdd23fb1274047c32c53ec855592ce63e8a7))
* fix network conflict error ([dd41fa9](https://github.com/adke29/project-containers/commit/dd41fa98520596f48dc8c238b490ba983901b51f))

## [2.8.1](https://github.com/adke29/project-containers/compare/v2.8.0...v2.8.1) (2026-11-20)

### Bug Fixes

* fix port expose for redis ([0381c53](https://github.com/adke29/project-containers/commit/0381c530d6266162e4fd25b387107dd68e280233))

## [2.8.0](https://github.com/adke29/project-containers/compare/v2.7.0...v2.8.0) (2026-11-20)

### Features

* add redis sentinel ([ef9a563](https://github.com/adke29/project-containers/commit/ef9a563701dad38c740e746b1e24de29d4d305e3))
## [2.7.0](https://github.com/adke29/project-containers/compare/v2.6.0...v2.7.0) (2026-10-31)

### Features

* add opensearch replica ([1b2d0dd](https://github.com/adke29/project-containers/commit/1b2d0ddb7970a5ed1ab2f4d12226b66bcef8526d))
* update mongo to version 9 ([bd7df19](https://github.com/adke29/project-containers/commit/bd7df19d7dabe8be00e5b430b9ab40436461fe40))

### Bug Fixes

* use stable mongodb version ([7242c33](https://github.com/adke29/project-containers/commit/7242c331e92677058a3340c61b8723b0fd43f3c5))
## [2.6.0](https://github.com/adke29/project-containers/compare/v2.5.1...v2.6.0) (2026-10-18)

### Features

* add consul authentication ([53bd63f](https://github.com/adke29/project-containers/commit/53bd63f4c9f5c9be62db8d9fd49302c90eaf8150))
* add consul bootstrap ([7d4b602](https://github.com/adke29/project-containers/commit/7d4b60272bbed6b5f9120047e277dd8e13270bbf))
* add custom volume url ([19e1a41](https://github.com/adke29/project-containers/commit/19e1a419753464407961230d57cf73c794b5dcb2))

### Bug Fixes

* fix redis data mount ([f1e3c6f](https://github.com/adke29/project-containers/commit/f1e3c6f4e0b3ba3b33c433d8e12ae5d3da17ef63))
## [2.5.1](https://github.com/adke29/project-containers/compare/v2.5.0...v2.5.1) (2026-09-17)

### Bug Fixes

* change minio docker image because deprecated in docker hub ([d527077](https://github.com/adke29/project-containers/commit/d52707702a93f4300dd9efbaa9e94ca73a58a4ea))
## [2.5.0](https://github.com/adke29/project-containers/compare/v2.4.1...v2.5.0) (2026-09-08)

### Features

* add mariadb compose ([4ebd0ee](https://github.com/adke29/project-containers/commit/4ebd0ee819977b88edcac86383f273a6087d2565))
## [2.4.1](https://github.com/adke29/project-containers/compare/v2.4.0...v2.4.1) (2026-08-28)

### Bug Fixes

* use the latest supported enterprise feature minio ([105076d](https://github.com/adke29/project-containers/commit/105076ded5d563e1d34e0a7967176c8fb33c573c))
## [2.4.0](https://github.com/adke29/project-containers/compare/v2.3.0...v2.4.0) (2026-08-25)

### Features

* add keycloak ([5790e13](https://github.com/adke29/project-containers/commit/5790e13d3d613d36a90c5f3db5031db6aaef19e8))
## [2.3.0](https://github.com/adke29/project-containers/compare/v2.2.0...v2.3.0) (2026-08-14)

### Features

* add version for better stability ([50477e4](https://github.com/adke29/project-containers/commit/50477e4fd4fe00dc438f2b9cdcad2ab419223e8b))
## [2.2.0](https://github.com/adke29/project-containers/compare/v2.1.0...v2.2.0) (2026-08-11)

### Features

* add nats ([7038d74](https://github.com/adke29/project-containers/commit/7038d748b3fb24408d44fab561aff8dc62014aa9))
* upgrade pnpm ([2f39d67](https://github.com/adke29/project-containers/commit/2f39d671fe468d91f2952ab2bb396337352981dc))
## [2.1.0](https://github.com/adke29/project-containers/compare/v2.0.0...v2.1.0) (2026-08-11)

### Features

* add opensearch ([8102f20](https://github.com/adke29/project-containers/commit/8102f20a4e95979d735625112f1ac9703e7135a9))
* change volume to bind mount ([04246e5](https://github.com/adke29/project-containers/commit/04246e5aabc68da149507a2e2249eb6bc6914436))
## [2.0.0](https://github.com/adke29/project-containers/compare/v1.1.0...v2.0.0) (2026-08-06)

### ⚠ BREAKING CHANGES

* change to lighter container and compact compose

### Features

* add postgresql replica ([91040f1](https://github.com/adke29/project-containers/commit/91040f1d886778ab3925c53c91c27a2fc717ac14))
* add volumes for pgadmin ([5612c1b](https://github.com/adke29/project-containers/commit/5612c1b286922fedd1744757e08e2bb9efc705c4))
* change to lighter container and compact compose ([a909539](https://github.com/adke29/project-containers/commit/a90953937e1637fdb05b732c7a15e3c7de9ce669))
* migrate to mongo because mongodb community server is not supported in OrbStack ([5824565](https://github.com/adke29/project-containers/commit/58245653dc28f6af7629e5b8921eed20d700164a))
* **postgres:** add postgresql replica depends on primary ([537c87f](https://github.com/adke29/project-containers/commit/537c87f9c90b31612d26c5da36326c13eabed829))
* remove unused docker compose ([00e7bde](https://github.com/adke29/project-containers/commit/00e7bdeed07f46a7369b376f7523b9444cf3edd3))

### Bug Fixes

* fix error port in used ([6ce7bed](https://github.com/adke29/project-containers/commit/6ce7bed49d20ae84411a6ba803272a70215700be))
* fix healthcheck in mysql and postgres ([02a05fd](https://github.com/adke29/project-containers/commit/02a05fdf7c60e5bc8a24f888a112ba673d0d1536))
* fix mongodb cannot connect ([b28d913](https://github.com/adke29/project-containers/commit/b28d91376d2ebc66651d21a4f7e54174fce5defe))
* fix mysql error password ([b527d89](https://github.com/adke29/project-containers/commit/b527d89c77f3277ed0eeb94a37d7a7ac58179e2e))
## 1.1.0 (2026-04-25)


### Features

* add .versionrc.json ([b1382dd](https://github.com/adke29/project-containers/commit/b1382dd0a95a263bf4ab881f6ef11bb71391d3f7))
* add commit conventional components ([23e3e43](https://github.com/adke29/project-containers/commit/23e3e43a5bffb8f63971a24262a406c247148de6))
* add phpmyadmin ([5d49679](https://github.com/adke29/project-containers/commit/5d49679b0c91c426b14275b126f5b5f1322254d4))
* add redis container ([ec86eb9](https://github.com/adke29/project-containers/commit/ec86eb90baf399b86dbad5fa287071e545755179))
