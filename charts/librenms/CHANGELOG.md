# Changelog

## [11.0.0](https://github.com/jacobw/librenms-helm-charts/compare/librenms-10.5.1...librenms-11.0.0) (2026-12-05)


### ⚠ BREAKING CHANGES

* `spec.selector` is immutable on Deployments and StatefulSets, so upgrading an existing release fails with `field is immutable`. Delete the librenms Deployments and the poller StatefulSet before upgrading. The PersistentVolumeClaims are separate objects and are not affected.
* Helm refuses to install or upgrade the chart on Kubernetes older than 1.26.

### Features

* add default values and adjust schema ([84b49a5](https://github.com/jacobw/librenms-helm-charts/commit/84b49a584fe83937e955a1050b7ef4e7d524eda1))
* add liveness probes and SNMP scanner job policy ([#271](https://github.com/jacobw/librenms-helm-charts/issues/271)) ([eb0a35e](https://github.com/jacobw/librenms-helm-charts/commit/eb0a35e168077d254743efcdfc13335b0f24c803))
* add nodeSelector support for SNMP scanner pods ([ce1d9c0](https://github.com/jacobw/librenms-helm-charts/commit/ce1d9c0c10b0f3500cb1482786ebfe162d7bb03f))
* add persistent storage configuration for frontend APP_KEY persistence ([407b82c](https://github.com/jacobw/librenms-helm-charts/commit/407b82ca80d1e4e7ca77a56b9e3336fa96ce4536))
* add securityContext to templates ([8d2a4d8](https://github.com/jacobw/librenms-helm-charts/commit/8d2a4d8fa709611a482d61448eee0d76e6a1e5d6))
* add snmptrapd sidecar support ([0786b70](https://github.com/jacobw/librenms-helm-charts/commit/0786b7022c9d3115fc2c45e5e3b3ef8a263c2b52))
* add snmptrapd sidecar support ([d1f1fc5](https://github.com/jacobw/librenms-helm-charts/commit/d1f1fc5d067df4d81dd59fe2e1172c19b3cad2fe))
* add support for extra envFrom sources in LibreNMS components ([86c2b9e](https://github.com/jacobw/librenms-helm-charts/commit/86c2b9e4c574a209cc126345130d64b7142aef07))
* add support for other pullPolicy ([39ac183](https://github.com/jacobw/librenms-helm-charts/commit/39ac18342b5013b19b29628aeeef431c9a0c8ad7))
* add tolerations for all workloads ([#300](https://github.com/jacobw/librenms-helm-charts/issues/300)) ([f74ee77](https://github.com/jacobw/librenms-helm-charts/commit/f74ee77092c2bffc5d3d4fee2d4247150a9dd12a))
* add values.schema.json for LibreNMS Helm Chart configuration ([583c04e](https://github.com/jacobw/librenms-helm-charts/commit/583c04e7dcb3b6eb769ce8ad1f372110bdf94e72))
* follow the standard Kubernetes label conventions ([#269](https://github.com/jacobw/librenms-helm-charts/issues/269)) ([dc852b1](https://github.com/jacobw/librenms-helm-charts/commit/dc852b1943f5fdc424faf186e0b5439fa6257a04))
* **frontend:** add appUrl and appTrustedProxies for ingress TLS termination ([f26a91e](https://github.com/jacobw/librenms-helm-charts/commit/f26a91eaa36362892e4c3ae770f41539d4c1db99))
* **frontend:** add appUrl and appTrustedProxies for ingress TLS termination ([6cddad8](https://github.com/jacobw/librenms-helm-charts/commit/6cddad8113222c965a21daa66fd784a30c0b1844))
* **frontend:** gate readiness on the LibreNMS health endpoint ([#272](https://github.com/jacobw/librenms-helm-charts/issues/272)) ([2cd87d5](https://github.com/jacobw/librenms-helm-charts/commit/2cd87d556db57294d339763a7e6f12a0010523aa))
* **gateway:** add Gateway API HTTPRoute for the frontend ([d1eaf9a](https://github.com/jacobw/librenms-helm-charts/commit/d1eaf9afdb1cf6aaed4b267ae505ef576d5adf72))
* **gateway:** add Gateway API HTTPRoute for the frontend ([f64dce3](https://github.com/jacobw/librenms-helm-charts/commit/f64dce3ed2444d1299c870fd00e01a9326db8574))
* **mysql:** replace Bitnami MySQL with HelmForge MySQL ([ce1f06e](https://github.com/jacobw/librenms-helm-charts/commit/ce1f06eaaddbbf8efa3f26410626cae20f3343ab))
* replace database.mode with externalDatabase and mysql.enabled toggle ([9c9c5fb](https://github.com/jacobw/librenms-helm-charts/commit/9c9c5fbd121c04a9e97b362925eb75372ab8bc76))
* require Kubernetes 1.26 or newer ([#265](https://github.com/jacobw/librenms-helm-charts/issues/265)) ([d82004d](https://github.com/jacobw/librenms-helm-charts/commit/d82004d7981c156c16186a0d174b85c3dcde0d08))
* **syslogng:** expose service type and traffic policy to preserve source IP ([8340500](https://github.com/jacobw/librenms-helm-charts/commit/834050001027bb18b312d4f075141ecb186037d3))
* **syslogng:** expose service type and traffic policy to preserve source IP ([c94f198](https://github.com/jacobw/librenms-helm-charts/commit/c94f198ece4b1df89fef54ac971c700afc6febd6))
* update librenms/librenms docker tag to v26.10.1 ([#302](https://github.com/jacobw/librenms-helm-charts/issues/302)) ([c04512d](https://github.com/jacobw/librenms-helm-charts/commit/c04512de19345ecc8d271615f4ba9d3054b9ada1))
* update librenms/librenms docker tag to v26.11.0 ([#330](https://github.com/jacobw/librenms-helm-charts/issues/330)) ([9649084](https://github.com/jacobw/librenms-helm-charts/commit/96490845fc5da3dea39a7be66944a162985c6099))
* update librenms/librenms docker tag to v26.9.1.1 ([#288](https://github.com/jacobw/librenms-helm-charts/issues/288)) ([2375d1b](https://github.com/jacobw/librenms-helm-charts/commit/2375d1b20f5a6917ccba2f3fb784f134bdece1a5))
* update values and schema ([9e6e504](https://github.com/jacobw/librenms-helm-charts/commit/9e6e504fcd682e8b87b0842ac3472dab33f5200d))
* use native LibreNMS APP_KEY generation ([1814812](https://github.com/jacobw/librenms-helm-charts/commit/1814812a499515123641a78befe1599e12703dd1))


### Bug Fixes

* 151 replace bitnami redis helmchart ([9d32902](https://github.com/jacobw/librenms-helm-charts/commit/9d329024203187fe94921d992743e85a12094b89))
* adjust indentation for extra environment variables in librenms-cron.yml ([06a5f58](https://github.com/jacobw/librenms-helm-charts/commit/06a5f58775075a9465cba12ebfd1cea55962218b))
* appkey generation ([6f5beef](https://github.com/jacobw/librenms-helm-charts/commit/6f5beefcbe6e42102ca88e25cb2cf070a00083f6))
* **configmap:** gate Redis and RRDCached settings on their toggles ([11121f8](https://github.com/jacobw/librenms-helm-charts/commit/11121f873ecb05f166a529256bc376dfa719fede))
* **configmap:** gate Redis and RRDCached settings on their toggles ([420603c](https://github.com/jacobw/librenms-helm-charts/commit/420603c282ed57fa9e2f65d24f9e7df8d4d71ca4))
* extra environment variables in LibreNMS components ([0f1c403](https://github.com/jacobw/librenms-helm-charts/commit/0f1c4033478d2e916e30a57c8b7e0724b268b78a))
* **ingress:** stop mutating global values, refresh the annotations example ([2a42127](https://github.com/jacobw/librenms-helm-charts/commit/2a421275db22026c274588a68a837409fadd2ca9))
* **ingress:** stop mutating global values, refresh the annotations example ([eca257c](https://github.com/jacobw/librenms-helm-charts/commit/eca257c195da6ce5b16a60a1161731dddda4944d))
* **mysql:** disable binary logging by default ([6ba49f0](https://github.com/jacobw/librenms-helm-charts/commit/6ba49f08c1bcd9b4a12df38cb75613628d7fa2c0))
* **mysql:** disable binary logging by default ([15e1b58](https://github.com/jacobw/librenms-helm-charts/commit/15e1b5869a3c142c23b734c97136defc25f40945)), closes [#178](https://github.com/jacobw/librenms-helm-charts/issues/178)
* resource indentation in template files ([869e37e](https://github.com/jacobw/librenms-helm-charts/commit/869e37e226fbd117350fb5e126ac3c3443d71006))
* **secret:** preserve the generated APP_KEY across upgrades ([4560bfb](https://github.com/jacobw/librenms-helm-charts/commit/4560bfbe4dd3e9c43997a04762d284c477a7993a))
* **secret:** preserve the generated APP_KEY across upgrades ([dcaa088](https://github.com/jacobw/librenms-helm-charts/commit/dcaa0885876b4aa9e70ab724d36499c185152363))
* **serviceaccount:** make serviceAccountName settable, drop dead helpers ([50e25e7](https://github.com/jacobw/librenms-helm-charts/commit/50e25e76cb2225957569bdcadba1719457605e4a))
* **serviceaccount:** make serviceAccountName settable, drop dead helpers ([8aefe00](https://github.com/jacobw/librenms-helm-charts/commit/8aefe005a4c338170c47dace429ec15bd8205791))
* spacing ([d2afc8c](https://github.com/jacobw/librenms-helm-charts/commit/d2afc8c57865c6ea51d40423a849c71f32840df0))
* typos in values, readme and schema ([09878cf](https://github.com/jacobw/librenms-helm-charts/commit/09878cf47326c1cb1050ad7dedec1357d41197ec))
* update init container image tag format in values.yaml ([6e4a43b](https://github.com/jacobw/librenms-helm-charts/commit/6e4a43b12a24f298019bc467f9cffcccecc05099))
* update librenms/librenms docker tag to v26.10.2 ([#304](https://github.com/jacobw/librenms-helm-charts/issues/304)) ([275cdf3](https://github.com/jacobw/librenms-helm-charts/commit/275cdf359df0a7b0fc9d68b89b53e6a2ef4379f1))
* update librenms/librenms docker tag to v26.8.2 ([#277](https://github.com/jacobw/librenms-helm-charts/issues/277)) ([42dac23](https://github.com/jacobw/librenms-helm-charts/commit/42dac23e2e23bb4afebed0c8ba7d83f9f978ace1))


### Dependencies

* update helm release mysql to ~2.1.0 ([#298](https://github.com/jacobw/librenms-helm-charts/issues/298)) ([13aef58](https://github.com/jacobw/librenms-helm-charts/commit/13aef589dde60c20dbb106bcf91762885b3973dc))
* update helm release mysql to ~2.2.0 ([#323](https://github.com/jacobw/librenms-helm-charts/issues/323)) ([0334c66](https://github.com/jacobw/librenms-helm-charts/commit/0334c66de658c9faf2799abd2e31278948cff70e))
* update helm release mysql to ~2.3.0 ([#324](https://github.com/jacobw/librenms-helm-charts/issues/324)) ([2268750](https://github.com/jacobw/librenms-helm-charts/commit/22687503076637ea32a5964638cc5787a3b1e8e1))
* update helm release mysql to ~2.4.0 ([#326](https://github.com/jacobw/librenms-helm-charts/issues/326)) ([b0c5627](https://github.com/jacobw/librenms-helm-charts/commit/b0c5627b8ea7e79e3c6ec7408f4bf59b17ec2ddd))
* update helm release mysql to v3 ([#334](https://github.com/jacobw/librenms-helm-charts/issues/334)) ([7d6d266](https://github.com/jacobw/librenms-helm-charts/commit/7d6d266168c17e8959af5dad2f863ad809d0b7c7))
* update helm release redis to v3 ([#283](https://github.com/jacobw/librenms-helm-charts/issues/283)) ([222a0e4](https://github.com/jacobw/librenms-helm-charts/commit/222a0e492d722346402b80830a07b2f86a3dbb5c))
* update helm release redis to v3.0.1 ([#290](https://github.com/jacobw/librenms-helm-charts/issues/290)) ([8527991](https://github.com/jacobw/librenms-helm-charts/commit/8527991b3a89206ac3de9c22b58311fbf907ecb9))
* update helm release redis to v3.0.2 ([#293](https://github.com/jacobw/librenms-helm-charts/issues/293)) ([c5e4564](https://github.com/jacobw/librenms-helm-charts/commit/c5e456480c97bc37dfd6a8a9d2aa5aafdbb2659b))
* update helm release redis to v3.0.3 ([#301](https://github.com/jacobw/librenms-helm-charts/issues/301)) ([21d5f35](https://github.com/jacobw/librenms-helm-charts/commit/21d5f359226ed0934334f1640ddee69ebe926720))
* update helm release redis to v3.1.0 ([#307](https://github.com/jacobw/librenms-helm-charts/issues/307)) ([1ea7048](https://github.com/jacobw/librenms-helm-charts/commit/1ea7048b902c3497bcab018863f9b31b336b4c99))
* update helm release redis to v3.1.1 ([#313](https://github.com/jacobw/librenms-helm-charts/issues/313)) ([a3f7f8d](https://github.com/jacobw/librenms-helm-charts/commit/a3f7f8da0d87546fdd2775ccddbb0b784758f23e))
* update helm release redis to v3.2.0 ([#320](https://github.com/jacobw/librenms-helm-charts/issues/320)) ([d6799cc](https://github.com/jacobw/librenms-helm-charts/commit/d6799cc08d96409606318882a1ba84aa114f334a))
* update helm release redis to v3.2.1 ([#328](https://github.com/jacobw/librenms-helm-charts/issues/328)) ([1278f1c](https://github.com/jacobw/librenms-helm-charts/commit/1278f1cf0ae549e56bed7c4b794ab57db25866a2))
* update helm release redis to v3.2.2 ([#332](https://github.com/jacobw/librenms-helm-charts/issues/332)) ([1aa9d94](https://github.com/jacobw/librenms-helm-charts/commit/1aa9d94fed0291012b89adfa4d7d20f54ccec27b))

## [10.5.1](https://github.com/librenms/helm-charts/compare/librenms-10.5.0...librenms-10.5.1) (2026-12-04)


### Dependencies

* update helm release mysql to v3 ([#334](https://github.com/librenms/helm-charts/issues/334)) ([7d6d266](https://github.com/librenms/helm-charts/commit/7d6d266168c17e8959af5dad2f863ad809d0b7c7))
* update helm release redis to v3.2.2 ([#332](https://github.com/librenms/helm-charts/issues/332)) ([1aa9d94](https://github.com/librenms/helm-charts/commit/1aa9d94fed0291012b89adfa4d7d20f54ccec27b))

## [10.5.0](https://github.com/librenms/helm-charts/compare/librenms-10.4.1...librenms-10.5.0) (2026-11-18)


### Features

* update librenms/librenms docker tag to v26.11.0 ([#330](https://github.com/librenms/helm-charts/issues/330)) ([9649084](https://github.com/librenms/helm-charts/commit/96490845fc5da3dea39a7be66944a162985c6099))


### Dependencies

* update helm release mysql to ~2.2.0 ([#323](https://github.com/librenms/helm-charts/issues/323)) ([0334c66](https://github.com/librenms/helm-charts/commit/0334c66de658c9faf2799abd2e31278948cff70e))
* update helm release mysql to ~2.3.0 ([#324](https://github.com/librenms/helm-charts/issues/324)) ([2268750](https://github.com/librenms/helm-charts/commit/22687503076637ea32a5964638cc5787a3b1e8e1))
* update helm release mysql to ~2.4.0 ([#326](https://github.com/librenms/helm-charts/issues/326)) ([b0c5627](https://github.com/librenms/helm-charts/commit/b0c5627b8ea7e79e3c6ec7408f4bf59b17ec2ddd))
* update helm release redis to v3.2.0 ([#320](https://github.com/librenms/helm-charts/issues/320)) ([d6799cc](https://github.com/librenms/helm-charts/commit/d6799cc08d96409606318882a1ba84aa114f334a))
* update helm release redis to v3.2.1 ([#328](https://github.com/librenms/helm-charts/issues/328)) ([1278f1c](https://github.com/librenms/helm-charts/commit/1278f1cf0ae549e56bed7c4b794ab57db25866a2))

## [10.4.1](https://github.com/librenms/helm-charts/compare/librenms-10.4.0...librenms-10.4.1) (2026-10-30)


### Dependencies

* update helm release redis to v3.1.1 ([#313](https://github.com/librenms/helm-charts/issues/313)) ([a3f7f8d](https://github.com/librenms/helm-charts/commit/a3f7f8da0d87546fdd2775ccddbb0b784758f23e))

## [10.4.0](https://github.com/librenms/helm-charts/compare/librenms-10.3.1...librenms-10.4.0) (2026-10-22)


### Features

* add tolerations for all workloads ([#300](https://github.com/librenms/helm-charts/issues/300)) ([f74ee77](https://github.com/librenms/helm-charts/commit/f74ee77092c2bffc5d3d4fee2d4247150a9dd12a))


### Dependencies

* update helm release redis to v3.1.0 ([#307](https://github.com/librenms/helm-charts/issues/307)) ([1ea7048](https://github.com/librenms/helm-charts/commit/1ea7048b902c3497bcab018863f9b31b336b4c99))

## [10.3.1](https://github.com/librenms/helm-charts/compare/librenms-10.3.0...librenms-10.3.1) (2026-10-22)


### Bug Fixes

* update librenms/librenms docker tag to v26.10.2 ([#304](https://github.com/librenms/helm-charts/issues/304)) ([275cdf3](https://github.com/librenms/helm-charts/commit/275cdf359df0a7b0fc9d68b89b53e6a2ef4379f1))

## [10.3.0](https://github.com/librenms/helm-charts/compare/librenms-10.2.2...librenms-10.3.0) (2026-10-21)


### Features

* update librenms/librenms docker tag to v26.10.1 ([#302](https://github.com/librenms/helm-charts/issues/302)) ([c04512d](https://github.com/librenms/helm-charts/commit/c04512de19345ecc8d271615f4ba9d3054b9ada1))


### Dependencies

* update helm release redis to v3.0.3 ([#301](https://github.com/librenms/helm-charts/issues/301)) ([21d5f35](https://github.com/librenms/helm-charts/commit/21d5f359226ed0934334f1640ddee69ebe926720))

## [10.2.2](https://github.com/librenms/helm-charts/compare/librenms-10.2.1...librenms-10.2.2) (2026-10-16)


### Dependencies

* update helm release mysql to ~2.1.0 ([#298](https://github.com/librenms/helm-charts/issues/298)) ([13aef58](https://github.com/librenms/helm-charts/commit/13aef589dde60c20dbb106bcf91762885b3973dc))

## [10.2.1](https://github.com/librenms/helm-charts/compare/librenms-10.2.0...librenms-10.2.1) (2026-10-07)


### Dependencies

* update helm release redis to v3.0.1 ([#290](https://github.com/librenms/helm-charts/issues/290)) ([8527991](https://github.com/librenms/helm-charts/commit/8527991b3a89206ac3de9c22b58311fbf907ecb9))
* update helm release redis to v3.0.2 ([#293](https://github.com/librenms/helm-charts/issues/293)) ([c5e4564](https://github.com/librenms/helm-charts/commit/c5e456480c97bc37dfd6a8a9d2aa5aafdbb2659b))

## [10.2.0](https://github.com/librenms/helm-charts/compare/librenms-10.1.2...librenms-10.2.0) (2026-09-25)


### Features

* update librenms/librenms docker tag to v26.9.1.1 ([#288](https://github.com/librenms/helm-charts/issues/288)) ([2375d1b](https://github.com/librenms/helm-charts/commit/2375d1b20f5a6917ccba2f3fb784f134bdece1a5))

## [10.1.2](https://github.com/librenms/helm-charts/compare/librenms-10.1.1...librenms-10.1.2) (2026-09-18)


### Dependencies

* update helm release redis to v3 ([#283](https://github.com/librenms/helm-charts/issues/283)) ([222a0e4](https://github.com/librenms/helm-charts/commit/222a0e492d722346402b80830a07b2f86a3dbb5c))

## [10.1.1](https://github.com/librenms/helm-charts/compare/librenms-10.1.0...librenms-10.1.1) (2026-09-01)


### Bug Fixes

* update librenms/librenms docker tag to v26.8.2 ([#277](https://github.com/librenms/helm-charts/issues/277)) ([42dac23](https://github.com/librenms/helm-charts/commit/42dac23e2e23bb4afebed0c8ba7d83f9f978ace1))

## [10.1.0](https://github.com/librenms/helm-charts/compare/librenms-10.0.0...librenms-10.1.0) (2026-08-28)


### Features

* add liveness probes and SNMP scanner job policy ([#271](https://github.com/librenms/helm-charts/issues/271)) ([eb0a35e](https://github.com/librenms/helm-charts/commit/eb0a35e168077d254743efcdfc13335b0f24c803))
* **frontend:** gate readiness on the LibreNMS health endpoint ([#272](https://github.com/librenms/helm-charts/issues/272)) ([2cd87d5](https://github.com/librenms/helm-charts/commit/2cd87d556db57294d339763a7e6f12a0010523aa))

## [10.0.0](https://github.com/librenms/helm-charts/compare/librenms-9.2.1...librenms-10.0.0) (2026-08-28)


### ⚠ BREAKING CHANGES

* `spec.selector` is immutable on Deployments and StatefulSets, so upgrading an existing release fails with `field is immutable`. Delete the librenms Deployments and the poller StatefulSet before upgrading. The PersistentVolumeClaims are separate objects and are not affected.
* Helm refuses to install or upgrade the chart on Kubernetes older than 1.26.

### Features

* follow the standard Kubernetes label conventions ([#269](https://github.com/librenms/helm-charts/issues/269)) ([dc852b1](https://github.com/librenms/helm-charts/commit/dc852b1943f5fdc424faf186e0b5439fa6257a04))
* require Kubernetes 1.26 or newer ([#265](https://github.com/librenms/helm-charts/issues/265)) ([d82004d](https://github.com/librenms/helm-charts/commit/d82004d7981c156c16186a0d174b85c3dcde0d08))

## [9.2.1](https://github.com/librenms/helm-charts/compare/librenms-9.2.0...librenms-9.2.1) (2026-08-28)


### Bug Fixes

* **configmap:** gate Redis and RRDCached settings on their toggles ([420603c](https://github.com/librenms/helm-charts/commit/420603c282ed57fa9e2f65d24f9e7df8d4d71ca4))
* **ingress:** stop mutating global values, refresh the annotations example ([eca257c](https://github.com/librenms/helm-charts/commit/eca257c195da6ce5b16a60a1161731dddda4944d))
* **secret:** preserve the generated APP_KEY across upgrades ([dcaa088](https://github.com/librenms/helm-charts/commit/dcaa0885876b4aa9e70ab724d36499c185152363))
* **serviceaccount:** make serviceAccountName settable, drop dead helpers ([8aefe00](https://github.com/librenms/helm-charts/commit/8aefe005a4c338170c47dace429ec15bd8205791))
