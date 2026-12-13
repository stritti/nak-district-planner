# Changelog

## [1.7.0](https://github.com/stritti/nak-district-planner/compare/v1.6.0...v1.7.0) (2026-12-13)


### Features

* demo district, getting-started page and walkthrough docs ([#772](https://github.com/stritti/nak-district-planner/issues/772), [#773](https://github.com/stritti/nak-district-planner/issues/773)) ([#788](https://github.com/stritti/nak-district-planner/issues/788)) ([3545501](https://github.com/stritti/nak-district-planner/commit/3545501f80db10d54211296caacaf7de894b6b90))
* **frontend:** consistent error texts per HTTP status and onboarding empty states ([#770](https://github.com/stritti/nak-district-planner/issues/770)) ([df9cfd8](https://github.com/stritti/nak-district-planner/commit/df9cfd852fcc967983a440ac0fd574410f9be9a3))
* **frontend:** shortcuts from the empty matrix ([#771](https://github.com/stritti/nak-district-planner/issues/771)) ([8adc646](https://github.com/stritti/nak-district-planner/commit/8adc646e4d26f02e45dd9a225e6ae358265c04a8))
* **logging:** structured, redacted and correlatable application logging ([#836](https://github.com/stritti/nak-district-planner/issues/836)) ([dbe7be7](https://github.com/stritti/nak-district-planner/commit/dbe7be70cd407733d5da38f14287f9d348751a22))
* **matrix:** show conflicts with duties, outside services and absences ([#769](https://github.com/stritti/nak-district-planner/issues/769)) ([d46f309](https://github.com/stritti/nak-district-planner/commit/d46f309cb5fea99653b37131112bfcb99b9da5a8))
* **ops:** install nakctl from a checksummed release bundle ([#797](https://github.com/stritti/nak-district-planner/issues/797)) ([05af06d](https://github.com/stritti/nak-district-planner/commit/05af06da66818c3f0a24f522a496e3a48a85c98e))
* **ops:** nakctl admin scripts for production operations ([#795](https://github.com/stritti/nak-district-planner/issues/795)) ([162fb89](https://github.com/stritti/nak-district-planner/commit/162fb89a65340309407b9fc953bb8678c12bd804))
* **ops:** nakctl doctor and setup init ([#796](https://github.com/stritti/nak-district-planner/issues/796)) ([b595613](https://github.com/stritti/nak-district-planner/commit/b595613cf05b2180d0d425123536108e00042651))
* **rbac:** finish multi-unit memberships and superadmin access ([#766](https://github.com/stritti/nak-district-planner/issues/766)) ([1e246e2](https://github.com/stritti/nak-district-planner/commit/1e246e2fc5dbc908f94f327a111c3a186e6fa20c))
* **rbac:** multiple memberships per user and appointable superadmins (backend) ([#763](https://github.com/stritti/nak-district-planner/issues/763)) ([bf46cf0](https://github.com/stritti/nak-district-planner/commit/bf46cf07f8fed82801b58651b0e1aa27dff31bd8))
* **users:** user administration view for memberships and superadmins ([#765](https://github.com/stritti/nak-district-planner/issues/765)) ([a037ea5](https://github.com/stritti/nak-district-planner/commit/a037ea5f76c486b3a5c8d05c2c83133541d7128b))


### Bug Fixes

* **backend:** build the image on Python 3.14 again ([#789](https://github.com/stritti/nak-district-planner/issues/789)) ([61c8781](https://github.com/stritti/nak-district-planner/commit/61c8781035fd9e722575f6313e435cc99425ddf2))
* **deps:** override glob and minimatch for moderate advisories ([#774](https://github.com/stritti/nak-district-planner/issues/774)) ([71ebdd5](https://github.com/stritti/nak-district-planner/commit/71ebdd5eb700a6b46903213c6fe97ae8316c7bdb))
* **deps:** replace removal-deprecated SQLAlchemy ARRAY.any() and tenacity initial ([#751](https://github.com/stritti/nak-district-planner/issues/751)) ([60d500d](https://github.com/stritti/nak-district-planner/commit/60d500df650ffb74c8a71162b5b1b638bd37e6f6))
* **docs:** repair dead OpenSpec spec-delta link in design.md ([#826](https://github.com/stritti/nak-district-planner/issues/826)) ([5000d74](https://github.com/stritti/nak-district-planner/commit/5000d74258e0fec33954317851af1320f86aeb62))
* **frontend:** override vulnerable transitive deps (cross-spawn, glob, minimatch, ws, terser) ([#886](https://github.com/stritti/nak-district-planner/issues/886)) ([799db5a](https://github.com/stritti/nak-district-planner/commit/799db5a18cffe45bfe6c9f517e64d373f034fc35))
* **onboarding:** case-insensitive Keycloak guard and locked account email on registration ([#768](https://github.com/stritti/nak-district-planner/issues/768)) ([195b820](https://github.com/stritti/nak-district-planner/commit/195b820194e5b3f2eb7c6c7c15ca0e1c86ed1281))


### Performance Improvements

* **db:** disable PostgreSQL JIT for the application database ([#762](https://github.com/stritti/nak-district-planner/issues/762)) ([7ebdb17](https://github.com/stritti/nak-district-planner/commit/7ebdb173f4ebafe4890f34bcc61d948e552120a1))

## [1.6.0](https://github.com/stritti/nak-district-planner/compare/v1.5.0...v1.6.0) (2026-10-24)


### Features

* **holidays:** import the four Advent Sundays as church feast days ([#697](https://github.com/stritti/nak-district-planner/issues/697)) ([c5b2f6c](https://github.com/stritti/nak-district-planner/commit/c5b2f6c13f8b474e0818d4c07d6d5bc529ff2382))
* **onboarding:** Keycloak self-registration, no admin secret in the backend ([#699](https://github.com/stritti/nak-district-planner/issues/699)) ([b70546f](https://github.com/stritti/nak-district-planner/commit/b70546f3dca4e7b1f9e9e43d86541b8fc04bbee2))


### Bug Fixes

* **audit:** cut overlong text to the column limits instead of failing the entry ([#706](https://github.com/stritti/nak-district-planner/issues/706)) ([6517eb2](https://github.com/stritti/nak-district-planner/commit/6517eb23d6d0d9abc76bccc9ae3aa1680a801e25))
* **audit:** leader writes failed after the congregation column was removed ([#705](https://github.com/stritti/nak-district-planner/issues/705)) ([3f290b2](https://github.com/stritti/nak-district-planner/commit/3f290b22173a81a9eae53ac7c5e0ba391fd6a7d5))
* **build:** restore tested Python 3.14 Docker runtime ([#742](https://github.com/stritti/nak-district-planner/issues/742)) ([#743](https://github.com/stritti/nak-district-planner/issues/743)) ([451fd11](https://github.com/stritti/nak-district-planner/commit/451fd11a5710ae12fd92801a8abc6902ab673190))
* **frontend:** discard stale congregation request results ([#712](https://github.com/stritti/nak-district-planner/issues/712)) ([#716](https://github.com/stritti/nak-district-planner/issues/716)) ([d4dd886](https://github.com/stritti/nak-district-planner/commit/d4dd886d638392d23c29468d6f0a1ddd4a70043e))
* **lint:** enable Ruff F401 globally and resolve legacy imports ([#715](https://github.com/stritti/nak-district-planner/issues/715)) ([#741](https://github.com/stritti/nak-district-planner/issues/741)) ([61c2ddc](https://github.com/stritti/nak-district-planner/commit/61c2ddcc157239e6957c064749338c1058da5e70))
* **registrations:** a logged-in registrant is known to row-level security ([#707](https://github.com/stritti/nak-district-planner/issues/707)) ([3ed9e4b](https://github.com/stritti/nak-district-planner/commit/3ed9e4b6f5e89edfc583fb1c113ee71123bc8ff2))
* **release:** gate publication on both images and upgrade notes ([#710](https://github.com/stritti/nak-district-planner/issues/710)) ([#711](https://github.com/stritti/nak-district-planner/issues/711)) ([3868711](https://github.com/stritti/nak-district-planner/commit/3868711b015abf2aa2f6c8b74aefb596da95915a))
* **release:** prominently flag Keycloak incompatible upgrade ([#713](https://github.com/stritti/nak-district-planner/issues/713)) ([#717](https://github.com/stritti/nak-district-planner/issues/717)) ([2687c94](https://github.com/stritti/nak-district-planner/commit/2687c94b29aaafd1867a6fb087d887ea71c5d069))
* **security:** update Happy DOM and fast-uri for GHSA advisories ([#723](https://github.com/stritti/nak-district-planner/issues/723)) ([#725](https://github.com/stritti/nak-district-planner/issues/725)) ([080a6e1](https://github.com/stritti/nak-district-planner/commit/080a6e166807f14a4488aa8c40ad61d88c11d16e))
* **security:** verify registration email before linking OIDC subject ([#708](https://github.com/stritti/nak-district-planner/issues/708)) ([#709](https://github.com/stritti/nak-district-planner/issues/709)) ([70edda8](https://github.com/stritti/nak-district-planner/commit/70edda83eec9dbd61bbb333a78d362d3fd5cb240))

## [1.5.0](https://github.com/stritti/nak-district-planner/compare/v1.4.0...v1.5.0) (2026-10-22)


### Features

* **idp:** least-privilege Keycloak provisioning (harden-keycloak-provisioning) ([#679](https://github.com/stritti/nak-district-planner/issues/679)) ([be4316f](https://github.com/stritti/nak-district-planner/commit/be4316f0582478422470a1a8348f3a8cb36df8c4))
* **leaders:** Person–Gemeinde–Rolle (mehrere Zuordnungen je Amtsträger) ([#688](https://github.com/stritti/nak-district-planner/issues/688)) ([b239861](https://github.com/stritti/nak-district-planner/commit/b239861595dd4260244456735da92d7dde9bc7b6))


### Bug Fixes

* **audit:** acknowledge a write only after its transaction committed ([#648](https://github.com/stritti/nak-district-planner/issues/648)) ([#694](https://github.com/stritti/nak-district-planner/issues/694)) ([bda0adb](https://github.com/stritti/nak-district-planner/commit/bda0adbeeb2da53ab3940d40e6ff5f77ddbda442))
* **audit:** synchronous durable HTTP audit instead of a lossy queue ([#648](https://github.com/stritti/nak-district-planner/issues/648)) ([#695](https://github.com/stritti/nak-district-planner/issues/695)) ([88510c0](https://github.com/stritti/nak-district-planner/commit/88510c08a88316b4036fe5d62fbdaa494f71bf03))
* **deps:** bump certifi to 2026.10.19 (PYSEC-2026-4320) ([#685](https://github.com/stritti/nak-district-planner/issues/685)) ([bdedba6](https://github.com/stritti/nak-district-planner/commit/bdedba664cd1d263311a2fab13f2937c046a9654))
* **duties:** exact event intervals, symmetric name matching, one identity per person ([#683](https://github.com/stritti/nak-district-planner/issues/683)) ([9de60c3](https://github.com/stritti/nak-district-planner/commit/9de60c359f23e7cbebf54517829f67f6eefd73cb))
* **leaders:** serialise the duplicate check, canonical punctuation, ignore stale hints ([#682](https://github.com/stritti/nak-district-planner/issues/682)) ([694f9ec](https://github.com/stritti/nak-district-planner/commit/694f9ec8f85d9f96ab2ec5f11761e16e20b180ec))

## [1.4.0](https://github.com/stritti/nak-district-planner/compare/v1.3.0...v1.4.0) (2026-10-20)


### Features

* **admin:** unique district and congregation names, server detail in dialogs ([#651](https://github.com/stritti/nak-district-planner/issues/651)) ([f78cda8](https://github.com/stritti/nak-district-planner/commit/f78cda8cd4fc1428aca072b53afcd734d3913769))
* **duties:** a duty may reference an existing leader (step 2.2b, backend) ([#675](https://github.com/stritti/nak-district-planner/issues/675)) ([601df36](https://github.com/stritti/nak-district-planner/commit/601df36c2e1e9ea61cc48bf4f1ad85a046f6b1fe))
* **duties:** Amtsträger im Dienst-Panel und Gegenrichtung der Prüfung (Schritt 2.2d) ([#676](https://github.com/stritti/nak-district-planner/issues/676)) ([6163db2](https://github.com/stritti/nak-district-planner/commit/6163db2874d2a3d87bd728d1f03fe4b518353066))
* **duties:** cross-congregation duty overlap check for congregation planners (step 2.2c) ([#674](https://github.com/stritti/nak-district-planner/issues/674)) ([e7165b7](https://github.com/stritti/nak-district-planner/commit/e7165b7e2986acbe03cf003fea5145354f063434))
* **duties:** one person cannot hold overlapping duties (step 2.2a) ([#654](https://github.com/stritti/nak-district-planner/issues/654)) ([915373e](https://github.com/stritti/nak-district-planner/commit/915373edda01efc5ca34b26c88adbd2d62e21be9))
* **leaders:** ask before creating a same-named leader (step 2.1) ([#653](https://github.com/stritti/nak-district-planner/issues/653)) ([34f4976](https://github.com/stritti/nak-district-planner/commit/34f497695aa20239df11385d4bfb26acc5f655cc))
* **matrix:** Konflikte in Matrixzellen anzeigen (Schritt 3) ([#655](https://github.com/stritti/nak-district-planner/issues/655)) ([3aaf9c5](https://github.com/stritti/nak-district-planner/commit/3aaf9c50746fe4da980af3221797dd08a4086803))


### Bug Fixes

* **ci:** synchronize CodeQL actions and group Dependabot updates ([#644](https://github.com/stritti/nak-district-planner/issues/644)) ([ee581d6](https://github.com/stritti/nak-district-planner/commit/ee581d66d90f83552a6307c7c50d6c72c1b65522))
* **deps-dev:** bump @vitejs/plugin-vue in /services/frontend ([#661](https://github.com/stritti/nak-district-planner/issues/661)) ([6a7f681](https://github.com/stritti/nak-district-planner/commit/6a7f681cdebecfc946771822dc849975fa008c1e))
* **deps-dev:** bump ruff from 0.16.10 to 0.17.1 in /services/backend ([#659](https://github.com/stritti/nak-district-planner/issues/659)) ([54653d5](https://github.com/stritti/nak-district-planner/commit/54653d5cfd065abdb16c436b73d8c60a7785b7f9))
* **deps-dev:** bump vitest from 5.0.3 to 5.0.5 in /services/frontend ([#660](https://github.com/stritti/nak-district-planner/issues/660)) ([35a7065](https://github.com/stritti/nak-district-planner/commit/35a70650beddfd9e9cfe16cdc7527df615f79908))
* **deps:** bump authlib from 1.8.0 to 1.9.1 in /services/backend ([#664](https://github.com/stritti/nak-district-planner/issues/664)) ([9a9447e](https://github.com/stritti/nak-district-planner/commit/9a9447eee526d60787e7688101ee076e7bc54a4d))
* **deps:** bump fastapi from 0.143.1 to 0.143.2 in /services/backend ([#665](https://github.com/stritti/nak-district-planner/issues/665)) ([6f39250](https://github.com/stritti/nak-district-planner/commit/6f392508bea9c33fdb8cedf2fd910bd3d7e02109))
* **deps:** bump nginxinc/nginx-unprivileged in /services/frontend ([#656](https://github.com/stritti/nak-district-planner/issues/656)) ([225a26a](https://github.com/stritti/nak-district-planner/commit/225a26a6564c80f4e56b4b0190fbefd061e15918))
* **deps:** bump valkey from 6.1.1 to 6.2.0 in /services/backend ([#662](https://github.com/stritti/nak-district-planner/issues/662)) ([2f2cb1f](https://github.com/stritti/nak-district-planner/commit/2f2cb1f294b3ceebbd5011b8429ead550d30fe1a))
* **deps:** update sqlalchemy[asyncio] requirement in /services/backend ([#666](https://github.com/stritti/nak-district-planner/issues/666)) ([0d4b3d7](https://github.com/stritti/nak-district-planner/commit/0d4b3d7ef85141d7594f491cc274f873809cdd8a))
* **duties:** serialize duties and services per leader account and match account-linked leaders ([#677](https://github.com/stritti/nak-district-planner/issues/677)) ([d49c489](https://github.com/stritti/nak-district-planner/commit/d49c489f1031e5cc095ad8ec9faa73a426581569))
* **security:** prevent ICS export token leaks in unhandled exceptions ([#647](https://github.com/stritti/nak-district-planner/issues/647)) ([dc891a8](https://github.com/stritti/nak-district-planner/commit/dc891a8c72bf275f53e2a48dc210e6a7994da397))

## [1.3.0](https://github.com/stritti/nak-district-planner/compare/v1.2.2...v1.3.0) (2026-10-17)


### Features

* **admin:** conditional writes for reminder configurations and event hooks ([#624](https://github.com/stritti/nak-district-planner/issues/624)) ([419e3d3](https://github.com/stritti/nak-district-planner/commit/419e3d3e3e5bcf94818cb420eb7bd6250185c9bb))
* **congregations:** bedingte Schreibzugriffe für den Gemeinde-Dialog ([#621](https://github.com/stritti/nak-district-planner/issues/621)) ([21a0b6f](https://github.com/stritti/nak-district-planner/commit/21a0b6f2684fe3bd5c904d94672bac4e5a33bd77))
* **duties:** conditional writes for the organisational duties panel; archive the change ([#623](https://github.com/stritti/nak-district-planner/issues/623)) ([f3ee884](https://github.com/stritti/nak-district-planner/commit/f3ee884536b8626d6dbbf1b578850a8162fb19d7))


### Bug Fixes

* **security:** ICS-Export-Tokens nur noch als Hash persistieren ([#602](https://github.com/stritti/nak-district-planner/issues/602)) ([#609](https://github.com/stritti/nak-district-planner/issues/609)) ([3b9b23b](https://github.com/stritti/nak-district-planner/commit/3b9b23ba49cc26b57c3f2a8db934e1c92b035b39))

## [1.2.2](https://github.com/stritti/nak-district-planner/compare/v1.2.1...v1.2.2) (2026-10-16)


### Bug Fixes

* **security:** Event-Liste mit begrenztem Zeitraum und SQL-Pagination ([#604](https://github.com/stritti/nak-district-planner/issues/604)) ([#618](https://github.com/stritti/nak-district-planner/issues/618)) ([f32bc4c](https://github.com/stritti/nak-district-planner/commit/f32bc4c79e8a6e7b54c0dc1f4ce544edcc7a5442))
* **security:** geheime ICS-Export-URLs aus Logs, Audit und Traces entfernen ([#603](https://github.com/stritti/nak-district-planner/issues/603)) ([#616](https://github.com/stritti/nak-district-planner/issues/616)) ([d1de8db](https://github.com/stritti/nak-district-planner/commit/d1de8dbacf71eeb0018307ceb257ce9c92e6aeed))
* **security:** require STARTTLS before SMTP authentication ([#606](https://github.com/stritti/nak-district-planner/issues/606)) ([#615](https://github.com/stritti/nak-district-planner/issues/615)) ([e2060c6](https://github.com/stritti/nak-district-planner/commit/e2060c62eac48dcda2a8c29c7bbea7f2928e41ab))
* **security:** Ressourcenbudget für paginierte Kalender-Abrufe ([#605](https://github.com/stritti/nak-district-planner/issues/605)) ([#617](https://github.com/stritti/nak-district-planner/issues/617)) ([71c172c](https://github.com/stritti/nak-district-planner/commit/71c172c3432645f2c30e02e7d447c56369440999))

## [1.2.1](https://github.com/stritti/nak-district-planner/compare/v1.2.0...v1.2.1) (2026-10-16)


### Bug Fixes

* **release:** upgrade note format accepted by the publisher ([#613](https://github.com/stritti/nak-district-planner/issues/613)) ([33966d3](https://github.com/stritti/nak-district-planner/commit/33966d375d0a2aa4ba8996af2489d9b7faf02c21))

## [1.2.0](https://github.com/stritti/nak-district-planner/compare/v1.1.0...v1.2.0) (2026-10-16)


### Features

* **events:** inline category and congregation changes with duty impact preview ([145d326](https://github.com/stritti/nak-district-planner/commit/145d3268096dc88f934c652078afe088e69c8e6b))
* **events:** inline rescheduling in the event list with conditional write and conflict confirmation ([f01196d](https://github.com/stritti/nak-district-planner/commit/f01196d7eecbf053c5aa5afb481c0f6a1a3177dd))
* **events:** inline start, category and congregation on mobile event cards ([23d0767](https://github.com/stritti/nak-district-planner/commit/23d0767544f065d9e8e20931b5b211e08aece93c))
* **events:** Inline-Editing auf mobilen Ereigniskarten ([24c8d81](https://github.com/stritti/nak-district-planner/commit/24c8d81a99a94e83e02e83213e02026f5318f3ac))
* **inline-editing:** Change abschließen und archivieren (bedingte Schreibzugriffe, Tabellen-Regressionen) ([#599](https://github.com/stritti/nak-district-planner/issues/599)) ([1f4848f](https://github.com/stritti/nak-district-planner/commit/1f4848fb090de8a58bec18bfa8642b49fdb668bb))
* **leaders:** inline grade, special role, home congregation and active state ([8d6005f](https://github.com/stritti/nak-district-planner/commit/8d6005f6d15f9bddde7c0d498d89f29cda6bf4f0))
* **leaders:** Inline-Editing in der Amtstragenden-Verwaltung ([72db29d](https://github.com/stritti/nak-district-planner/commit/72db29da6a87d181fde274164aa0b241ff05ea7b))


### Bug Fixes

* **auth:** keep provider details out of adapter errors and throttle JWKS without a cache ([#471](https://github.com/stritti/nak-district-planner/issues/471)) ([2604925](https://github.com/stritti/nak-district-planner/commit/26049255a706dc3629d89afe6f180b79b06fc866))
* **auth:** Provider-Details aus Adapter-Fehlern halten, JWKS ohne Cache drosseln, Spec abgleichen ([#471](https://github.com/stritti/nak-district-planner/issues/471)) ([b1cb206](https://github.com/stritti/nak-district-planner/commit/b1cb206e7aaf9bc4ae8e75eacead21e09eb197e2))
* cover reveal endpoint and hashed-token UI branches, satisfy ruff C408 ([421f902](https://github.com/stritti/nak-district-planner/commit/421f9025c82563330301b7e8dcf98688847eb762))
* derive permission-guard hierarchy from PRIVILEGE_ORDER ([96e0275](https://github.com/stritti/nak-district-planner/commit/96e0275b4fa7af43e1f8a795e0377e2f0a601bce))
* do not hash legacy tokens during unauthenticated feed lookups ([902b8ce](https://github.com/stritti/nak-district-planner/commit/902b8ce1beaa52e18c71f5a2f75bdbecfaa08dae))
* drop unnecessary list comprehension in audit snapshot test ([8ec7423](https://github.com/stritti/nak-district-planner/commit/8ec74233278050c996f00051eb825a8427c61b8c))
* **events:** enforce duty impact server-side and address review findings ([ef4577d](https://github.com/stritti/nak-district-planner/commit/ef4577d75a9631cc2f9dc667951da3acb841f8df))
* expand/contract rollout for hashed export tokens per review ([2792c06](https://github.com/stritti/nak-district-planner/commit/2792c0630f728181d751512013c3a91ef6455dcd))
* **export:** prepare token hashes and preserve one-time calendar links ([7c95652](https://github.com/stritti/nak-district-planner/commit/7c95652e5b896a3208901d47483cf3a1da3ebf84))
* **export:** preserve one-time links during the token hash expand rollout ([dd85c29](https://github.com/stritti/nak-district-planner/commit/dd85c29ec09487487e7876ec9c6d70d008c78777))
* hash-only migration without column type change, complete spec scenarios, align test toast ([a1bef06](https://github.com/stritti/nak-district-planner/commit/a1bef06e503a912a4863ff68396f0d0650ed687f))
* interpolate role filter in duty_assignment_count SQL and drop unused f-prefixes ([52b8349](https://github.com/stritti/nak-district-planner/commit/52b83491d3d0a5a47823ffee9c27ab36a0c7fdee))
* **leaders:** enforce deactivation confirmation server-side and reload inactive leaders after 412 ([cb2af46](https://github.com/stritti/nak-district-planner/commit/cb2af462a7e5f9a03eb8e078ca671bc96789f6b4))
* **planning:** stabiler Fehlervertrag für wiederkehrende Termine ([#557](https://github.com/stritti/nak-district-planner/issues/557)) ([d2b31f7](https://github.com/stritti/nak-district-planner/commit/d2b31f7b0dddcff1e2a5ab3a707d8709ea6aa8cc))
* **planning:** stable error contract for single recurring occurrence actions ([#557](https://github.com/stritti/nak-district-planner/issues/557)) ([d2a6aa5](https://github.com/stritti/nak-district-planner/commit/d2a6aa5a2098811b3ee814ee6afe90e36bab2e2e))
* **planning:** whitelist-only error display and codes for template endpoints ([#557](https://github.com/stritti/nak-district-planner/issues/557)) ([78d79dd](https://github.com/stritti/nak-district-planner/commit/78d79ddb09987434b544f7b13b123d52326579b9))
* RLS-aware export token lookup for legacy plaintext rows ([4e888cc](https://github.com/stritti/nak-district-planner/commit/4e888cce7249db9c0aabfef326eeee0872b2e99f))
* **security:** clientweite Rate-Limit-Buckets statt URL-Pfad ([#600](https://github.com/stritti/nak-district-planner/issues/600)) ([#607](https://github.com/stritti/nak-district-planner/issues/607)) ([199cd4b](https://github.com/stritti/nak-district-planner/commit/199cd4b5432072e9c0b867a8e94e5490ed7b3c04))
* **security:** Notification-Status pro Benutzer isolieren ([#601](https://github.com/stritti/nak-district-planner/issues/601)) ([#608](https://github.com/stritti/nak-district-planner/issues/608)) ([677c91b](https://github.com/stritti/nak-district-planner/commit/677c91b7bad0d9ee918bc997e298616c869fdb7e))

## [1.1.0](https://github.com/stritti/nak-district-planner/compare/v1.0.0...v1.1.0) (2026-10-15)


### Features

* add configurable event duties ([#579](https://github.com/stritti/nak-district-planner/issues/579)) ([414bf0f](https://github.com/stritti/nak-district-planner/commit/414bf0fe641216880009aa9c8895fb22ec8eba90))
* **events:** validate dependent schedule and congregation edits (stack 3/3) ([#578](https://github.com/stritti/nak-district-planner/issues/578)) ([843dd1b](https://github.com/stritti/nak-district-planner/commit/843dd1b5d2ac666f26fcc9e393c3e899bcec5f59))
* guarded inline editing foundation for event tables ([#576](https://github.com/stritti/nak-district-planner/issues/576)) ([c6449d8](https://github.com/stritti/nak-district-planner/commit/c6449d81a789f448ab66c1e69011243324f15c45))
* **matrix:** conditional inline duty assignments (stack 2/3) ([#577](https://github.com/stritti/nak-district-planner/issues/577)) ([f2f896c](https://github.com/stritti/nak-district-planner/commit/f2f896c1d9893b6863aa4afd808fc5ba623e5520))
* **planning:** recurring event templates and deterministic month rules ([#557](https://github.com/stritti/nak-district-planner/issues/557)) ([#570](https://github.com/stritti/nak-district-planner/issues/570)) ([5180941](https://github.com/stritti/nak-district-planner/commit/518094118e801c864d2ab8a4c1bcc37f98f1f461))


### Bug Fixes

* **auth/planning:** lock down congregation role contract and moved series ([#503](https://github.com/stritti/nak-district-planner/issues/503)) ([#571](https://github.com/stritti/nak-district-planner/issues/571)) ([9e72a49](https://github.com/stritti/nak-district-planner/commit/9e72a49534207f36c0b2a5799d3bcfd604b84a2b))
* ignore gaphify ([881ab04](https://github.com/stritti/nak-district-planner/commit/881ab040c93f6067c63c6b8da5a94ac3ad7788db))
* **ops:** production hardening and migrated restore verification ([#472](https://github.com/stritti/nak-district-planner/issues/472)) ([#574](https://github.com/stritti/nak-district-planner/issues/574)) ([cbdf4b2](https://github.com/stritti/nak-district-planner/commit/cbdf4b2c596c7124d8c46e6b6fae19004b44cf9e))
* **sync:** persist failures, avoid blocking locks and use Valkey ([#470](https://github.com/stritti/nak-district-planner/issues/470)) ([#568](https://github.com/stritti/nak-district-planner/issues/568)) ([8760e19](https://github.com/stritti/nak-district-planner/commit/8760e192e9ab28299d0aebcce3b298a41a953acd))

## [1.0.0](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.9...v1.0.0) (2026-10-10)


### Bug Fixes

* **release:** promote 1.0.0 from rc.9 to stable ([#563](https://github.com/stritti/nak-district-planner/issues/563)) ([a260c5b](https://github.com/stritti/nak-district-planner/commit/a260c5ba76878aafd9d66fa43c18706b5cd81657))

## [1.0.0-rc.9](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.8...v1.0.0-rc.9) (2026-10-10)


### Features

* **events:** manually create drafts, delete unreleased events, preserve cancellations ([#545](https://github.com/stritti/nak-district-planner/issues/545)) ([67c8f22](https://github.com/stritti/nak-district-planner/commit/67c8f22daa0070bd8c443efcfc933b6efc735ab4))


### Bug Fixes

* **license:** preserve modes and harden SPDX checks ([#560](https://github.com/stritti/nak-district-planner/issues/560)) ([11420de](https://github.com/stritti/nak-district-planner/commit/11420de3e31017dc38bccb3f48b03554a20b7e6d))
* **matrix:** Datums-Header beim Scrollen fixieren ([#543](https://github.com/stritti/nak-district-planner/issues/543)) ([#544](https://github.com/stritti/nak-district-planner/issues/544)) ([27b5092](https://github.com/stritti/nak-district-planner/commit/27b5092f8843f9a56bd8c1a9d8e12c3dda6f0f5f))

## [1.0.0-rc.8](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.7...v1.0.0-rc.8) (2026-10-10)


### Features

* **frontend:** retain filters and sorting during a session ([#537](https://github.com/stritti/nak-district-planner/issues/537)) ([eca8294](https://github.com/stritti/nak-district-planner/commit/eca82945107ea0a74864a5204177e19c0e088fa2))
* **matrix,export:** Gastgeber als Titel und Ort eingeladener Gottesdienste ([#531](https://github.com/stritti/nak-district-planner/issues/531)) ([9fc3f50](https://github.com/stritti/nak-district-planner/commit/9fc3f50179fe540e2888db5d10032191ef8357df))
* **matrix:** horizontale Scrollleiste immer am unteren Rand des sichtbaren Bereichs ([#532](https://github.com/stritti/nak-district-planner/issues/532)) ([abf8e79](https://github.com/stritti/nak-district-planner/commit/abf8e79dffc42a60aee9af4c221bdb6c68dc0ab2))
* **matrix:** kompakte Dienstleiter-Auswahl mit automatischem Treffer ([#534](https://github.com/stritti/nak-district-planner/issues/534)) ([09d7907](https://github.com/stritti/nak-district-planner/commit/09d7907f9458be938a0c15c46f0947eb762b99bd))
* **ux:** globalen Bezirkskontext in die Hauptnavigation verlegen ([#542](https://github.com/stritti/nak-district-planner/issues/542)) ([c8d7b7f](https://github.com/stritti/nak-district-planner/commit/c8d7b7f3f4c424101cc9416a216ecfa03d588129))


### Bug Fixes

* **ci:** align image policy tests with release-only publication ([#541](https://github.com/stritti/nak-district-planner/issues/541)) ([8309b74](https://github.com/stritti/nak-district-planner/commit/8309b7494c54fc58ec329117f7cffaf6bbe868b7))
* **ci:** publish Docker images only for releases ([#535](https://github.com/stritti/nak-district-planner/issues/535)) ([eb04b5f](https://github.com/stritti/nak-district-planner/commit/eb04b5f71c8bcd54b784545bf03367c28f7ab00b))
* **pwa:** keep calendar exports out of navigation fallback ([#540](https://github.com/stritti/nak-district-planner/issues/540)) ([2d55109](https://github.com/stritti/nak-district-planner/commit/2d551093263563d70b84368a4099e9ba20b11435))

## [1.0.0-rc.7](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.6...v1.0.0-rc.7) (2026-10-09)


### Bug Fixes

* **idp:** Audience-Mapper im Keycloak-Setup anlegen und dokumentieren ([#526](https://github.com/stritti/nak-district-planner/issues/526)) ([9b08200](https://github.com/stritti/nak-district-planner/commit/9b0820078e520a7f26c1fa21fe608cd6b1606326)), closes [#511](https://github.com/stritti/nak-district-planner/issues/511)
* **matrix:** eingeladene Gemeinden zeigen 'Eingeladen nach' statt Luecke ([#529](https://github.com/stritti/nak-district-planner/issues/529)) ([79ccd26](https://github.com/stritti/nak-district-planner/commit/79ccd2601c8f37e46a372377ac48aa976ed39705))

## [1.0.0-rc.6](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.5...v1.0.0-rc.6) (2026-10-09)


### Features

* **events:** Verantwortliche:n / Dienstleiter:in in der Eventübersicht zuordnen ([#524](https://github.com/stritti/nak-district-planner/issues/524)) ([1e15047](https://github.com/stritti/nak-district-planner/commit/1e15047bfaa0380f1a7b56c5f77fa83df777c52d))


### Bug Fixes

* **frontend:** resolve the backend through Docker DNS per request ([#519](https://github.com/stritti/nak-district-planner/issues/519)) ([474a758](https://github.com/stritti/nak-district-planner/commit/474a7582c0be576f5c36adc8edbab41589fe676a))
* **frontend:** stop the navigation from overlapping (badges, links, user area) ([#521](https://github.com/stritti/nak-district-planner/issues/521)) ([b0484a0](https://github.com/stritti/nak-district-planner/commit/b0484a0fd678f2cba8f73e8118603e0517ec5935))
* **matrix:** verschobene Gottesdienste bleiben in der Matrix zuweisbar ([#523](https://github.com/stritti/nak-district-planner/issues/523)) ([62fa6b5](https://github.com/stritti/nak-district-planner/commit/62fa6b5a7c654c22fd898f9b543b91c39e04e226))

## [1.0.0-rc.5](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.4...v1.0.0-rc.5) (2026-10-09)


### Features

* **frontend:** Frontend- und Backend-Version unauffällig im Footer anzeigen ([#516](https://github.com/stritti/nak-district-planner/issues/516)) ([2bad391](https://github.com/stritti/nak-district-planner/commit/2bad391ddb919391e71daeb0c3c793774d49c983))

## [1.0.0-rc.4](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.3...v1.0.0-rc.4) (2026-10-09)


### Bug Fixes

* **auth:** return a real 204 from /oidc/revoke instead of the injected Response ([#512](https://github.com/stritti/nak-district-planner/issues/512)) ([b99f99c](https://github.com/stritti/nak-district-planner/commit/b99f99c30d81f9bdb0095d899c0ba94cddb90079))
* **auth:** stop signed-out version check from wiping the PKCE verifier ([#513](https://github.com/stritti/nak-district-planner/issues/513)) ([b678401](https://github.com/stritti/nak-district-planner/commit/b6784015c3f9187673d12cd7b0939c8f0a3f6c34))

## [1.0.0-rc.3](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.2...v1.0.0-rc.3) (2026-10-09)


### Features

* **deploy:** production stack with Traefik, Keycloak and released GHCR images ([#509](https://github.com/stritti/nak-district-planner/issues/509)) ([82e23c4](https://github.com/stritti/nak-district-planner/commit/82e23c46ff91a4b0747c6da35044228380ce9588))


### Bug Fixes

* **docs:** serve GitHub Pages below the repository path ([#510](https://github.com/stritti/nak-district-planner/issues/510)) ([3fb80e6](https://github.com/stritti/nak-district-planner/commit/3fb80e6ec46a61800d7017acb7ca1015c08a59f1))
* **release:** keep the duplicate archive out of autogenerate; restore CHANGELOG order ([#504](https://github.com/stritti/nak-district-planner/issues/504)) ([70ed16a](https://github.com/stritti/nak-district-planner/commit/70ed16a4774e4a456a83e98a019b87dfd5e8bde5))
* **security:** remove tracked Keycloak env backup and block future commits ([#506](https://github.com/stritti/nak-district-planner/issues/506)) ([be8c775](https://github.com/stritti/nak-district-planner/commit/be8c77572115f683b957e4a943de2c690b20b769))
* **security:** require client-bound introspection for opaque OIDC tokens ([#505](https://github.com/stritti/nak-district-planner/issues/505)) ([77b5f9e](https://github.com/stritti/nak-district-planner/commit/77b5f9ed3b97a8fe68a5a016b5278b46db6878ba))

## [1.0.0-rc.2](https://github.com/stritti/nak-district-planner/compare/v1.0.0-rc.1...v1.0.0-rc.2) (2026-10-08)


### Bug Fixes

* **auth:** make OIDC token validation fail closed ([#438](https://github.com/stritti/nak-district-planner/issues/438)) ([8ea2612](https://github.com/stritti/nak-district-planner/commit/8ea2612e6caa24b0deb362df06b1e737465ecb9f))
* **auth:** require verified email for registration auto-linking ([#478](https://github.com/stritti/nak-district-planner/issues/478)) ([05f61e3](https://github.com/stritti/nak-district-planner/commit/05f61e386a1fd04ef8f427794e12883a2e529413))
* **calendar:** support only ICS and CalDAV for 1.0 ([#487](https://github.com/stritti/nak-district-planner/issues/487)) ([36dc685](https://github.com/stritti/nak-district-planner/commit/36dc68590bf208bf1310394ef2553b18bf6aa41c))
* **deploy:** run a single Celery beat scheduler and reserve latest for stable releases ([#480](https://github.com/stritti/nak-district-planner/issues/480)) ([942b430](https://github.com/stritti/nak-district-planner/commit/942b430512871172fd4eb0804877ff77d5717c94))
* **deploy:** stop workers on unreachable DB, route make migrate through .env.db ([#500](https://github.com/stritti/nak-district-planner/issues/500)) ([fe9e545](https://github.com/stritti/nak-district-planner/commit/fe9e5457c9423f3198ecef91ea55c51b7a174afb))
* **domain:** one assignment per slot, per-leader lock and cross-tenant reference checks ([#484](https://github.com/stritti/nak-district-planner/issues/484)) ([8997ba6](https://github.com/stritti/nak-district-planner/commit/8997ba6c00e0620f2fb0f1c1c0c088f6ac66146e))
* **planning:** one slot-visibility rule for matrix, event list and ICS export ([#485](https://github.com/stritti/nak-district-planner/issues/485)) ([56eb5bf](https://github.com/stritti/nak-district-planner/commit/56eb5bf251f16bff6c261a4c105bd31d50e74a5e))
* **planning:** stable generator key prevents re-creating moved draft services ([#491](https://github.com/stritti/nak-district-planner/issues/491)) ([4351210](https://github.com/stritti/nak-district-planner/commit/43512108bc42bbf2b7df63d601da6d7327b632fc))
* **security:** accept CSRF token only from the request header ([#460](https://github.com/stritti/nak-district-planner/issues/460)) ([32e1f7d](https://github.com/stritti/nak-district-planner/commit/32e1f7dbbe472e0dddd4af9d464dd650e6255d0f))
* **security:** bump source-map-js to 1.2.2 in all Bun lockfiles ([#459](https://github.com/stritti/nak-district-planner/issues/459)) ([a183f81](https://github.com/stritti/nak-district-planner/commit/a183f816efa7481d71346fb4c91b7b693fc1498d))
* **security:** prevent SSRF in ICS/CalDAV calendar fetching ([#486](https://github.com/stritti/nak-district-planner/issues/486)) ([9261a4e](https://github.com/stritti/nak-district-planner/commit/9261a4ee438b3042d97d1201f6e873c80c1716c7))
* **security:** resolve client IP only from trusted proxies ([#479](https://github.com/stritti/nak-district-planner/issues/479)) ([d3c923a](https://github.com/stritti/nak-district-planner/commit/d3c923a46af5025b16b344d408140ec028ecaee0))
* **sync:** bound sync window, expand recurring events, reconcile ICS deletions ([#483](https://github.com/stritti/nak-district-planner/issues/483)) ([e5d10c0](https://github.com/stritti/nak-district-planner/commit/e5d10c0c70a9117a825597f6e7db6cccedf4533d))
* **update:** remove in-app update execution, prerelease-aware version check ([#481](https://github.com/stritti/nak-district-planner/issues/481)) ([9914da2](https://github.com/stritti/nak-district-planner/commit/9914da202263aeca6044311b2cab5cf83a3c3f91))
* **worker:** dispose DB pool before each task's event loop closes ([#477](https://github.com/stritti/nak-district-planner/issues/477)) ([cd4d7e1](https://github.com/stritti/nak-district-planner/commit/cd4d7e1de83066d35cdd9f4a0d2488db8ef8bb33))
* **worker:** restore the type parameter of _run_as_system_worker (main red) ([#499](https://github.com/stritti/nak-district-planner/issues/499)) ([354245b](https://github.com/stritti/nak-district-planner/commit/354245bb53a05a26833af4ddf365fdfd47872313))

## [1.0.0-rc.1](https://github.com/stritti/nak-district-planner/compare/v0.34.0...v1.0.0-rc.1) (2026-10-03)


### Features

* **sync:** expose CONFLICT state and resolve-conflict endpoint (Roadmap-Task 3.7) ([#412](https://github.com/stritti/nak-district-planner/issues/412)) ([09d7da2](https://github.com/stritti/nak-district-planner/commit/09d7da25a3cd7d8695c62ca7bb5ec9b19251f250))


### Bug Fixes

* **backend:** resolve remaining ruff findings ([#406](https://github.com/stritti/nak-district-planner/issues/406)) ([a1a064d](https://github.com/stritti/nak-district-planner/commit/a1a064da3be20f470bb443dcc7ebdbafa5b80f24))
* **ci:** serialize Pages deployments ([529fa44](https://github.com/stritti/nak-district-planner/commit/529fa44e6871451bb773ca7904ae501ac323523c))
* **ci:** use locked Bun install for docs build ([7766f31](https://github.com/stritti/nak-district-planner/commit/7766f315ed9dfdf5a5287560d9abe1142a738fde))
* **sync:** follow up review findings from [#412](https://github.com/stritti/nak-district-planner/issues/412) and [#413](https://github.com/stritti/nak-district-planner/issues/413) ([#415](https://github.com/stritti/nak-district-planner/issues/415)) ([5e4cfd8](https://github.com/stritti/nak-district-planner/commit/5e4cfd81493551c9b93928c0df2a6e17e99b2976))


### Performance Improvements

* **ci:** optimize GitHub Actions caching and redundant work ([#410](https://github.com/stritti/nak-district-planner/issues/410)) ([58e76e2](https://github.com/stritti/nak-district-planner/commit/58e76e20f9b281aaaa5c63968358b190d1e5f9f9))


### Miscellaneous Chores

* **release:** prepare v1.0.0 release candidate ([#416](https://github.com/stritti/nak-district-planner/issues/416)) ([c4ac86e](https://github.com/stritti/nak-district-planner/commit/c4ac86e69b9fa19d4c0770bda44064c8124e9a6c))

## [0.34.0](https://github.com/stritti/nak-district-planner/compare/v0.33.0...v0.34.0) (2026-10-02)


### Features

* **events:** mark and filter worship services in event overview ([#370](https://github.com/stritti/nak-district-planner/issues/370)) ([aa5dfa0](https://github.com/stritti/nak-district-planner/commit/aa5dfa0afa363f7a1b52bcdc9285ac870abad0c4))
* **frontend:** add role-based contextual help ([#380](https://github.com/stritti/nak-district-planner/issues/380)) ([683c23b](https://github.com/stritti/nak-district-planner/commit/683c23b1d7c1b6d27fa4680c0ce0c05a3c914a63))
* **frontend:** finish UX improvements ([#381](https://github.com/stritti/nak-district-planner/issues/381)) ([e99139b](https://github.com/stritti/nak-district-planner/commit/e99139ba2641f9b2a439b9e8f612655d881a3d34))


### Bug Fixes

* [#383](https://github.com/stritti/nak-district-planner/issues/383) und [#390](https://github.com/stritti/nak-district-planner/issues/390) nach fehlerhaftem Merge in [#384](https://github.com/stritti/nak-district-planner/issues/384) wiederherstellen ([#400](https://github.com/stritti/nak-district-planner/issues/400)) ([4db84ea](https://github.com/stritti/nak-district-planner/commit/4db84ea056b24220df8f47d7b62f6a3b5993eeeb))
* **backend:** bind lambda params and drop unused content hashes ([#405](https://github.com/stritti/nak-district-planner/issues/405)) ([83b9766](https://github.com/stritti/nak-district-planner/commit/83b976689ce8c8e54a4457aa9c33178b53b88914))
* **ci:** resolve shared markdownlint baseline findings ([#389](https://github.com/stritti/nak-district-planner/issues/389)) ([41a5810](https://github.com/stritti/nak-district-planner/commit/41a5810ee1f4f52de052951058b66611f8fe0ef7))

## [0.33.0](https://github.com/stritti/nak-district-planner/compare/v0.32.0...v0.33.0) (2026-09-18)


### Features

* add dedicated health check endpoint ([cc77bd4](https://github.com/stritti/nak-district-planner/commit/cc77bd48e14a1cc41b7f703fa5ec76612a0c1d71))


### Bug Fixes

* address PR review feedback ([3765866](https://github.com/stritti/nak-district-planner/commit/37658663c3d47c316ca15a0f44ff8d8e7b0117ad))
* expose auto-matched sync count in API ([eafd8c7](https://github.com/stritti/nak-district-planner/commit/eafd8c761102c9da7327102f86ae27d1513682bd))
* expose auto-matched sync count in API ([d99a374](https://github.com/stritti/nak-district-planner/commit/d99a374b576875a33d44d655f41629913488f1c7))
* **frontend:** extend session automatically during active use ([55ae0ec](https://github.com/stritti/nak-district-planner/commit/55ae0ecf1405e7bd4aa8bacf7da8b6790be889e8))
* **frontend:** extend session automatically during active use ([c670051](https://github.com/stritti/nak-district-planner/commit/c6700511267d2fbe2b4931b1cb300c2b47ed8897))
* normalize legacy health helper response ([7c4d231](https://github.com/stritti/nak-district-planner/commit/7c4d2317dfb7ec8389b4788521bdb938ca22e88d))
* preserve legacy redis health status ([59dd257](https://github.com/stritti/nak-district-planner/commit/59dd25796d2bcce6c2f9bb50580af94073e8bc51))
* remove obsolete registration test patch ([2b34c4a](https://github.com/stritti/nak-district-planner/commit/2b34c4a8853820845a96c4507bcdaa04ed1cd770))

## [0.32.0](https://github.com/stritti/nak-district-planner/compare/v0.31.2...v0.32.0) (2026-09-17)


### Features

* **api:** add leader unavailability routes ([ce03434](https://github.com/stritti/nak-district-planner/commit/ce03434ed8fe398ebb2952f0e88d8bf38f5fdbfd))
* **api:** type conflict error responses ([7e72e84](https://github.com/stritti/nak-district-planner/commit/7e72e84de83458b38b5223bdb25c30f42c3eae30))
* **db:** add leader unavailability repository ([27c2011](https://github.com/stritti/nak-district-planner/commit/27c201166f810b200372eddc5c2bad74bcac0ba8))
* **db:** persist leader unavailability ([06016e4](https://github.com/stritti/nak-district-planner/commit/06016e406bd73ab912d950007846c155f229548e))
* **domain:** add conflict service orchestrator ([942b607](https://github.com/stritti/nak-district-planner/commit/942b6075d382b70a3a277b24e433d33f06a0f3c9))
* **domain:** add initial planning conflict context ([1c0f742](https://github.com/stritti/nak-district-planner/commit/1c0f7429a1a6becae877c06b90dad8f77dc71070))
* **domain:** add leader unavailability model ([317ec00](https://github.com/stritti/nak-district-planner/commit/317ec00cdcbe9859164bbebc6b76f85f24d87da4))
* **domain:** add planning conflict rules ([ea7037a](https://github.com/stritti/nak-district-planner/commit/ea7037a30f054bf22c7f89974c4aa15e4c6b4e47))
* **domain:** configure default conflict rules ([d563558](https://github.com/stritti/nak-district-planner/commit/d563558060cdf088e1ed5ac4148ead7c05dff7fe))
* **planning:** add domain conflict checks ([ffcd12b](https://github.com/stritti/nak-district-planner/commit/ffcd12b9870f642735c212bb88ebd2ade3ab8cd1))
* **planning:** complete conflict check API integration ([169840a](https://github.com/stritti/nak-district-planner/commit/169840a9e33f2ae73fba19d453edf3ca3326c336))
* **planning:** configure conflict checks ([d10a253](https://github.com/stritti/nak-district-planner/commit/d10a253c812739590eee6f74036d570de9f00bc9))
* **planning:** enforce assignment conflicts ([b965235](https://github.com/stritti/nak-district-planner/commit/b9652359821a5426fba59581b91d3bcb819a9cd8))

## [0.31.2](https://github.com/stritti/nak-district-planner/compare/v0.31.1...v0.31.2) (2026-09-17)


### Bug Fixes

* **db:** harden duplicate planning slot reconciliation ([c4ae73a](https://github.com/stritti/nak-district-planner/commit/c4ae73a00f936c1a2944b2a6f4cd033b1770aed4))

## [0.31.1](https://github.com/stritti/nak-district-planner/compare/v0.31.0...v0.31.1) (2026-09-17)


### Bug Fixes

* **ci:** unify release-please to single root package so single-path releases tag correctly ([cee289d](https://github.com/stritti/nak-district-planner/commit/cee289d9ebece66718760093418ac6e4ad673006))

## [0.31.0](https://github.com/stritti/nak-district-planner/compare/v0.30.0...v0.31.0) (2026-09-16)


### Features

* **ci:** build docker images in release run as GHCR release artifacts ([c6127c2](https://github.com/stritti/nak-district-planner/commit/c6127c25454d1838006ad7502ed51a0c1cb5a3a1))

## [0.30.0](https://github.com/stritti/nak-district-planner/compare/v0.29.2...v0.30.0) (2026-09-16)


### Features

* Code-Review Findings PR-5 bis PR-8, PR-10 umgesetzt ([#234](https://github.com/stritti/nak-district-planner/issues/234)) ([c02f65e](https://github.com/stritti/nak-district-planner/commit/c02f65eafb1b454e7a9b9d9795252395b0500f53))
* **db:** prevent duplicate active planning slots per congregation/time ([#311](https://github.com/stritti/nak-district-planner/issues/311)) ([117a428](https://github.com/stritti/nak-district-planner/commit/117a42856603e7f516d8871d03404d2c24a137ff))
* **ops:** add backup/restore automation with production guard ([#308](https://github.com/stritti/nak-district-planner/issues/308)) ([f68cf66](https://github.com/stritti/nak-district-planner/commit/f68cf664918384b43e57dcaa696ea50a07a1ef48))
* replace Redis with Valkey — drop-in replacement with full rename ([#296](https://github.com/stritti/nak-district-planner/issues/296)) ([bcb1c23](https://github.com/stritti/nak-district-planner/commit/bcb1c23dbcdf95a021147e696948e158d35ef789))


### Bug Fixes

* **ci:** fallback to GITHUB_TOKEN when RELEASE_PLEASE_TOKEN missing ([92c112b](https://github.com/stritti/nak-district-planner/commit/92c112ba4e4bcc6c956e82c07e1e932f5a74e588))
* **tests:** isolate production_guard tests from local .env leakage ([#309](https://github.com/stritti/nak-district-planner/issues/309)) ([4852c79](https://github.com/stritti/nak-district-planner/commit/4852c790cd0b5cea27bbd9288bba8395063d8752))
* upgrade click to 8.4.2 to resolve PYSEC-2026-2132 command injection vulnerability ([16ef998](https://github.com/stritti/nak-district-planner/commit/16ef998423216b7570588e4c27d28f333c385daf))

## [v0.29.3] - 2026-08-11

### Features
* feat(uc-02): persist and display last_sync_error for calendar integrations (b5bcfe3)
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)

### Bug Fixes
* fix: upgrade click to 8.4.2 to resolve PYSEC-2026-2132 command injection vulnerability (16ef998)
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)

### Other Changes
* chore: release v0.29.2 (4e273b0)
* refactor(uc-01): extract CalendarIntegrationService and raise CalendarConnectorError (#264) (8166064)
* chore: release v0.29.1 (63e30eb)
* docs: mark uc-02 last_sync_error tasks complete (9a8c222)
* chore: release v0.29.0 (4a450bb)
* docs: mark verified-complete tasks in planning-slot, uc-01, rbac changes (fbe37c6)
* ci: optimize actions caching and redundant jobs (#263) (b8efe7c)
* build(deps-dev): Bump vue-tsc to 3.3.9 and typescript-eslint to 8.66.0 in /services/frontend (#262) (b500979)
* build(deps): Bump pinia from 3.0.4 to 4.0.2 in /services/frontend (#254) (de2527d)
* build(deps): Bump redis from 8.0.1 to 8.1.0 in /services/backend (#258) (bac6356)

## [v0.29.2] - 2026-08-11

### Features
* feat(uc-02): persist and display last_sync_error for calendar integrations (b5bcfe3)
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* refactor(uc-01): extract CalendarIntegrationService and raise CalendarConnectorError (#264) (8166064)
* chore: release v0.29.1 (63e30eb)
* docs: mark uc-02 last_sync_error tasks complete (9a8c222)
* chore: release v0.29.0 (4a450bb)
* docs: mark verified-complete tasks in planning-slot, uc-01, rbac changes (fbe37c6)
* ci: optimize actions caching and redundant jobs (#263) (b8efe7c)
* build(deps-dev): Bump vue-tsc to 3.3.9 and typescript-eslint to 8.66.0 in /services/frontend (#262) (b500979)
* build(deps): Bump pinia from 3.0.4 to 4.0.2 in /services/frontend (#254) (de2527d)
* build(deps): Bump redis from 8.0.1 to 8.1.0 in /services/backend (#258) (bac6356)
* build(deps): Bump starlette from 1.3.1 to 1.4.1 in /services/backend (#259) (779ce1c)

## [v0.29.1] - 2026-08-10

### Features
* feat(uc-02): persist and display last_sync_error for calendar integrations (b5bcfe3)
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* docs: mark uc-02 last_sync_error tasks complete (9a8c222)
* chore: release v0.29.0 (4a450bb)
* docs: mark verified-complete tasks in planning-slot, uc-01, rbac changes (fbe37c6)
* ci: optimize actions caching and redundant jobs (#263) (b8efe7c)
* build(deps-dev): Bump vue-tsc to 3.3.9 and typescript-eslint to 8.66.0 in /services/frontend (#262) (b500979)
* build(deps): Bump pinia from 3.0.4 to 4.0.2 in /services/frontend (#254) (de2527d)
* build(deps): Bump redis from 8.0.1 to 8.1.0 in /services/backend (#258) (bac6356)
* build(deps): Bump starlette from 1.3.1 to 1.4.1 in /services/backend (#259) (779ce1c)
* test: Negative-Tests für geschützte Routen (403 bei falscher Rolle) (PR-A) (#251) (d2cdf11)
* build(deps): Bump mako from 1.3.12 to 1.4.1 in /services/backend (#260) (814322f)

## [v0.29.0] - 2026-08-10

### Features
* feat(uc-02): persist and display last_sync_error for calendar integrations (b5bcfe3)
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* docs: mark verified-complete tasks in planning-slot, uc-01, rbac changes (fbe37c6)
* ci: optimize actions caching and redundant jobs (#263) (b8efe7c)
* build(deps-dev): Bump vue-tsc to 3.3.9 and typescript-eslint to 8.66.0 in /services/frontend (#262) (b500979)
* build(deps): Bump pinia from 3.0.4 to 4.0.2 in /services/frontend (#254) (de2527d)
* build(deps): Bump redis from 8.0.1 to 8.1.0 in /services/backend (#258) (bac6356)
* build(deps): Bump starlette from 1.3.1 to 1.4.1 in /services/backend (#259) (779ce1c)
* test: Negative-Tests für geschützte Routen (403 bei falscher Rolle) (PR-A) (#251) (d2cdf11)
* build(deps): Bump mako from 1.3.12 to 1.4.1 in /services/backend (#260) (814322f)
* build(deps): Bump github/codeql-action from 4.37.3 to 4.37.6 (#261) (93bdf83)
* build(deps-dev): Bump @playwright/test in /services/frontend (#257) (f66e57d)

## [v0.28.7] - 2026-07-20

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* build(deps): Bump opentelemetry-instrumentation-celery (#233) (b6a207c)
* chore: release v0.28.6 (b9b2f6c)
* build(deps-dev): Bump ruff from 0.15.21 to 0.15.22 in /services/backend (#228) (8a31e1c)
* chore: release v0.28.5 (a7f1a4c)
* build(deps-dev): Bump @pinia/testing in /services/frontend (#229) (edd0b89)
* chore: release v0.28.4 (7d869f3)
* build(deps): Bump alembic from 1.18.4 to 1.18.5 in /services/backend (#230) (02c3c5d)
* chore: release v0.28.3 (92006de)
* build(deps): Bump actions/setup-node from 6 to 7 (#224) (116579e)
* chore: release v0.28.2 (c4da7eb)

## [v0.28.6] - 2026-07-20

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* build(deps-dev): Bump ruff from 0.15.21 to 0.15.22 in /services/backend (#228) (8a31e1c)
* chore: release v0.28.5 (a7f1a4c)
* build(deps-dev): Bump @pinia/testing in /services/frontend (#229) (edd0b89)
* chore: release v0.28.4 (7d869f3)
* build(deps): Bump alembic from 1.18.4 to 1.18.5 in /services/backend (#230) (02c3c5d)
* chore: release v0.28.3 (92006de)
* build(deps): Bump actions/setup-node from 6 to 7 (#224) (116579e)
* chore: release v0.28.2 (c4da7eb)
* test: coverage oidc 92%, claims_validation 96%, jwt_claims 89% (6fd4a68)
* chore: release v0.28.1 (bf6ef39)

## [v0.28.5] - 2026-07-20

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* build(deps-dev): Bump @pinia/testing in /services/frontend (#229) (edd0b89)
* chore: release v0.28.4 (7d869f3)
* build(deps): Bump alembic from 1.18.4 to 1.18.5 in /services/backend (#230) (02c3c5d)
* chore: release v0.28.3 (92006de)
* build(deps): Bump actions/setup-node from 6 to 7 (#224) (116579e)
* chore: release v0.28.2 (c4da7eb)
* test: coverage oidc 92%, claims_validation 96%, jwt_claims 89% (6fd4a68)
* chore: release v0.28.1 (bf6ef39)
* refactor: RBAC-Guard-Konsolidierung auf require_role_in_district() (PR-4) (5d6c43e)
* chore: release v0.28.0 (2e72c48)

## [v0.28.4] - 2026-07-20

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* build(deps): Bump alembic from 1.18.4 to 1.18.5 in /services/backend (#230) (02c3c5d)
* chore: release v0.28.3 (92006de)
* build(deps): Bump actions/setup-node from 6 to 7 (#224) (116579e)
* chore: release v0.28.2 (c4da7eb)
* test: coverage oidc 92%, claims_validation 96%, jwt_claims 89% (6fd4a68)
* chore: release v0.28.1 (bf6ef39)
* refactor: RBAC-Guard-Konsolidierung auf require_role_in_district() (PR-4) (5d6c43e)
* chore: release v0.28.0 (2e72c48)
* Merge pull request #212 from stritti/test/coverage-verification-auth-rbac-sync (5e65fbf)
* Merge pull request #222 from stritti/dependabot/uv/services/backend/uvicorn-standard--gte-0.51.0 (e2e006a)

## [v0.28.3] - 2026-07-20

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* build(deps): Bump actions/setup-node from 6 to 7 (#224) (116579e)
* chore: release v0.28.2 (c4da7eb)
* test: coverage oidc 92%, claims_validation 96%, jwt_claims 89% (6fd4a68)
* chore: release v0.28.1 (bf6ef39)
* refactor: RBAC-Guard-Konsolidierung auf require_role_in_district() (PR-4) (5d6c43e)
* chore: release v0.28.0 (2e72c48)
* Merge pull request #212 from stritti/test/coverage-verification-auth-rbac-sync (5e65fbf)
* Merge pull request #222 from stritti/dependabot/uv/services/backend/uvicorn-standard--gte-0.51.0 (e2e006a)
* build(deps): Update uvicorn[standard] requirement in /services/backend (19bb03b)
* Merge pull request #220 from stritti/dependabot/bun/services/frontend/tailwindcss/vite-4.3.2 (f40c01c)

## [v0.28.2] - 2026-07-18

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* test: coverage oidc 92%, claims_validation 96%, jwt_claims 89% (6fd4a68)
* chore: release v0.28.1 (bf6ef39)
* refactor: RBAC-Guard-Konsolidierung auf require_role_in_district() (PR-4) (5d6c43e)
* chore: release v0.28.0 (2e72c48)
* Merge pull request #212 from stritti/test/coverage-verification-auth-rbac-sync (5e65fbf)
* Merge pull request #222 from stritti/dependabot/uv/services/backend/uvicorn-standard--gte-0.51.0 (e2e006a)
* build(deps): Update uvicorn[standard] requirement in /services/backend (19bb03b)
* Merge pull request #220 from stritti/dependabot/bun/services/frontend/tailwindcss/vite-4.3.2 (f40c01c)
* build(deps-dev): Bump @tailwindcss/vite in /services/frontend (778532e)
* Merge pull request #221 from stritti/dependabot/uv/services/backend/icalendar-7.2.0 (2a14ff5)

## [v0.28.1] - 2026-07-18

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* refactor: RBAC-Guard-Konsolidierung auf require_role_in_district() (PR-4) (5d6c43e)
* chore: release v0.28.0 (2e72c48)
* Merge pull request #212 from stritti/test/coverage-verification-auth-rbac-sync (5e65fbf)
* Merge pull request #222 from stritti/dependabot/uv/services/backend/uvicorn-standard--gte-0.51.0 (e2e006a)
* build(deps): Update uvicorn[standard] requirement in /services/backend (19bb03b)
* Merge pull request #220 from stritti/dependabot/bun/services/frontend/tailwindcss/vite-4.3.2 (f40c01c)
* build(deps-dev): Bump @tailwindcss/vite in /services/frontend (778532e)
* Merge pull request #221 from stritti/dependabot/uv/services/backend/icalendar-7.2.0 (2a14ff5)
* Merge pull request #219 from stritti/dependabot/uv/services/backend/setuptools-gte-83.0.0 (b402534)
* Merge pull request #217 from stritti/dependabot/bun/services/frontend/vitest-4.1.10 (10701ce)

## [v0.28.0] - 2026-07-16

### Features
* Merge pull request #210 from stritti/feat/toast-confirmdialog-consolidation (83d0a64)
* feat(frontend): Toast-Feedback & ConfirmDialog konsolidieren (PR-2) (08bcea4)
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)

### Bug Fixes
* Merge pull request #211 from stritti/fix/csrf-middleware-asgi-crash (9d69581)
* fix(security): CSRFMiddleware crasht bei jedem Request (ASGI-Signatur) (775b63f)
* fix: ConfirmDialog ignoriert loading-Prop im dangerous-Modus nicht mehr (29acd1d)
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)

### Other Changes
* Merge pull request #212 from stritti/test/coverage-verification-auth-rbac-sync (5e65fbf)
* Merge pull request #222 from stritti/dependabot/uv/services/backend/uvicorn-standard--gte-0.51.0 (e2e006a)
* build(deps): Update uvicorn[standard] requirement in /services/backend (19bb03b)
* Merge pull request #220 from stritti/dependabot/bun/services/frontend/tailwindcss/vite-4.3.2 (f40c01c)
* build(deps-dev): Bump @tailwindcss/vite in /services/frontend (778532e)
* Merge pull request #221 from stritti/dependabot/uv/services/backend/icalendar-7.2.0 (2a14ff5)
* Merge pull request #219 from stritti/dependabot/uv/services/backend/setuptools-gte-83.0.0 (b402534)
* Merge pull request #217 from stritti/dependabot/bun/services/frontend/vitest-4.1.10 (10701ce)
* Merge pull request #216 from stritti/dependabot/uv/services/backend/ruff-0.15.21 (28c886b)
* Merge pull request #215 from stritti/dependabot/bun/services/frontend/tailwindcss-4.3.2 (ed64484)

## [v0.27.4] - 2026-07-09

### Features
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)

### Bug Fixes
* Merge pull request #209 from stritti/fix/leaders-link-self-rbac-gap (8824da2)
* fix: congregation-scoped users können self-link weiter nutzen (7116acc)
* fix(security): RBAC-Guard für leaders link-self Endpoints (B-1) (9cb06f1)
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)
* fix: 0125 als e5a2-Parent statt depends_on — schließt Multiple-Head-Lücke (c6dc17a)
* fix: remove e5a2 from merge parents (already consumed by 0125 depends_on) (6d20f11)
* fix: make 0125 depend on e5a2 approval-status migration (d3555fd)

### Other Changes
* chore: release v0.27.3 (1d10135)
* chore: release v0.27.2 (8d7df18)
* Clean Code: Refactoring und DRY-Verbesserungen (#206) (aa695f9)
* Clean Code Skill hinzugefügt (9f14d85)
* Clean Code: Refactoring und DRY-Verbesserungen (d039cb9)
* chore: release v0.27.1 (e810d6e)
* test: coverage >80% mit Tests für Pydantic-Validatoren, Writer-Loop, MS-Connector, ServiceAssignment u.a. (3f030d9)
* docs: add ENUM type handling pattern to alembic skill doc (0fcb965)
* docs: add dependency ordering section to alembic skill (dd1f128)
* chore: release v0.27.0 (fad556f)

## [v0.27.3] - 2026-07-09

### Features
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)

### Bug Fixes
* Merge pull request #207 from stritti/fix/pip-audit-cve-joserfc (5e26c41)
* fix: joserfc auf 1.7.3 aktualisiert — CVE-2026-48990, CVE-2026-49852 behoben (a920f40)
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)
* fix: 0125 als e5a2-Parent statt depends_on — schließt Multiple-Head-Lücke (c6dc17a)
* fix: remove e5a2 from merge parents (already consumed by 0125 depends_on) (6d20f11)
* fix: make 0125 depend on e5a2 approval-status migration (d3555fd)
* fix: use Python AST for FK name length check (c5d090b)
* fix: resolve 5 pre-existing unit test failures (b467acc)
* fix: remove Depends() from auth params in notifications router (334f407)

### Other Changes
* chore: release v0.27.2 (8d7df18)
* Clean Code: Refactoring und DRY-Verbesserungen (#206) (aa695f9)
* Clean Code Skill hinzugefügt (9f14d85)
* Clean Code: Refactoring und DRY-Verbesserungen (d039cb9)
* chore: release v0.27.1 (e810d6e)
* test: coverage >80% mit Tests für Pydantic-Validatoren, Writer-Loop, MS-Connector, ServiceAssignment u.a. (3f030d9)
* docs: add ENUM type handling pattern to alembic skill doc (0fcb965)
* docs: add dependency ordering section to alembic skill (dd1f128)
* chore: release v0.27.0 (fad556f)
* chore: release v0.26.2 (3d4804f)

## [v0.27.2] - 2026-07-04

### Features
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)

### Bug Fixes
* fix: Unit-Tests an require_role_in_district() angepasst (8805894)
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)
* fix: 0125 als e5a2-Parent statt depends_on — schließt Multiple-Head-Lücke (c6dc17a)
* fix: remove e5a2 from merge parents (already consumed by 0125 depends_on) (6d20f11)
* fix: make 0125 depend on e5a2 approval-status migration (d3555fd)
* fix: use Python AST for FK name length check (c5d090b)
* fix: resolve 5 pre-existing unit test failures (b467acc)
* fix: remove Depends() from auth params in notifications router (334f407)
* fix: let column definitions create enum types automatically in 0012 migration (2093069)
* fix: remove tail from alembic upgrade for full log output (24095f6)

### Other Changes
* Clean Code: Refactoring und DRY-Verbesserungen (#206) (aa695f9)
* Clean Code Skill hinzugefügt (9f14d85)
* Clean Code: Refactoring und DRY-Verbesserungen (d039cb9)
* chore: release v0.27.1 (e810d6e)
* test: coverage >80% mit Tests für Pydantic-Validatoren, Writer-Loop, MS-Connector, ServiceAssignment u.a. (3f030d9)
* docs: add ENUM type handling pattern to alembic skill doc (0fcb965)
* docs: add dependency ordering section to alembic skill (dd1f128)
* chore: release v0.27.0 (fad556f)
* chore: release v0.26.2 (3d4804f)
* chore: release v0.26.1 (402e69e)

## [v0.27.1] - 2026-07-04

### Features
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)

### Bug Fixes
* fix: resolve alembic multi-head and FK name length issues (#202) (4619e48)
* fix: add district role checks to notification endpoints (P1) (#191) (25bc47e)
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)

### Other Changes
* chore: release v0.27.0 (fad556f)
* chore: release v0.26.2 (3d4804f)
* chore: release v0.26.1 (402e69e)
* M2 — Notification-System, PlanningSeries Auto-Gen, Matrix-Deviation, Auto-Matching (#189) (e707d5d)
* chore: release v0.26.0 (ded67c9)
* chore: release v0.25.0 (5adc99a)
* chore: release v0.24.0 (1f56d93)
* chore: release v0.23.0 (56bb2ae)
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)

## [v0.27.0] - 2026-06-28

### Features
* feat(m3): remove legacy Event model — EventInstance + ExternalEventLink + Sync Härtung (#190) (e99a840)
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)

### Bug Fixes
* fix: add district role checks to notification endpoints (P1) (#191) (25bc47e)
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)

### Other Changes
* chore: release v0.26.2 (3d4804f)
* chore: release v0.26.1 (402e69e)
* M2 — Notification-System, PlanningSeries Auto-Gen, Matrix-Deviation, Auto-Matching (#189) (e707d5d)
* chore: release v0.26.0 (ded67c9)
* chore: release v0.25.0 (5adc99a)
* chore: release v0.24.0 (1f56d93)
* chore: release v0.23.0 (56bb2ae)
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)

## [v0.26.2] - 2026-06-26

### Features
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)

### Bug Fixes
* fix: add district role checks to notification endpoints (P1) (#191) (25bc47e)
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)

### Other Changes
* chore: release v0.26.1 (402e69e)
* M2 — Notification-System, PlanningSeries Auto-Gen, Matrix-Deviation, Auto-Matching (#189) (e707d5d)
* chore: release v0.26.0 (ded67c9)
* chore: release v0.25.0 (5adc99a)
* chore: release v0.24.0 (1f56d93)
* chore: release v0.23.0 (56bb2ae)
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)
* chore: release v0.21.0 (624e522)

## [v0.26.1] - 2026-06-25

### Features
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)

### Bug Fixes
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)
* fix: 4 review issues — CodeQL empty-except, JWT sub extraction, Redis member nonce, count <= limit (33045cc)

### Other Changes
* M2 — Notification-System, PlanningSeries Auto-Gen, Matrix-Deviation, Auto-Matching (#189) (e707d5d)
* chore: release v0.26.0 (ded67c9)
* chore: release v0.25.0 (5adc99a)
* chore: release v0.24.0 (1f56d93)
* chore: release v0.23.0 (56bb2ae)
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)
* chore: release v0.21.0 (624e522)
* Merge pull request #166 from stritti/vibe/openspec-gap-analysis-71c667 (b081d2c)

## [v0.26.0] - 2026-06-25

### Features
* feat(matrix): complete M1 frontend integration with deviation display (#188) (75a13f8)
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)

### Bug Fixes
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)
* fix: 4 review issues — CodeQL empty-except, JWT sub extraction, Redis member nonce, count <= limit (33045cc)

### Other Changes
* chore: release v0.25.0 (5adc99a)
* chore: release v0.24.0 (1f56d93)
* chore: release v0.23.0 (56bb2ae)
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)
* chore: release v0.21.0 (624e522)
* Merge pull request #166 from stritti/vibe/openspec-gap-analysis-71c667 (b081d2c)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (84b257b)
* docs: add OpenSpec gap analysis with prioritized table (1d112d6)

## [v0.25.0] - 2026-06-24

### Features
* feat: tenant isolation (SEC-020, SEC-021) (e197af9)
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)

### Bug Fixes
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)
* fix: 4 review issues — CodeQL empty-except, JWT sub extraction, Redis member nonce, count <= limit (33045cc)

### Other Changes
* chore: release v0.24.0 (1f56d93)
* chore: release v0.23.0 (56bb2ae)
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)
* chore: release v0.21.0 (624e522)
* Merge pull request #166 from stritti/vibe/openspec-gap-analysis-71c667 (b081d2c)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (84b257b)
* docs: add OpenSpec gap analysis with prioritized table (1d112d6)
* chore: release v0.20.0 (884b919)

## [v0.24.0] - 2026-06-24

### Features
* feat(matrix): implement PlanningSeries slot generation and deviation display (M1) (#187) (3eb157f)
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement rate limiting (SEC-016) (dce5ec9)

### Bug Fixes
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)
* fix: 4 review issues — CodeQL empty-except, JWT sub extraction, Redis member nonce, count <= limit (33045cc)

### Other Changes
* chore: release v0.23.0 (56bb2ae)
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)
* chore: release v0.21.0 (624e522)
* Merge pull request #166 from stritti/vibe/openspec-gap-analysis-71c667 (b081d2c)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (84b257b)
* docs: add OpenSpec gap analysis with prioritized table (1d112d6)
* chore: release v0.20.0 (884b919)
* chore: release v0.19.0 (06ee992)

## [v0.23.0] - 2026-06-22

### Features
* feat(security): implement audit logging (SEC-009) (753a502)
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement rate limiting (SEC-016) (dce5ec9)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)

### Bug Fixes
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)
* fix: 4 review issues — CodeQL empty-except, JWT sub extraction, Redis member nonce, count <= limit (33045cc)

### Other Changes
* chore: release v0.22.0 (c6a5d30)
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)
* chore: release v0.21.0 (624e522)
* Merge pull request #166 from stritti/vibe/openspec-gap-analysis-71c667 (b081d2c)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (84b257b)
* docs: add OpenSpec gap analysis with prioritized table (1d112d6)
* chore: release v0.20.0 (884b919)
* chore: release v0.19.0 (06ee992)
* chore: release v0.18.0 (eea4ae3)

## [v0.22.0] - 2026-06-21

### Features
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement rate limiting (SEC-016) (dce5ec9)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)
* feat: add sync status card component and calendar integrations store (da2bb9f)

### Bug Fixes
* Fix MegaLinter issues: add language specifiers to code blocks, fix trailing spaces, fix table columns, ensure files end with newline (e0a544e)
* fix: remove undefined leader_ids variable from matrix view (7c5e5ca)
* fix: align test files with refactored matrix implementation (c814262)
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: restore leader preload for name resolution; fallback event_id for slot-only cells (ce64617)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: chain migration from current head e4b2a9d7f110; preserve slot-only dates (4d33a6e)
* fix: 4 review issues — CodeQL empty-except, JWT sub extraction, Redis member nonce, count <= limit (33045cc)

### Other Changes
* Merge pull request #148 from stritti/copilot/implement-planningslot-planningseries (837697e)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (fe0bf8f)
* chore: release v0.21.0 (624e522)
* Merge pull request #166 from stritti/vibe/openspec-gap-analysis-71c667 (b081d2c)
* Merge remote-tracking branch 'origin/main' into copilot/implement-planningslot-planningseries (84b257b)
* docs: add OpenSpec gap analysis with prioritized table (1d112d6)
* chore: release v0.20.0 (884b919)
* chore: release v0.19.0 (06ee992)
* chore: release v0.18.0 (eea4ae3)
* chore: release v0.17.0 (769c3e8)

## [v0.21.0] - 2026-06-20

### Features
* Merge pull request #172 from stritti/feature/security-rate-limiting-sec-016 (dbd4806)
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement rate limiting (SEC-016) (dce5ec9)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)
* feat: add sync status card component and calendar integrations store (da2bb9f)

### Bug Fixes
* fix: correct RBAC gap classification per review feedback (2748d25)
* fix: remove unverified JWT extraction from rate-limit keys; use Docker Redis URL (e79749e)
* fix: update uv.lock, enforce burst limit, fix denial test (9bbb0bf)
* fix: add explanatory comment to CodeQL empty except (013fda3)
* fix: 4 review issues — CodeQL empty-except, JWT sub extraction, Redis member nonce, count <= limit (33045cc)
* fix: address all review comments on rate-limiting PR (3ebfe61)
* fix: resolve merge conflicts between rate-limit, csrf middleware (d47cfef)
* Fix MegaLinter markdown issues in rate limiting documentation (d16acc2)
* Add missing redis_url config and fix rate limit comparison (1e03f21)
* Fix duplicate starlette dependency and update requests version (e376147)

### Other Changes
* Merge pull request #166 from stritti/vibe/openspec-gap-analysis-71c667 (b081d2c)
* docs: add OpenSpec gap analysis with prioritized table (1d112d6)
* chore: release v0.20.0 (884b919)
* chore: release v0.19.0 (06ee992)
* chore: release v0.18.0 (eea4ae3)
* chore: release v0.17.0 (769c3e8)
* chore: release v0.16.0 (2c8b5ec)
* chore: release v0.15.0 (5640fc2)
* Merge pull request #181 from stritti/dependabot/uv/services/backend/fastapi-0.138.0 (9678d97)
* Merge pull request #180 from stritti/dependabot/uv/services/backend/pytest-9.1.1 (bc754c6)

## [v0.20.0] - 2026-06-20

### Features
* Merge pull request #186 from stritti/feat/sync-status-card (3a0a7ae)
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)
* feat: add sync status card component and calendar integrations store (da2bb9f)
* feat: add toast notification system and confirm dialog component (a300ac5)
* feat: add database health check to /api/health endpoint (52df2a9)

### Bug Fixes
* Fix duplicate starlette dependency and update requests version (e376147)
* Fix frontend tests: replace @vueuse/integrations with native cookie handling (cc29b50)
* Fix frontend tests: add js-cookie dependency and mock useCSRF in tests (317b9aa)
* Fix MegaLinter markdown issues in CSRF documentation (4a9088b)
* Fix CSRF token parsing bug for session-bound tokens (c445d9c)
* fix: health endpoint always returns ok status, update test (481856f)
* chore: update pydantic-settings to 2.14.2 to fix security vulnerability GHSA-4xgf-cpjx-pc3j (59c326a)
* fix: set event_id to slot.id for frontend compatibility (7a7ffbb)
* fix: add pytest import to feiertage_service tests (a37491e)
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)

### Other Changes
* chore: release v0.19.0 (06ee992)
* chore: release v0.18.0 (eea4ae3)
* chore: release v0.17.0 (769c3e8)
* chore: release v0.16.0 (2c8b5ec)
* chore: release v0.15.0 (5640fc2)
* Merge pull request #181 from stritti/dependabot/uv/services/backend/fastapi-0.138.0 (9678d97)
* Merge pull request #180 from stritti/dependabot/uv/services/backend/pytest-9.1.1 (bc754c6)
* Merge pull request #179 from stritti/dependabot/bun/services/frontend/happy-dom-20.10.6 (f582106)
* Merge pull request #178 from stritti/dependabot/uv/services/backend/ruff-0.15.18 (83ba7ce)
* Merge pull request #177 from stritti/dependabot/github_actions/actions/upload-artifact-7 (ee63451)

## [v0.19.0] - 2026-06-20

### Features
* Merge pull request #185 from stritti/feat/toast-confirm-dialogs (8a50676)
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)
* feat: add toast notification system and confirm dialog component (a300ac5)
* feat: add database health check to /api/health endpoint (52df2a9)
* feat: add database migration for PlanningSlot and Invitation new fields (c5b4beb)
* feat: migrate matrix rendering to use only PlanningSlot/EventInstance (Task 1.1) (52d74f1)

### Bug Fixes
* Fix duplicate starlette dependency and update requests version (e376147)
* Fix frontend tests: replace @vueuse/integrations with native cookie handling (cc29b50)
* Fix frontend tests: add js-cookie dependency and mock useCSRF in tests (317b9aa)
* Fix MegaLinter markdown issues in CSRF documentation (4a9088b)
* Fix CSRF token parsing bug for session-bound tokens (c445d9c)
* fix: health endpoint always returns ok status, update test (481856f)
* chore: update pydantic-settings to 2.14.2 to fix security vulnerability GHSA-4xgf-cpjx-pc3j (59c326a)
* fix: set event_id to slot.id for frontend compatibility (7a7ffbb)
* fix: add pytest import to feiertage_service tests (a37491e)
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)

### Other Changes
* chore: release v0.18.0 (eea4ae3)
* chore: release v0.17.0 (769c3e8)
* chore: release v0.16.0 (2c8b5ec)
* chore: release v0.15.0 (5640fc2)
* Merge pull request #181 from stritti/dependabot/uv/services/backend/fastapi-0.138.0 (9678d97)
* Merge pull request #180 from stritti/dependabot/uv/services/backend/pytest-9.1.1 (bc754c6)
* Merge pull request #179 from stritti/dependabot/bun/services/frontend/happy-dom-20.10.6 (f582106)
* Merge pull request #178 from stritti/dependabot/uv/services/backend/ruff-0.15.18 (83ba7ce)
* Merge pull request #177 from stritti/dependabot/github_actions/actions/upload-artifact-7 (ee63451)
* chore: release v0.14.4 (2135e23)

## [v0.18.0] - 2026-06-20

### Features
* Merge pull request #184 from stritti/feat/health-check-endpoint (9a5df96)
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)
* feat: add database health check to /api/health endpoint (52df2a9)
* feat: add database migration for PlanningSlot and Invitation new fields (c5b4beb)
* feat: migrate matrix rendering to use only PlanningSlot/EventInstance (Task 1.1) (52d74f1)
* feat: add missing fields to PlanningSlot and Invitation models for matrix migration (c8441dd)
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)

### Bug Fixes
* Fix duplicate starlette dependency and update requests version (e376147)
* Fix frontend tests: replace @vueuse/integrations with native cookie handling (cc29b50)
* Fix frontend tests: add js-cookie dependency and mock useCSRF in tests (317b9aa)
* Fix MegaLinter markdown issues in CSRF documentation (4a9088b)
* Fix CSRF token parsing bug for session-bound tokens (c445d9c)
* fix: health endpoint always returns ok status, update test (481856f)
* chore: update pydantic-settings to 2.14.2 to fix security vulnerability GHSA-4xgf-cpjx-pc3j (59c326a)
* fix: set event_id to slot.id for frontend compatibility (7a7ffbb)
* fix: add pytest import to feiertage_service tests (a37491e)
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)

### Other Changes
* chore: release v0.17.0 (769c3e8)
* chore: release v0.16.0 (2c8b5ec)
* chore: release v0.15.0 (5640fc2)
* Merge pull request #181 from stritti/dependabot/uv/services/backend/fastapi-0.138.0 (9678d97)
* Merge pull request #180 from stritti/dependabot/uv/services/backend/pytest-9.1.1 (bc754c6)
* Merge pull request #179 from stritti/dependabot/bun/services/frontend/happy-dom-20.10.6 (f582106)
* Merge pull request #178 from stritti/dependabot/uv/services/backend/ruff-0.15.18 (83ba7ce)
* Merge pull request #177 from stritti/dependabot/github_actions/actions/upload-artifact-7 (ee63451)
* chore: release v0.14.4 (2135e23)
* Merge pull request #175 from stritti/dependabot/github_actions/actions/checkout-7 (ab23b8d)

## [v0.17.0] - 2026-06-20

### Features
* Merge pull request #174 from stritti/feature/matrix-rendering-migration-1-1 (55355e8)
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)
* feat: add database migration for PlanningSlot and Invitation new fields (c5b4beb)
* feat: migrate matrix rendering to use only PlanningSlot/EventInstance (Task 1.1) (52d74f1)
* feat: add missing fields to PlanningSlot and Invitation models for matrix migration (c8441dd)
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)

### Bug Fixes
* Fix duplicate starlette dependency and update requests version (e376147)
* Fix frontend tests: replace @vueuse/integrations with native cookie handling (cc29b50)
* Fix frontend tests: add js-cookie dependency and mock useCSRF in tests (317b9aa)
* Fix MegaLinter markdown issues in CSRF documentation (4a9088b)
* Fix CSRF token parsing bug for session-bound tokens (c445d9c)
* chore: update pydantic-settings to 2.14.2 to fix security vulnerability GHSA-4xgf-cpjx-pc3j (59c326a)
* fix: set event_id to slot.id for frontend compatibility (7a7ffbb)
* fix: add pytest import to feiertage_service tests (a37491e)
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)

### Other Changes
* chore: release v0.16.0 (2c8b5ec)
* chore: release v0.15.0 (5640fc2)
* Merge pull request #181 from stritti/dependabot/uv/services/backend/fastapi-0.138.0 (9678d97)
* Merge pull request #180 from stritti/dependabot/uv/services/backend/pytest-9.1.1 (bc754c6)
* Merge pull request #179 from stritti/dependabot/bun/services/frontend/happy-dom-20.10.6 (f582106)
* Merge pull request #178 from stritti/dependabot/uv/services/backend/ruff-0.15.18 (83ba7ce)
* Merge pull request #177 from stritti/dependabot/github_actions/actions/upload-artifact-7 (ee63451)
* chore: release v0.14.4 (2135e23)
* Merge pull request #175 from stritti/dependabot/github_actions/actions/checkout-7 (ab23b8d)
* chore: release v0.14.3 (ea78759)

## [v0.16.0] - 2026-06-20

### Features
* Merge pull request #169 from stritti/feature/security-csrf-protection-sec-004 (55fb297)
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* feat(security): implement CSRF protection (SEC-004) (36a14c8)
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)

### Bug Fixes
* Fix duplicate starlette dependency and update requests version (e376147)
* Fix frontend tests: replace @vueuse/integrations with native cookie handling (cc29b50)
* Fix frontend tests: add js-cookie dependency and mock useCSRF in tests (317b9aa)
* Fix MegaLinter markdown issues in CSRF documentation (4a9088b)
* Fix CSRF token parsing bug for session-bound tokens (c445d9c)
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)

### Other Changes
* chore: release v0.15.0 (5640fc2)
* Merge pull request #181 from stritti/dependabot/uv/services/backend/fastapi-0.138.0 (9678d97)
* Merge pull request #180 from stritti/dependabot/uv/services/backend/pytest-9.1.1 (bc754c6)
* Merge pull request #179 from stritti/dependabot/bun/services/frontend/happy-dom-20.10.6 (f582106)
* Merge pull request #178 from stritti/dependabot/uv/services/backend/ruff-0.15.18 (83ba7ce)
* Merge pull request #177 from stritti/dependabot/github_actions/actions/upload-artifact-7 (ee63451)
* chore: release v0.14.4 (2135e23)
* Merge pull request #175 from stritti/dependabot/github_actions/actions/checkout-7 (ab23b8d)
* chore: release v0.14.3 (ea78759)
* Merge pull request #176 from stritti/dependabot/github_actions/astral-sh/setup-uv-7 (89ac858)

## [v0.15.0] - 2026-06-20

### Features
* Merge pull request #154 from stritti/feat/p0-blitzer-production-readiness (8220231)
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat: P0-Blitzer production readiness — production guard, permission audit, cross-tenant isolation (13eb0bd)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)

### Bug Fixes
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #161 from stritti/copilot/fix-review-issues (3d3451a)
* fix: address remaining Codex P1/P2 review findings (d533906)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)

### Other Changes
* Merge pull request #181 from stritti/dependabot/uv/services/backend/fastapi-0.138.0 (9678d97)
* Merge pull request #180 from stritti/dependabot/uv/services/backend/pytest-9.1.1 (bc754c6)
* Merge pull request #179 from stritti/dependabot/bun/services/frontend/happy-dom-20.10.6 (f582106)
* Merge pull request #178 from stritti/dependabot/uv/services/backend/ruff-0.15.18 (83ba7ce)
* Merge pull request #177 from stritti/dependabot/github_actions/actions/upload-artifact-7 (ee63451)
* chore: release v0.14.4 (2135e23)
* Merge pull request #175 from stritti/dependabot/github_actions/actions/checkout-7 (ab23b8d)
* chore: release v0.14.3 (ea78759)
* Merge pull request #176 from stritti/dependabot/github_actions/astral-sh/setup-uv-7 (89ac858)
* chore: release v0.14.2 (aa01d67)

## [v0.14.4] - 2026-06-20

### Features
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)

### Bug Fixes
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)

### Other Changes
* Merge pull request #175 from stritti/dependabot/github_actions/actions/checkout-7 (ab23b8d)
* chore: release v0.14.3 (ea78759)
* Merge pull request #176 from stritti/dependabot/github_actions/astral-sh/setup-uv-7 (89ac858)
* chore: release v0.14.2 (aa01d67)
* Merge pull request #182 from stritti/dependabot/uv/services/backend/sqlalchemy-asyncio--gte-2.0.51 (69100c0)
* chore: release v0.14.1 (9e22bd3)
* Merge pull request #183 from stritti/dependabot/uv/services/backend/pydantic-settings-2.14.2 (5d5dddf)
* build(deps): Bump pydantic-settings in /services/backend (c7f4f16)
* build(deps): Update sqlalchemy[asyncio] requirement in /services/backend (a588c47)
* build(deps): Bump astral-sh/setup-uv from 5 to 7 (747b020)

## [v0.14.3] - 2026-06-20

### Features
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)

### Bug Fixes
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)

### Other Changes
* Merge pull request #176 from stritti/dependabot/github_actions/astral-sh/setup-uv-7 (89ac858)
* chore: release v0.14.2 (aa01d67)
* Merge pull request #182 from stritti/dependabot/uv/services/backend/sqlalchemy-asyncio--gte-2.0.51 (69100c0)
* chore: release v0.14.1 (9e22bd3)
* Merge pull request #183 from stritti/dependabot/uv/services/backend/pydantic-settings-2.14.2 (5d5dddf)
* build(deps): Bump pydantic-settings in /services/backend (c7f4f16)
* build(deps): Update sqlalchemy[asyncio] requirement in /services/backend (a588c47)
* build(deps): Bump astral-sh/setup-uv from 5 to 7 (747b020)
* chore: release v0.14.0 (aaf93f5)
* chore: release v0.13.0 (f724043)

## [v0.14.2] - 2026-06-20

### Features
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)

### Bug Fixes
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)

### Other Changes
* Merge pull request #182 from stritti/dependabot/uv/services/backend/sqlalchemy-asyncio--gte-2.0.51 (69100c0)
* chore: release v0.14.1 (9e22bd3)
* Merge pull request #183 from stritti/dependabot/uv/services/backend/pydantic-settings-2.14.2 (5d5dddf)
* build(deps): Bump pydantic-settings in /services/backend (c7f4f16)
* build(deps): Update sqlalchemy[asyncio] requirement in /services/backend (a588c47)
* chore: release v0.14.0 (aaf93f5)
* chore: release v0.13.0 (f724043)
* Merge pull request #167 from stritti/vibe/security-analysis-5ad88e (cb306cf)
* chore: release v0.12.6 (e7bcebf)
* Merge pull request #168 from stritti/vibe/openspec-gap-analysis-refined-71c667 (0731ee9)

## [v0.14.1] - 2026-06-20

### Features
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)

### Bug Fixes
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)

### Other Changes
* Merge pull request #183 from stritti/dependabot/uv/services/backend/pydantic-settings-2.14.2 (5d5dddf)
* build(deps): Bump pydantic-settings in /services/backend (c7f4f16)
* chore: release v0.14.0 (aaf93f5)
* chore: release v0.13.0 (f724043)
* Merge pull request #167 from stritti/vibe/security-analysis-5ad88e (cb306cf)
* chore: release v0.12.6 (e7bcebf)
* Merge pull request #168 from stritti/vibe/openspec-gap-analysis-refined-71c667 (0731ee9)
* docs: update OpenSpec specs and add implementation tasks (5ceb5b4)
* docs: add refined OpenSpec gap analysis v2.1 with domain expert confirmations (de6bbc7)
* chore: release v0.12.5 (a868a32)

## [v0.14.0] - 2026-06-19

### Features
* Merge pull request #170 from stritti/feature/rbac-completion-1-4 (4ac8a98)
* feat: add RBAC guards to auth.py and system.py routers (Task 1.4) (9e677d2)
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)

### Bug Fixes
* fix: adjust RBAC guard for /access endpoint to allow PENDING_APPROVAL users (df3d466)
* fix: rename status variable to avoid shadowing fastapi.status import (9250f5d)
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)

### Other Changes
* chore: release v0.13.0 (f724043)
* Merge pull request #167 from stritti/vibe/security-analysis-5ad88e (cb306cf)
* chore: release v0.12.6 (e7bcebf)
* Merge pull request #168 from stritti/vibe/openspec-gap-analysis-refined-71c667 (0731ee9)
* docs: update OpenSpec specs and add implementation tasks (5ceb5b4)
* docs: add refined OpenSpec gap analysis v2.1 with domain expert confirmations (de6bbc7)
* chore: release v0.12.5 (a868a32)
* chore: activate Mistral Vibe Code for OpenSpec (aa5ce32)
* chore: release v0.12.4 (dcf9e8f)
* Merge pull request #140 from stritti/dependabot/uv/services/backend/ruff-0.15.16 (35f8618)

## [v0.13.0] - 2026-06-19

### Features
* feat: OpenSpec Spezifikationen für Security Issues (20f5b2e)
* feat: umfassende Security-Analyse und Dokumentationserweiterungen (18c36bf)
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)

### Bug Fixes
* Fix markdownlint issues: add language specifiers to code blocks, wrap bare URLs, fix trailing spaces and newlines (052f542)
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)

### Other Changes
* Merge pull request #167 from stritti/vibe/security-analysis-5ad88e (cb306cf)
* chore: release v0.12.6 (e7bcebf)
* Merge pull request #168 from stritti/vibe/openspec-gap-analysis-refined-71c667 (0731ee9)
* docs: update OpenSpec specs and add implementation tasks (5ceb5b4)
* docs: add refined OpenSpec gap analysis v2.1 with domain expert confirmations (de6bbc7)
* chore: release v0.12.5 (a868a32)
* chore: activate Mistral Vibe Code for OpenSpec (aa5ce32)
* chore: release v0.12.4 (dcf9e8f)
* Merge pull request #140 from stritti/dependabot/uv/services/backend/ruff-0.15.16 (35f8618)
* chore: release v0.12.3 (b96c3f9)

## [v0.12.6] - 2026-06-19

### Features
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)

### Bug Fixes
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)
* Merge pull request #156 from stritti/copilot/fix-reference-issue (b0be84b)

### Other Changes
* Merge pull request #168 from stritti/vibe/openspec-gap-analysis-refined-71c667 (0731ee9)
* docs: update OpenSpec specs and add implementation tasks (5ceb5b4)
* docs: add refined OpenSpec gap analysis v2.1 with domain expert confirmations (de6bbc7)
* chore: release v0.12.5 (a868a32)
* chore: activate Mistral Vibe Code for OpenSpec (aa5ce32)
* chore: release v0.12.4 (dcf9e8f)
* Merge pull request #140 from stritti/dependabot/uv/services/backend/ruff-0.15.16 (35f8618)
* chore: release v0.12.3 (b96c3f9)
* Merge pull request #165 from stritti/chore/megalinter-v9.5.0-config (a4e90a3)
* chore: configure MegaLinter v9.5.0 settings (1173a56)

## [v0.12.5] - 2026-06-19

### Features
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)

### Bug Fixes
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)
* Merge pull request #156 from stritti/copilot/fix-reference-issue (b0be84b)

### Other Changes
* chore: activate Mistral Vibe Code for OpenSpec (aa5ce32)
* chore: release v0.12.4 (dcf9e8f)
* Merge pull request #140 from stritti/dependabot/uv/services/backend/ruff-0.15.16 (35f8618)
* chore: release v0.12.3 (b96c3f9)
* Merge pull request #165 from stritti/chore/megalinter-v9.5.0-config (a4e90a3)
* chore: configure MegaLinter v9.5.0 settings (1173a56)
* build(deps-dev): Bump ruff from 0.15.14 to 0.15.17 in /services/backend (13e0923)
* chore: release v0.12.2 (cabe4aa)
* Merge pull request #141 from stritti/dependabot/bun/services/frontend/vitest-4.1.8 (2547d6d)
* chore: release v0.12.1 (80fa5a8)

## [v0.12.4] - 2026-06-18

### Features
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)

### Bug Fixes
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)
* Merge pull request #156 from stritti/copilot/fix-reference-issue (b0be84b)

### Other Changes
* Merge pull request #140 from stritti/dependabot/uv/services/backend/ruff-0.15.16 (35f8618)
* chore: release v0.12.3 (b96c3f9)
* Merge pull request #165 from stritti/chore/megalinter-v9.5.0-config (a4e90a3)
* chore: configure MegaLinter v9.5.0 settings (1173a56)
* build(deps-dev): Bump ruff from 0.15.14 to 0.15.17 in /services/backend (13e0923)
* chore: release v0.12.2 (cabe4aa)
* Merge pull request #141 from stritti/dependabot/bun/services/frontend/vitest-4.1.8 (2547d6d)
* chore: release v0.12.1 (80fa5a8)
* Validate PR 141 merge update (2c4149a)
* Resolve PR 141 merge conflict (90c731f)

## [v0.12.3] - 2026-06-18

### Features
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)

### Bug Fixes
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)
* Merge pull request #156 from stritti/copilot/fix-reference-issue (b0be84b)

### Other Changes
* Merge pull request #165 from stritti/chore/megalinter-v9.5.0-config (a4e90a3)
* chore: configure MegaLinter v9.5.0 settings (1173a56)
* chore: release v0.12.2 (cabe4aa)
* Merge pull request #141 from stritti/dependabot/bun/services/frontend/vitest-4.1.8 (2547d6d)
* chore: release v0.12.1 (80fa5a8)
* Validate PR 141 merge update (2c4149a)
* Resolve PR 141 merge conflict (90c731f)
* chore: release v0.12.0 (efa7b06)
* test: verify matrix updates after assignment (2aa4c23)
* test: remove tracked Playwright artifact (d6487e3)

## [v0.12.2] - 2026-06-17

### Features
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)

### Bug Fixes
* Merge pull request #163 from stritti/copilot/fix-merge-konflikte-and-action-errors (07430ad)
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Plan PR 141 merge fix (d520d6c)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)
* Merge pull request #156 from stritti/copilot/fix-reference-issue (b0be84b)

### Other Changes
* Merge pull request #141 from stritti/dependabot/bun/services/frontend/vitest-4.1.8 (2547d6d)
* chore: release v0.12.1 (80fa5a8)
* Validate PR 141 merge update (2c4149a)
* Resolve PR 141 merge conflict (90c731f)
* chore: release v0.12.0 (efa7b06)
* test: verify matrix updates after assignment (2aa4c23)
* test: remove tracked Playwright artifact (d6487e3)
* test: stabilize frontend e2e assertions (c855e4a)
* test: stabilize failing e2e specs (e19c031)
* build(deps-dev): Bump vitest from 4.1.5 to 4.1.9 in /services/frontend (cb7a31c)

## [v0.12.1] - 2026-06-17

### Features
* Merge pull request #162 from stritti/feat/e2e-and-coverage (3c969dc)
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)

### Bug Fixes
* fix(e2e): add auth/calendar/component mocks and fix DistrictsAdminView error handling (344d745)
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)
* fix: e2e test failures - missing API mocks, wrong selectors, OIDC flow (25faafd)
* fix: vite preview port mismatch in Playwright webServer (92a6062)
* fix: ruff lint errors and formatting across backend (8831ada)

### Other Changes
* chore: release v0.12.0 (efa7b06)
* test: verify matrix updates after assignment (2aa4c23)
* test: remove tracked Playwright artifact (d6487e3)
* test: stabilize frontend e2e assertions (c855e4a)
* test: stabilize failing e2e specs (e19c031)
* Merge pull request #143 from stritti/dependabot/uv/services/backend/icalendar-7.1.2 (0679456)
* Merge pull request #142 from stritti/dependabot/bun/services/frontend/vue/test-utils-2.4.11 (58dc6dd)
* Merge pull request #144 from stritti/dependabot/bun/services/frontend/vue-router-5.1.0 (10cdf21)
* Merge pull request #145 from stritti/dependabot/uv/services/backend/pydantic-settings-2.14.1 (9802108)
* Merge pull request #146 from stritti/dependabot/uv/services/backend/uvicorn-standard--gte-0.49.0 (8e6c224)

## [v0.12.0] - 2026-06-16

### Features
* Merge pull request #153 from stritti/feat/e2e-and-coverage (3badc13)
* Merge branch 'main' into feat/e2e-and-coverage (23c5702)
* feat(tests): add e2e tests and improve backend coverage to 82% (dda308e)
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)
* feat: proxy OIDC token exchange through backend (76590c3)

### Bug Fixes
* Merge pull request #160 from stritti/copilot/fix-issues (64932ff)
* fix(e2e): block service worker in Playwright to prevent route mock bypass (17e8bd1)
* Merge pull request #159 from stritti/copilot/fix-action-run-error (949924a)
* test: fix matrix e2e syntax (561e68a)
* Merge pull request #157 from stritti/copilot/fix-correct-issue-for-reference (f3380c8)
* fix: correct Playwright route handler ordering — catch-all first, specific mocks after (55e05be)
* fix: e2e test failures - missing API mocks, wrong selectors, OIDC flow (25faafd)
* fix: vite preview port mismatch in Playwright webServer (92a6062)
* fix: ruff lint errors and formatting across backend (8831ada)
* fix: post coverage report as PR comment with threshold enforcement (c5d563a)

### Other Changes
* test: verify matrix updates after assignment (2aa4c23)
* test: remove tracked Playwright artifact (d6487e3)
* test: stabilize frontend e2e assertions (c855e4a)
* test: stabilize failing e2e specs (e19c031)
* Merge pull request #143 from stritti/dependabot/uv/services/backend/icalendar-7.1.2 (0679456)
* Merge pull request #142 from stritti/dependabot/bun/services/frontend/vue/test-utils-2.4.11 (58dc6dd)
* Merge pull request #144 from stritti/dependabot/bun/services/frontend/vue-router-5.1.0 (10cdf21)
* Merge pull request #145 from stritti/dependabot/uv/services/backend/pydantic-settings-2.14.1 (9802108)
* Merge pull request #146 from stritti/dependabot/uv/services/backend/uvicorn-standard--gte-0.49.0 (8e6c224)
* Merge pull request #147 from stritti/dependabot/uv/services/backend/pytest-asyncio-1.4.0 (57baf3d)

## [v0.11.0] - 2026-06-15

### Features
* feat: add pr-review skill for structured review comment handling (ec499a7)
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)
* feat: proxy OIDC token exchange through backend (76590c3)
* feat: proxy OIDC discovery through backend (no build-time env vars) (03cebe9)
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)

### Bug Fixes
* fix: remove duplicated public/manifest.json, let VitePWA inject manifest (a320106)
* fix: make .page-title responsive, use it in MatrixView (d3191f3)
* fix: remove unused closeMenuOnNavOpen, close menu on hamburger click (74e654c)
* fix: restore w-full text-sm on LeadersAdminView tables (54e9c98)
* fix: restore w-full text-sm on EventListView table (52f6ef9)
* fix: use function matcher for Workbox runtimeCaching urlPattern (cf02323)
* fix: review findings for approval_status PR (b4706fa)
* fix(build): suppress TS 7.0 baseUrl deprecation warning in tsconfig (6efbf45)
* fix(build): add @ alias to tsconfig paths and fix vite alias path for Docker (989fe59)
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)

### Other Changes
* chore: release v0.10.0 (f4cdf03)
* chore: release v0.9.0 (bdee59d)
* chore: release v0.8.0 (57ae834)
* chore: release v0.7.0 (18c3ec4)
* chore: release v0.6.2 (84f061d)
* chore: release v0.6.1 (0ec4662)
* chore: release v0.6.0 (ec47081)
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)

## [v0.10.0] - 2026-06-15

### Features
* Merge pull request #152 from stritti/feat/responsive-pwa (e7c4c2c)
* feat: responsive UI + PWA support (d5f0bad)
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)
* feat: proxy OIDC token exchange through backend (76590c3)
* feat: proxy OIDC discovery through backend (no build-time env vars) (03cebe9)
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)

### Bug Fixes
* fix: remove duplicated public/manifest.json, let VitePWA inject manifest (a320106)
* fix: make .page-title responsive, use it in MatrixView (d3191f3)
* fix: remove unused closeMenuOnNavOpen, close menu on hamburger click (74e654c)
* fix: restore w-full text-sm on LeadersAdminView tables (54e9c98)
* fix: restore w-full text-sm on EventListView table (52f6ef9)
* fix: use function matcher for Workbox runtimeCaching urlPattern (cf02323)
* fix: review findings for approval_status PR (b4706fa)
* fix(build): suppress TS 7.0 baseUrl deprecation warning in tsconfig (6efbf45)
* fix(build): add @ alias to tsconfig paths and fix vite alias path for Docker (989fe59)
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)

### Other Changes
* chore: release v0.9.0 (bdee59d)
* chore: release v0.8.0 (57ae834)
* chore: release v0.7.0 (18c3ec4)
* chore: release v0.6.2 (84f061d)
* chore: release v0.6.1 (0ec4662)
* chore: release v0.6.0 (ec47081)
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)

## [v0.9.0] - 2026-06-12

### Features
* Merge pull request #150 from stritti/feat/approval-status (ee43e4e)
* feat: complete approval_status UI and tests (d83782c)
* feat: add approval_status (PLANNED/CONFIRMED) orthogonal to EventStatus (37f13dc)
* feat: proxy OIDC token exchange through backend (76590c3)
* feat: proxy OIDC discovery through backend (no build-time env vars) (03cebe9)
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)

### Bug Fixes
* fix: review findings for approval_status PR (b4706fa)
* fix(build): suppress TS 7.0 baseUrl deprecation warning in tsconfig (6efbf45)
* fix(build): add @ alias to tsconfig paths and fix vite alias path for Docker (989fe59)
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)

### Other Changes
* chore: release v0.8.0 (57ae834)
* chore: release v0.7.0 (18c3ec4)
* chore: release v0.6.2 (84f061d)
* chore: release v0.6.1 (0ec4662)
* chore: release v0.6.0 (ec47081)
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)

## [v0.8.0] - 2026-06-10

### Features
* feat: proxy OIDC token exchange through backend (76590c3)
* feat: proxy OIDC discovery through backend (no build-time env vars) (03cebe9)
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)

### Bug Fixes
* fix(build): suppress TS 7.0 baseUrl deprecation warning in tsconfig (6efbf45)
* fix(build): add @ alias to tsconfig paths and fix vite alias path for Docker (989fe59)
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)

### Other Changes
* chore: release v0.7.0 (18c3ec4)
* chore: release v0.6.2 (84f061d)
* chore: release v0.6.1 (0ec4662)
* chore: release v0.6.0 (ec47081)
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)
* build(deps-dev): Bump ruff from 0.15.13 to 0.15.14 in /services/backend (#132) (fa72eef)

## [v0.7.0] - 2026-06-10

### Features
* feat: proxy OIDC discovery through backend (no build-time env vars) (03cebe9)
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)

### Bug Fixes
* fix(build): suppress TS 7.0 baseUrl deprecation warning in tsconfig (6efbf45)
* fix(build): add @ alias to tsconfig paths and fix vite alias path for Docker (989fe59)
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)

### Other Changes
* chore: release v0.6.2 (84f061d)
* chore: release v0.6.1 (0ec4662)
* chore: release v0.6.0 (ec47081)
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)
* build(deps-dev): Bump ruff from 0.15.13 to 0.15.14 in /services/backend (#132) (fa72eef)
* build(deps-dev): Bump vite from 8.0.13 to 8.0.16 in /services/frontend (#133) (c4c447e)

## [v0.6.2] - 2026-06-10

### Features
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)

### Bug Fixes
* fix(build): suppress TS 7.0 baseUrl deprecation warning in tsconfig (6efbf45)
* fix(build): add @ alias to tsconfig paths and fix vite alias path for Docker (989fe59)
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)

### Other Changes
* chore: release v0.6.1 (0ec4662)
* chore: release v0.6.0 (ec47081)
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)
* build(deps-dev): Bump ruff from 0.15.13 to 0.15.14 in /services/backend (#132) (fa72eef)
* build(deps-dev): Bump vite from 8.0.13 to 8.0.16 in /services/frontend (#133) (c4c447e)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#130) (b08a08f)

## [v0.6.1] - 2026-06-10

### Features
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)

### Bug Fixes
* fix(build): add @ alias to tsconfig paths and fix vite alias path for Docker (989fe59)
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)

### Other Changes
* chore: release v0.6.0 (ec47081)
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)
* build(deps-dev): Bump ruff from 0.15.13 to 0.15.14 in /services/backend (#132) (fa72eef)
* build(deps-dev): Bump vite from 8.0.13 to 8.0.16 in /services/frontend (#133) (c4c447e)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#130) (b08a08f)
* Remediate pip-audit failure by constraining Starlette to a non-vulnerable version (#137) (a1fcb0d)

## [v0.6.0] - 2026-06-10

### Features
* feat(system): automatic version check and admin-triggered self-update (01bafcb)
* feat(system): implement automatic version check and self-update feature (6c0ce93)
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)

### Bug Fixes
* fix(db): resolve alembic migration heads conflict and PG18 volume mount (0a6f851)
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)

### Other Changes
* build: upgrade postgres image version to 18-alpine in docker-compose (22418f4)
* chore: release v0.5.1 (39b80fc)
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)
* build(deps-dev): Bump ruff from 0.15.13 to 0.15.14 in /services/backend (#132) (fa72eef)
* build(deps-dev): Bump vite from 8.0.13 to 8.0.16 in /services/frontend (#133) (c4c447e)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#130) (b08a08f)
* Remediate pip-audit failure by constraining Starlette to a non-vulnerable version (#137) (a1fcb0d)
* build(deps): Bump psycopg2-binary in /services/backend (#134) (4134d4c)

## [v0.5.1] - 2026-06-10

### Features
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* refactor: extract hybrid-calendar-sync, external-event-ingestion, in-app-notifications from planning-slot-hybrid-sync (6b1e80c)
* chore: release v0.5.0 (71956f8)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)
* build(deps-dev): Bump ruff from 0.15.13 to 0.15.14 in /services/backend (#132) (fa72eef)
* build(deps-dev): Bump vite from 8.0.13 to 8.0.16 in /services/frontend (#133) (c4c447e)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#130) (b08a08f)
* Remediate pip-audit failure by constraining Starlette to a non-vulnerable version (#137) (a1fcb0d)
* build(deps): Bump psycopg2-binary in /services/backend (#134) (4134d4c)
* build(deps-dev): Bump vue-tsc from 3.2.6 to 3.3.1 in /services/frontend (#131) (3b07398)
* build(deps): Bump @vueuse/core in /services/frontend (#129) (1fdf9c9)

## [v0.5.0] - 2026-06-10

### Features
* feat: add specification and design for automatic system version checking and admin-triggered self-updates (e7cd858)
* feat: add configurable-email-reminders and event-driven-mail-hooks proposals (dfd452b)
* feat: add persistent test database service, enable configurable PostgreSQL ports, migrate Authentik to local bind mounts, and add utility script for database verification. (d226782)
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* Merge branch 'main' of github.com:stritti/nak-district-planner (2d7de1e)
* build(deps-dev): Bump ruff from 0.15.13 to 0.15.14 in /services/backend (#132) (fa72eef)
* build(deps-dev): Bump vite from 8.0.13 to 8.0.16 in /services/frontend (#133) (c4c447e)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#130) (b08a08f)
* Remediate pip-audit failure by constraining Starlette to a non-vulnerable version (#137) (a1fcb0d)
* build(deps): Bump psycopg2-binary in /services/backend (#134) (4134d4c)
* build(deps-dev): Bump vue-tsc from 3.2.6 to 3.3.1 in /services/frontend (#131) (3b07398)
* build(deps): Bump @vueuse/core in /services/frontend (#129) (1fdf9c9)
* build(deps): Bump opentelemetry-instrumentation-celery (#128) (a2fc490)
* build(deps-dev): Bump typescript-eslint in /services/frontend (#127) (0a31d36)

## [v0.4.5] - 2026-04-26

### Features
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Update pydantic[email] requirement in /services/backend (#104) (dfaf12b)
* build(deps-dev): Bump @vue/test-utils in /services/frontend (#102) (8219c37)
* chore: release v0.4.4 (2607b08)
* build(deps-dev): Bump vitest from 4.1.4 to 4.1.5 in /services/frontend (#97) (7c35f65)
* chore: release v0.4.3 (a2041ec)
* build(deps): Bump opentelemetry-instrumentation-fastapi (#96) (5825a53)
* chore: release v0.4.2 (c5e795f)
* build(deps-dev): Bump tailwindcss in /services/frontend (#95) (5cf0986)
* chore: release v0.4.1 (77f6528)
* build(deps-dev): Bump typescript from 5.9.3 to 6.0.3 in /services/frontend (#87) (2521ec8)

## [v0.4.4] - 2026-04-26

### Features
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps-dev): Bump vitest from 4.1.4 to 4.1.5 in /services/frontend (#97) (7c35f65)
* chore: release v0.4.3 (a2041ec)
* build(deps): Bump opentelemetry-instrumentation-fastapi (#96) (5825a53)
* chore: release v0.4.2 (c5e795f)
* build(deps-dev): Bump tailwindcss in /services/frontend (#95) (5cf0986)
* chore: release v0.4.1 (77f6528)
* build(deps-dev): Bump typescript from 5.9.3 to 6.0.3 in /services/frontend (#87) (2521ec8)
* chore: release v0.4.0 (530248b)
* chore: release v0.3.1 (da47819)
* Harden RBAC on read APIs and scoped district checks (#92) (64b1e17)

## [v0.4.3] - 2026-04-26

### Features
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Bump opentelemetry-instrumentation-fastapi (#96) (5825a53)
* chore: release v0.4.2 (c5e795f)
* build(deps-dev): Bump tailwindcss in /services/frontend (#95) (5cf0986)
* chore: release v0.4.1 (77f6528)
* build(deps-dev): Bump typescript from 5.9.3 to 6.0.3 in /services/frontend (#87) (2521ec8)
* chore: release v0.4.0 (530248b)
* chore: release v0.3.1 (da47819)
* Harden RBAC on read APIs and scoped district checks (#92) (64b1e17)
* chore: release v0.3.0 (c2a0f7d)
* chore: release v0.2.10 (8b338c0)

## [v0.4.2] - 2026-04-26

### Features
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps-dev): Bump tailwindcss in /services/frontend (#95) (5cf0986)
* chore: release v0.4.1 (77f6528)
* build(deps-dev): Bump typescript from 5.9.3 to 6.0.3 in /services/frontend (#87) (2521ec8)
* chore: release v0.4.0 (530248b)
* chore: release v0.3.1 (da47819)
* Harden RBAC on read APIs and scoped district checks (#92) (64b1e17)
* chore: release v0.3.0 (c2a0f7d)
* chore: release v0.2.10 (8b338c0)
* build(deps-dev): Bump eslint from 10.0.3 to 10.2.1 in /services/frontend (#88) (f0a5bc5)
* chore: release v0.2.9 (698f1b3)

## [v0.4.1] - 2026-04-24

### Features
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps-dev): Bump typescript from 5.9.3 to 6.0.3 in /services/frontend (#87) (2521ec8)
* chore: release v0.4.0 (530248b)
* chore: release v0.3.1 (da47819)
* Harden RBAC on read APIs and scoped district checks (#92) (64b1e17)
* chore: release v0.3.0 (c2a0f7d)
* chore: release v0.2.10 (8b338c0)
* build(deps-dev): Bump eslint from 10.0.3 to 10.2.1 in /services/frontend (#88) (f0a5bc5)
* chore: release v0.2.9 (698f1b3)
* build(deps): Update pydantic[email] requirement in /services/backend (#89) (572b7ef)
* chore: release v0.2.8 (ea072cf)

## [v0.4.0] - 2026-04-23

### Features
* feat(matrix): close remaining UC-03 implementation gaps (#93) (9ab555a)
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* chore: release v0.3.1 (da47819)
* Harden RBAC on read APIs and scoped district checks (#92) (64b1e17)
* chore: release v0.3.0 (c2a0f7d)
* chore: release v0.2.10 (8b338c0)
* build(deps-dev): Bump eslint from 10.0.3 to 10.2.1 in /services/frontend (#88) (f0a5bc5)
* chore: release v0.2.9 (698f1b3)
* build(deps): Update pydantic[email] requirement in /services/backend (#89) (572b7ef)
* chore: release v0.2.8 (ea072cf)
* build(deps): Bump authlib (#91) (8a9119f)
* chore: release v0.2.7 (fd60fe3)

## [v0.3.1] - 2026-04-20

### Features
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* Harden RBAC on read APIs and scoped district checks (#92) (64b1e17)
* chore: release v0.3.0 (c2a0f7d)
* chore: release v0.2.10 (8b338c0)
* build(deps-dev): Bump eslint from 10.0.3 to 10.2.1 in /services/frontend (#88) (f0a5bc5)
* chore: release v0.2.9 (698f1b3)
* build(deps): Update pydantic[email] requirement in /services/backend (#89) (572b7ef)
* chore: release v0.2.8 (ea072cf)
* build(deps): Bump authlib (#91) (8a9119f)
* chore: release v0.2.7 (fd60fe3)
* build(deps): Update celery[sqlalchemy] requirement in /services/backend (#86) (3c8fed3)

## [v0.3.0] - 2026-04-20

### Features
* feat(matrix): complete remaining UC-03 matrix tasks (#90) (bc98e71)
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* chore: release v0.2.10 (8b338c0)
* build(deps-dev): Bump eslint from 10.0.3 to 10.2.1 in /services/frontend (#88) (f0a5bc5)
* chore: release v0.2.9 (698f1b3)
* build(deps): Update pydantic[email] requirement in /services/backend (#89) (572b7ef)
* chore: release v0.2.8 (ea072cf)
* build(deps): Bump authlib (#91) (8a9119f)
* chore: release v0.2.7 (fd60fe3)
* build(deps): Update celery[sqlalchemy] requirement in /services/backend (#86) (3c8fed3)
* chore: release v0.2.6 (fbfa5af)
* build(deps): Bump actions/checkout from 4 to 6 (#85) (0bd1ef6)

## [v0.2.10] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps-dev): Bump eslint from 10.0.3 to 10.2.1 in /services/frontend (#88) (f0a5bc5)
* chore: release v0.2.9 (698f1b3)
* build(deps): Update pydantic[email] requirement in /services/backend (#89) (572b7ef)
* chore: release v0.2.8 (ea072cf)
* build(deps): Bump authlib (#91) (8a9119f)
* chore: release v0.2.7 (fd60fe3)
* build(deps): Update celery[sqlalchemy] requirement in /services/backend (#86) (3c8fed3)
* chore: release v0.2.6 (fbfa5af)
* build(deps): Bump actions/checkout from 4 to 6 (#85) (0bd1ef6)
* chore: release v0.2.5 (c03a9f8)

## [v0.2.9] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Update pydantic[email] requirement in /services/backend (#89) (572b7ef)
* chore: release v0.2.8 (ea072cf)
* build(deps): Bump authlib (#91) (8a9119f)
* chore: release v0.2.7 (fd60fe3)
* build(deps): Update celery[sqlalchemy] requirement in /services/backend (#86) (3c8fed3)
* chore: release v0.2.6 (fbfa5af)
* build(deps): Bump actions/checkout from 4 to 6 (#85) (0bd1ef6)
* chore: release v0.2.5 (c03a9f8)
* build(deps): Bump actions/setup-node from 4 to 6 (#84) (5951602)
* chore: release v0.2.4 (3947c9b)

## [v0.2.8] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Bump authlib (#91) (8a9119f)
* chore: release v0.2.7 (fd60fe3)
* build(deps): Update celery[sqlalchemy] requirement in /services/backend (#86) (3c8fed3)
* chore: release v0.2.6 (fbfa5af)
* build(deps): Bump actions/checkout from 4 to 6 (#85) (0bd1ef6)
* chore: release v0.2.5 (c03a9f8)
* build(deps): Bump actions/setup-node from 4 to 6 (#84) (5951602)
* chore: release v0.2.4 (3947c9b)
* build(deps): Update passlib[bcrypt] requirement in /services/backend (#82) (a6a5657)
* chore: release v0.2.3 (bb58188)

## [v0.2.7] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Update celery[sqlalchemy] requirement in /services/backend (#86) (3c8fed3)
* chore: release v0.2.6 (fbfa5af)
* build(deps): Bump actions/checkout from 4 to 6 (#85) (0bd1ef6)
* chore: release v0.2.5 (c03a9f8)
* build(deps): Bump actions/setup-node from 4 to 6 (#84) (5951602)
* chore: release v0.2.4 (3947c9b)
* build(deps): Update passlib[bcrypt] requirement in /services/backend (#82) (a6a5657)
* chore: release v0.2.3 (bb58188)
* build(deps): Bump vue from 3.5.31 to 3.5.32 in /services/frontend (#81) (240511c)
* chore: release v0.2.2 (fa81fa1)

## [v0.2.6] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Bump actions/checkout from 4 to 6 (#85) (0bd1ef6)
* chore: release v0.2.5 (c03a9f8)
* build(deps): Bump actions/setup-node from 4 to 6 (#84) (5951602)
* chore: release v0.2.4 (3947c9b)
* build(deps): Update passlib[bcrypt] requirement in /services/backend (#82) (a6a5657)
* chore: release v0.2.3 (bb58188)
* build(deps): Bump vue from 3.5.31 to 3.5.32 in /services/frontend (#81) (240511c)
* chore: release v0.2.2 (fa81fa1)
* build(deps-dev): Bump happy-dom in /services/frontend (#79) (4ef4445)
* chore: release v0.2.1 (7f1f6af)

## [v0.2.5] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Bump actions/setup-node from 4 to 6 (#84) (5951602)
* chore: release v0.2.4 (3947c9b)
* build(deps): Update passlib[bcrypt] requirement in /services/backend (#82) (a6a5657)
* chore: release v0.2.3 (bb58188)
* build(deps): Bump vue from 3.5.31 to 3.5.32 in /services/frontend (#81) (240511c)
* chore: release v0.2.2 (fa81fa1)
* build(deps-dev): Bump happy-dom in /services/frontend (#79) (4ef4445)
* chore: release v0.2.1 (7f1f6af)
* build(deps-dev): Bump pytest from 9.0.2 to 9.0.3 in /services/backend (#71) (9f8c92b)
* chore: release v0.2.0 (0b05755)

## [v0.2.4] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Update passlib[bcrypt] requirement in /services/backend (#82) (a6a5657)
* chore: release v0.2.3 (bb58188)
* build(deps): Bump vue from 3.5.31 to 3.5.32 in /services/frontend (#81) (240511c)
* chore: release v0.2.2 (fa81fa1)
* build(deps-dev): Bump happy-dom in /services/frontend (#79) (4ef4445)
* chore: release v0.2.1 (7f1f6af)
* build(deps-dev): Bump pytest from 9.0.2 to 9.0.3 in /services/backend (#71) (9f8c92b)
* chore: release v0.2.0 (0b05755)
* chore: release v0.1.3 (3fd5b7e)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2cd035f)

## [v0.2.3] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps): Bump vue from 3.5.31 to 3.5.32 in /services/frontend (#81) (240511c)
* chore: release v0.2.2 (fa81fa1)
* build(deps-dev): Bump happy-dom in /services/frontend (#79) (4ef4445)
* chore: release v0.2.1 (7f1f6af)
* build(deps-dev): Bump pytest from 9.0.2 to 9.0.3 in /services/backend (#71) (9f8c92b)
* chore: release v0.2.0 (0b05755)
* chore: release v0.1.3 (3fd5b7e)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2cd035f)
* docs: expand developer guide with installation, environment usage, and security aspects (0b606c7)
* chore: release v0.1.2 (f5abcc4)

## [v0.2.2] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps-dev): Bump happy-dom in /services/frontend (#79) (4ef4445)
* chore: release v0.2.1 (7f1f6af)
* build(deps-dev): Bump pytest from 9.0.2 to 9.0.3 in /services/backend (#71) (9f8c92b)
* chore: release v0.2.0 (0b05755)
* chore: release v0.1.3 (3fd5b7e)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2cd035f)
* docs: expand developer guide with installation, environment usage, and security aspects (0b606c7)
* chore: release v0.1.2 (f5abcc4)
* chore: release v0.1.1 (06b51a0)
* chore: release v0.1.0 (0b81fb3)

## [v0.2.1] - 2026-04-19

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* build(deps-dev): Bump pytest from 9.0.2 to 9.0.3 in /services/backend (#71) (9f8c92b)
* chore: release v0.2.0 (0b05755)
* chore: release v0.1.3 (3fd5b7e)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2cd035f)
* docs: expand developer guide with installation, environment usage, and security aspects (0b606c7)
* chore: release v0.1.2 (f5abcc4)
* chore: release v0.1.1 (06b51a0)
* chore: release v0.1.0 (0b81fb3)
* chore: remove unused release-please configuration (5ce1982)
* cleanup: remove obsolete test scripts, empty `__init__.py` files, and unused imports (b817225)

## [v0.2.0] - 2026-04-17

### Features
* feat: add checks skill for code quality verification (eadd177)
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* chore: release v0.1.3 (3fd5b7e)
* Merge branch 'main' of github.com:stritti/nak-district-planner (2cd035f)
* docs: expand developer guide with installation, environment usage, and security aspects (0b606c7)
* chore: release v0.1.2 (f5abcc4)
* chore: release v0.1.1 (06b51a0)
* chore: release v0.1.0 (0b81fb3)
* chore: remove unused release-please configuration (5ce1982)
* cleanup: remove obsolete test scripts, empty `__init__.py` files, and unused imports (b817225)
* Add project-checks skill and ruff/vue-tsc dependencies (d876312)
* build(deps): Bump authlib from 1.6.9 to 1.6.10 in /services/backend (#78) (221a984)

## [v0.1.3] - 2026-04-17

### Features
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)
* feat: enhance OIDC authentication with multi-strategy token validation and configurable logging (441acb8)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* Merge branch 'main' of github.com:stritti/nak-district-planner (2cd035f)
* docs: expand developer guide with installation, environment usage, and security aspects (0b606c7)
* chore: release v0.1.2 (f5abcc4)
* chore: release v0.1.1 (06b51a0)
* chore: release v0.1.0 (0b81fb3)
* chore: remove unused release-please configuration (5ce1982)
* cleanup: remove obsolete test scripts, empty `__init__.py` files, and unused imports (b817225)
* Add project-checks skill and ruff/vue-tsc dependencies (d876312)
* build(deps): Bump authlib from 1.6.9 to 1.6.10 in /services/backend (#78) (221a984)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#75) (00d9649)

## [v0.1.2] - 2026-04-16

### Features
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)
* feat: enhance OIDC authentication with multi-strategy token validation and configurable logging (441acb8)

### Bug Fixes
* fix(ci): remove trailing spaces and fix markdown lint issues (d06e62b)
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)

### Other Changes
* chore: release v0.1.1 (06b51a0)
* chore: release v0.1.0 (0b81fb3)
* chore: remove unused release-please configuration (5ce1982)
* cleanup: remove obsolete test scripts, empty `__init__.py` files, and unused imports (b817225)
* Add project-checks skill and ruff/vue-tsc dependencies (d876312)
* build(deps): Bump authlib from 1.6.9 to 1.6.10 in /services/backend (#78) (221a984)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#75) (00d9649)
* build(deps-dev): Update setuptools requirement in /services/backend (#76) (5cdb2d0)
* build(deps-dev): Bump typescript-eslint in /services/frontend (#74) (0a0b536)
* chore: standardize markdown formatting and update documentation references across the repository (a75b6a9)

## [v0.1.1] - 2026-04-16

### Features
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)
* feat: enhance OIDC authentication with multi-strategy token validation and configurable logging (441acb8)

### Bug Fixes
* fix(ci): add timezone import and enhance quality-check skills (fe58787)
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)
* fix: allow replacing and clearing matrix assignments (9ff2072)

### Other Changes
* chore: release v0.1.0 (0b81fb3)
* chore: remove unused release-please configuration (5ce1982)
* cleanup: remove obsolete test scripts, empty `__init__.py` files, and unused imports (b817225)
* Add project-checks skill and ruff/vue-tsc dependencies (d876312)
* build(deps): Bump authlib from 1.6.9 to 1.6.10 in /services/backend (#78) (221a984)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#75) (00d9649)
* build(deps-dev): Update setuptools requirement in /services/backend (#76) (5cdb2d0)
* build(deps-dev): Bump typescript-eslint in /services/frontend (#74) (0a0b536)
* chore: standardize markdown formatting and update documentation references across the repository (a75b6a9)
* chore: clean up whitespace and update yamllint configuration (ba4f5bf)

## [v0.1.0] - 2026-04-16

### Features
* feat: add pluggable IDP provisioning layer (63d5e66)
* feat: add approval-based IDP onboarding and pending alerts (06b84c3)
* feat: add openspec configuration for auto-generating 8-week draft services (a0565a6)
* feat: add OpenSpec for approved IDP onboarding (ffe095a)
* feat: group congregations and sync district selection (ef51686)
* feat: optimize matrix view for wider, denser planning (0c0ca94)
* feat: add draft generation and matrix move workflow (e45f958)
* feat: add event-based invitation workflow in service matrix (6875958)
* feat: add state variables for self-linking leaders in LeadersAdminView (e33f6b6)
* feat: enhance OIDC authentication with multi-strategy token validation and configurable logging (441acb8)

### Bug Fixes
* fix(ci): fix release workflow issues (1866464)
* fix(ci): complete rewrite of release workflow with conventional commits (1f8cd3b)
* fix(ci): switch to tag-based releases (b18d75c)
* fix(ci): add skip-release-pulls parameter directly to workflow (330e9e7)
* fix(ci): enable automatic releases on push to main (e07d439)
* fix(ci): change release workflow trigger from push to workflow_dispatch (d24686b)
* fix: remove ignore (074ebdb)
* fix: synchronize active district selection across admin views (8a46758)
* fix: allow replacing and clearing matrix assignments (9ff2072)
* fix(release): use PAT token for release-please and opt into Node.js 24 (#61) (29ceb22)

### Other Changes
* chore: remove unused release-please configuration (5ce1982)
* cleanup: remove obsolete test scripts, empty `__init__.py` files, and unused imports (b817225)
* Add project-checks skill and ruff/vue-tsc dependencies (d876312)
* build(deps): Bump authlib from 1.6.9 to 1.6.10 in /services/backend (#78) (221a984)
* build(deps-dev): Bump @vitejs/plugin-vue in /services/frontend (#75) (00d9649)
* build(deps-dev): Update setuptools requirement in /services/backend (#76) (5cdb2d0)
* build(deps-dev): Bump typescript-eslint in /services/frontend (#74) (0a0b536)
* chore: standardize markdown formatting and update documentation references across the repository (a75b6a9)
* chore: clean up whitespace and update yamllint configuration (ba4f5bf)
* chore: update release-please token to use GITHUB_TOKEN (3936d60)
