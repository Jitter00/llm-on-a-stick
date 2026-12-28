# Changelog

## [0.33.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.32.1...v0.33.0) (2026-12-28)


### Features

* **runner:** add Muse Glimmer 1.5 sampling ([#104](https://github.com/Jitter00/llm-on-a-stick/issues/104)) ([c7b5afb](https://github.com/Jitter00/llm-on-a-stick/commit/c7b5afb180f637d86a51b5873a85ebf4aa611065))

## [0.32.1](https://github.com/Jitter00/llm-on-a-stick/compare/v0.32.0...v0.32.1) (2026-12-11)


### Bug fixes

* **nautobot:** move nautobot-mcp to 0.2.8 so the model sees why a call failed ([#98](https://github.com/Jitter00/llm-on-a-stick/issues/98)) ([bd6b3b5](https://github.com/Jitter00/llm-on-a-stick/commit/bd6b3b5d3aba5bee14c0639926ee1b0c6d74977a))

## [0.32.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.31.0...v0.32.0) (2026-12-04)


### Features

* **runner:** send a model's reasoning back in tool loops, add qwen4 sampling ([#93](https://github.com/Jitter00/llm-on-a-stick/issues/93)) ([1c5e4cb](https://github.com/Jitter00/llm-on-a-stick/commit/1c5e4cb5407ab291918536732378b2c185138c90))

## [0.31.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.30.0...v0.31.0) (2026-11-25)


### ⚠ BREAKING CHANGES

* **run:** claude models think by default, --no-thinking turns it off ([#87](https://github.com/Jitter00/llm-on-a-stick/issues/87))

### Features

* **run:** claude models think by default, --no-thinking turns it off ([#87](https://github.com/Jitter00/llm-on-a-stick/issues/87)) ([91aff22](https://github.com/Jitter00/llm-on-a-stick/commit/91aff227076fbd440cfd6ce1ecfd4e599d4820aa))
* **runner:** add --adaptive to retry only the tasks a model did not pass ([#86](https://github.com/Jitter00/llm-on-a-stick/issues/86)) ([487bb8a](https://github.com/Jitter00/llm-on-a-stick/commit/487bb8a469ec7e1071c6bdc3d4b3f057ce4e7fdc))
* **runner:** add Inkling 2 Mini sampling, write html reports under runs/ ([#85](https://github.com/Jitter00/llm-on-a-stick/issues/85)) ([f8c8483](https://github.com/Jitter00/llm-on-a-stick/commit/f8c8483ff9fa7a339f803f579b9fe61a799bd40f))

## [0.30.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.29.1...v0.30.0) (2026-11-20)


### Features

* **tasks:** add the suzieq and batfish sections ([#82](https://github.com/Jitter00/llm-on-a-stick/issues/82)) ([4f48e93](https://github.com/Jitter00/llm-on-a-stick/commit/4f48e93cf313cdf5c2be006a6cc35e5896e5fed1))

## [0.29.1](https://github.com/Jitter00/llm-on-a-stick/compare/v0.29.0...v0.29.1) (2026-11-18)


### Documentation

* **readme:** complete the expert column and fix stale counts ([#79](https://github.com/Jitter00/llm-on-a-stick/issues/79)) ([97414ad](https://github.com/Jitter00/llm-on-a-stick/commit/97414addfe1a3b11730976a38e2ed3c64e75e4a8))

## [0.29.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.28.0...v0.29.0) (2026-11-18)


### Features

* **tasks:** an expert tier, one new task per section ([#77](https://github.com/Jitter00/llm-on-a-stick/issues/77)) ([7d73ad4](https://github.com/Jitter00/llm-on-a-stick/commit/7d73ad4e07456a047b9720c6cff9ce15f760c7bb))

## [0.28.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.27.0...v0.28.0) (2026-11-18)


### Features

* **runner:** stop a local-model run when the GPU's PCIe link runs slow ([#75](https://github.com/Jitter00/llm-on-a-stick/issues/75)) ([fe272b2](https://github.com/Jitter00/llm-on-a-stick/commit/fe272b2a2e6424d9fcdbca93beaa1d6a3473f88a))

## [0.27.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.26.2...v0.27.0) (2026-11-17)


### Features

* **judge:** a "how it worked" check for every task ([#73](https://github.com/Jitter00/llm-on-a-stick/issues/73)) ([8320a69](https://github.com/Jitter00/llm-on-a-stick/commit/8320a692135e5449e1d558bc4ea093ef160a1441))

## [0.26.2](https://github.com/Jitter00/llm-on-a-stick/compare/v0.26.1...v0.26.2) (2026-11-16)


### Bug fixes

* **runner:** name MCP sidecars after their lab instance ([#71](https://github.com/Jitter00/llm-on-a-stick/issues/71)) ([924a521](https://github.com/Jitter00/llm-on-a-stick/commit/924a5210a4a9e8239c9a6dcbbdab56c770409566))

## [0.26.1](https://github.com/Jitter00/llm-on-a-stick/compare/v0.26.0...v0.26.1) (2026-11-16)


### Documentation

* **readme:** list the 33 tasks by section and tier ([#69](https://github.com/Jitter00/llm-on-a-stick/issues/69)) ([b436ac3](https://github.com/Jitter00/llm-on-a-stick/commit/b436ac364cb0d4a0ac58be17a3d15c1e0a37d16a))

## [0.26.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.25.0...v0.26.0) (2026-11-15)


### Features

* **powerdns:** a PowerDNS service and three DNS tasks through an OpenAPI MCP server ([#67](https://github.com/Jitter00/llm-on-a-stick/issues/67)) ([c238b4f](https://github.com/Jitter00/llm-on-a-stick/commit/c238b4f83e03a679411656e47637561b81648255))

## [0.25.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.24.0...v0.25.0) (2026-11-15)


### Features

* **gitea:** a Gitea service and three GitOps tasks through gitea-mcp ([#65](https://github.com/Jitter00/llm-on-a-stick/issues/65)) ([ecd5d6d](https://github.com/Jitter00/llm-on-a-stick/commit/ecd5d6d9278b9ae708cc4292bf500db2d62be48f))

## [0.24.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.23.0...v0.24.0) (2026-11-15)


### Features

* **runner:** stick vs runs a cloud and a local model in parallel ([#63](https://github.com/Jitter00/llm-on-a-stick/issues/63)) ([205cfbf](https://github.com/Jitter00/llm-on-a-stick/commit/205cfbf6657944ae7726523a8ef83db48366922d))

## [0.23.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.22.0...v0.23.0) (2026-11-15)


### Features

* **lab:** run several lab instances side by side ([#61](https://github.com/Jitter00/llm-on-a-stick/issues/61)) ([4503bc8](https://github.com/Jitter00/llm-on-a-stick/commit/4503bc88ac468d218700834dcb77ca8e3da92c56))

## [0.22.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.21.1...v0.22.0) (2026-11-14)


### Features

* **telemetry:** add the telemetry section, three tasks on gNMI streaming telemetry in Prometheus ([#59](https://github.com/Jitter00/llm-on-a-stick/issues/59)) ([b1d9379](https://github.com/Jitter00/llm-on-a-stick/commit/b1d93798d90ba29bd7ee7078bd2f0d2e216200f9))

## [0.21.1](https://github.com/Jitter00/llm-on-a-stick/compare/v0.21.0...v0.21.1) (2026-11-13)


### Bug fixes

* **runner:** report an attempt as error when the model never answered ([#57](https://github.com/Jitter00/llm-on-a-stick/issues/57)) ([26391f5](https://github.com/Jitter00/llm-on-a-stick/commit/26391f5fb7bace25de75fc74b8528c28af32e591))

## [0.21.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.20.0...v0.21.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* **tasks:** reach the routers and NetBox writes through MCP servers ([#54](https://github.com/Jitter00/llm-on-a-stick/issues/54))

### Features

* **tasks:** reach the routers and NetBox writes through MCP servers ([#54](https://github.com/Jitter00/llm-on-a-stick/issues/54)) ([fd84983](https://github.com/Jitter00/llm-on-a-stick/commit/fd84983d43a4b52b0abd33710f6be8d5011b4062))

## [0.20.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.19.0...v0.20.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* **tasks:** make the sections MCP-first, three tasks each, and remove the mcp section ([#52](https://github.com/Jitter00/llm-on-a-stick/issues/52))

### Features

* **tasks:** make the sections MCP-first, three tasks each, and remove the mcp section ([#52](https://github.com/Jitter00/llm-on-a-stick/issues/52)) ([d823d86](https://github.com/Jitter00/llm-on-a-stick/commit/d823d8680f42057d5fc82687de787861db23b056))

## [0.19.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.18.0...v0.19.0) (2026-11-12)


### Features

* **loki:** add the loki section, three tasks through Grafana's MCP server ([#47](https://github.com/Jitter00/llm-on-a-stick/issues/47)) ([e0be50c](https://github.com/Jitter00/llm-on-a-stick/commit/e0be50c0087c67fcddff047afd90774152121314))

## [0.18.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.17.0...v0.18.0) (2026-11-12)


### Features

* **grading:** add the judge model (--judge-model, stick judge) ([#45](https://github.com/Jitter00/llm-on-a-stick/issues/45)) ([6ed3ae8](https://github.com/Jitter00/llm-on-a-stick/commit/6ed3ae8422ba83380dad76108c0084ae61a7f831))

## [0.17.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.16.0...v0.17.0) (2026-11-12)


### Features

* **mcp:** add the mcp section, five tasks through upstream MCP servers ([#43](https://github.com/Jitter00/llm-on-a-stick/issues/43)) ([b9a741f](https://github.com/Jitter00/llm-on-a-stick/commit/b9a741fcf03e068819adb5233ea8fc31c434946e))

## [0.16.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.15.1...v0.16.0) (2026-11-11)


### Features

* **runner:** add recommended sampling for Qwen3.8 Flash Next ([#41](https://github.com/Jitter00/llm-on-a-stick/issues/41)) ([379a247](https://github.com/Jitter00/llm-on-a-stick/commit/379a247af15ff979e9748cafc485dfbb907784c1))

## [0.15.1](https://github.com/Jitter00/llm-on-a-stick/compare/v0.15.0...v0.15.1) (2026-11-11)


### Documentation

* **readme:** add a quick start and refresh stale notes ([#39](https://github.com/Jitter00/llm-on-a-stick/issues/39)) ([d434539](https://github.com/Jitter00/llm-on-a-stick/commit/d434539b860c9be7e9139d1ac7b9edf6fa0cec65))

## [0.15.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.14.1...v0.15.0) (2026-11-11)


### Features

* **report:** compare up to three models, show total time, line up the score cards ([#37](https://github.com/Jitter00/llm-on-a-stick/issues/37)) ([0e21f1e](https://github.com/Jitter00/llm-on-a-stick/commit/0e21f1e39dee6faf4ed107df68795b5bcf80fcee))

## [0.14.1](https://github.com/Jitter00/llm-on-a-stick/compare/v0.14.0...v0.14.1) (2026-11-10)


### Documentation

* **readme:** bring the status, memory needs and roadmap up to date ([#35](https://github.com/Jitter00/llm-on-a-stick/issues/35)) ([4ffcb39](https://github.com/Jitter00/llm-on-a-stick/commit/4ffcb39eb9d1fafefb84a522f75364ba90cc3dda))

## [0.14.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.13.0...v0.14.0) (2026-11-10)


### ⚠ BREAKING CHANGES

* **run:** start the lab automatically, read a settings file, turn thinking off by default ([#33](https://github.com/Jitter00/llm-on-a-stick/issues/33))

### Features

* **run:** start the lab automatically, read a settings file, turn thinking off by default ([#33](https://github.com/Jitter00/llm-on-a-stick/issues/33)) ([3f2d878](https://github.com/Jitter00/llm-on-a-stick/commit/3f2d878241c69778f5971a4ffc7b4faf799919bf))

## [0.13.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.12.0...v0.13.0) (2026-11-10)


### Features

* **report:** add the HTML report and `stick vs` ([#31](https://github.com/Jitter00/llm-on-a-stick/issues/31)) ([d8b1477](https://github.com/Jitter00/llm-on-a-stick/commit/d8b1477ed85a58bf43f010dec866dee0d11a0ec2))

## [0.12.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.11.0...v0.12.0) (2026-11-10)


### Features

* **zabbix:** add the Zabbix service and its five tasks ([#29](https://github.com/Jitter00/llm-on-a-stick/issues/29)) ([9c8a128](https://github.com/Jitter00/llm-on-a-stick/commit/9c8a128be378cf487117e0ebeca86776e69dca22))

## [0.11.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.10.0...v0.11.0) (2026-11-10)


### Features

* **cloud:** make the aws and terraform tasks harder ([#27](https://github.com/Jitter00/llm-on-a-stick/issues/27)) ([fdbe245](https://github.com/Jitter00/llm-on-a-stick/commit/fdbe245695a2fab14e3cf2f94f9c1daa4462200e))

## [0.10.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.9.0...v0.10.0) (2026-11-09)


### Features

* **librenms:** add the LibreNMS service and its five tasks ([#25](https://github.com/Jitter00/llm-on-a-stick/issues/25)) ([0c88573](https://github.com/Jitter00/llm-on-a-stick/commit/0c885739834e9d5520ea4631d77a3893169afbd1))

## [0.9.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.8.0...v0.9.0) (2026-11-09)


### Features

* **cloud:** add the aws and terraform sections on an emulated AWS account ([#23](https://github.com/Jitter00/llm-on-a-stick/issues/23)) ([3f7bed8](https://github.com/Jitter00/llm-on-a-stick/commit/3f7bed8f68d5761c77e8dd845cff8f7aba78325d))

## [0.8.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.7.0...v0.8.0) (2026-11-09)


### Features

* **nautobot:** add the Nautobot service and its five tasks ([#21](https://github.com/Jitter00/llm-on-a-stick/issues/21)) ([d8bae0c](https://github.com/Jitter00/llm-on-a-stick/commit/d8bae0c8c8ed9dacc8941bbe6114f25853b817a9))

## [0.7.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.6.0...v0.7.0) (2026-11-09)


### Features

* **netbox:** restore routers at task start and add netbox-next-ip ([#19](https://github.com/Jitter00/llm-on-a-stick/issues/19)) ([b912ed8](https://github.com/Jitter00/llm-on-a-stick/commit/b912ed8f835932be7ede045910f2975c4f8e3d1b))

## [0.6.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.5.0...v0.6.0) (2026-11-09)


### Features

* **netbox:** add netbox-cables-lldp (cables from frr1's LLDP neighbours) ([#16](https://github.com/Jitter00/llm-on-a-stick/issues/16)) ([f0c2426](https://github.com/Jitter00/llm-on-a-stick/commit/f0c24264493112608bbce69c2e46772efdbeaee4))


### Bug fixes

* **ci:** run the release dry run and docs preview on release-only PRs ([#18](https://github.com/Jitter00/llm-on-a-stick/issues/18)) ([c2edd7a](https://github.com/Jitter00/llm-on-a-stick/commit/c2edd7a2ba9b080dba8560698229328d05dffddf))

## [0.5.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.4.0...v0.5.0) (2026-11-09)


### Features

* **netbox:** first NetBox tasks (query, register node, drift) ([#13](https://github.com/Jitter00/llm-on-a-stick/issues/13)) ([f0a0a14](https://github.com/Jitter00/llm-on-a-stick/commit/f0a0a1405b7deb9dd7b35a55e662c8531a00ca71))

## [0.4.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.3.0...v0.4.0) (2026-11-09)


### Features

* **grading:** transcript hints (wrong-dialect, attempted-change, no-verification, ignored-error) ([#11](https://github.com/Jitter00/llm-on-a-stick/issues/11)) ([fb79e4f](https://github.com/Jitter00/llm-on-a-stick/commit/fb79e4f6236f7d8be7fab70bbf73626bf1a26e4b))

## [0.3.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.2.0...v0.3.0) (2026-11-09)


### Features

* **cfg-mgmt:** add seven config-retrieval tasks and stick task validate ([#9](https://github.com/Jitter00/llm-on-a-stick/issues/9)) ([96f04c1](https://github.com/Jitter00/llm-on-a-stick/commit/96f04c15b78e1409a7cca947898210e609b1b83d))
* **grader:** add stick task start / stick grade, check library and result.json ([#7](https://github.com/Jitter00/llm-on-a-stick/issues/7)) ([f4bef29](https://github.com/Jitter00/llm-on-a-stick/commit/f4bef29f7dccc51ea41dbc926f876c95b1269515))
* **runner:** add stick run / stick report, tested on Strata and Ollama ([#10](https://github.com/Jitter00/llm-on-a-stick/issues/10)) ([6b7c8dc](https://github.com/Jitter00/llm-on-a-stick/commit/6b7c8dc04cc2cf30699f8c370ce6738e32e6f5cc))

## [0.2.0](https://github.com/Jitter00/llm-on-a-stick/compare/v0.1.0...v0.2.0) (2026-11-07)


### Features

* **svc:** add Oxidized with custom SR Linux and FRR models ([#5](https://github.com/Jitter00/llm-on-a-stick/issues/5)) ([719b8fa](https://github.com/Jitter00/llm-on-a-stick/commit/719b8faa22f264bcd140dde33c19ad41a7fca329))

## 0.1.0 (2026-11-06)


### Features

* bootstrap llm-on-a-stick with base lab, stick CLI and CI/CD ([38069d0](https://github.com/Jitter00/llm-on-a-stick/commit/38069d0506e410f9c68d52af1ac3a568c4eb2358))
* **svc:** add NetBox service with seed data, snapshots and reset ([#2](https://github.com/Jitter00/llm-on-a-stick/issues/2)) ([8988196](https://github.com/Jitter00/llm-on-a-stick/commit/89881967638a4ce64ac4b9f6131f1fe7a470dbad))


### Bug fixes

* **release:** bump the project version in uv.lock in Release PRs ([#3](https://github.com/Jitter00/llm-on-a-stick/issues/3)) ([dd29881](https://github.com/Jitter00/llm-on-a-stick/commit/dd2988116091a43f98b4f3a5c58415042a6b5c90))
