# rimfrost-framework-process changelog

Changelog of rimfrost-framework-process.

## 2.3.0 (2026-12-29)

### Features

-  lägg till dep-check workflow för interna beroenden ([5c0ad](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/5c0ad48d5ee2bd7) Ulf Slunga)  

### Dependency updates

- update forsakringskassan/.github digest to 28e041c ([64a9f](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/64a9fd8b17ee568) renovate[bot])  
## 2.2.1 (2026-12-04)

### Bug Fixes

-  Bump dependencies ([3c783](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/3c7838bd1e2bdb1) Lars Persson)  

### Dependency updates

- update forsakringskassan/.github digest to 1c8b290 ([95240](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/95240a5f9afb6c3) renovate[bot])  
## 2.2.0 (2026-11-27)

### Features

-  Bump rimfrost-framework-regel-asyncapi to 1.3.1 ([27aad](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/27aad2fd2c5d4e1) Lars Persson)  

### Bug Fixes

-  **deps**  update dependency se.fk.rimfrost.framework.regel.oul:rimfrost-framework-regel-oul-asyncapi to v0.0.5 ([2dbc0](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/2dbc08cf82ae110) renovate[bot])  

## rimfrost-1_3 (2026-11-13)

### Other changes


## 2.1.1 (2026-11-11)

### Bug Fixes

-  add method for createing OulCancelled message ([be329](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/be32909caed23a5) Nils Elveros)  

## 2.1.0 (2026-11-10)

### Features

-  add JSON Schema and validate workflow for processbeskrivning (FKPOC-1307) ([8e779](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/8e7791ff2b4b4d4) LisaWedin_Ductus)  
-  support understeg in processbeskrivning and processvy steg (FKPOC-1306) ([7c4ab](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/7c4ab1cc1e1168e) LisaWedin_Ductus)  

### Bug Fixes

-  address review comments (FKPOC-1307) ([d347b](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/d347bbeea95f5f0) LisaWedin_Ductus)  
-  **deps**  update rimfrost-framework-regel-error-codes to 1.1.3 (FKPOC-1306) ([b7e49](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/b7e495f1e449942) LisaWedin_Ductus)  
-  **deps**  update rimfrost-framework-regel-asyncapi to 1.2.3 (FKPOC-1306) ([5b6d2](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/5b6d277529b604f) LisaWedin_Ductus)  
-  throw when leaf steg is missing from index (FKPOC-1306) ([18839](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/18839afd87eb17b) LisaWedin-Ductus)  
-  **deps**  use rimfrost-framework-process-openapi 1.1.0 (FKPOC-1306) ([86994](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/869948569d42e9a) LisaWedin_Ductus)  
-  address review comments (FKPOC-1306) ([68803](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/68803ebc98801e8) LisaWedin_Ductus)  

### Other changes

**Merge branch 'feat/FKPOC-1154-processvy' into feat/FKPOC-1306-understeg**


[9749c](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/9749cab7ceb2ba7) LisaWedin_Ductus *2026-11-10 06:57:52*


## 2.0.0 (2026-11-10)

### Breaking changes

-  add processvy-url to regel request and processvy steg endpoint (FKPOC-1154) ([a1653](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/a165381397a0260) LisaWedin_Ductus)  

### Features

-  add processvy-url to regel request and processvy steg endpoint (FKPOC-1154) ([a1653](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/a165381397a0260) LisaWedin_Ductus)  

### Bug Fixes

-  rename PROCESSVY_URL property to processvy.url (FKPOC-1154) ([dc05e](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/dc05e9011b2fe03) LisaWedin_Ductus)  
-  pin kogito to released 10.2.0 (FKPOC-1154) ([d7a8b](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/d7a8b29cb541fb2) LisaWedin_Ductus)  
-  make AktivitetSaknasException public so 404 works in processes (FKPOC-1154) ([1e7ea](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/1e7ea425701399d) LisaWedin_Ductus)  
-  make processvy-länk and processbeskrivning optional (FKPOC-1154) ([07b52](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/07b524ec00a271b) LisaWedin_Ductus)  
-  address review comments (FKPOC-1154) ([b6276](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/b627677ce64b031) LisaWedin_Ductus)  

### Other changes

**Merge remote-tracking branch 'origin/main' into feat/FKPOC-1154-processvy**

* # Conflicts: 
* #	src/main/java/se/fk/rimfrost/framework/process/RegelService.java 
* #	src/test/resources/application.properties 

[f9470](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/f947025c41828a5) LisaWedin_Ductus *2026-11-04 07:50:31*


## 1.6.8 (2026-11-09)

### Bug Fixes

-  update to regel asyncapi without replyTo ([35bab](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/35bab997863ea85) Nils Elveros)  

### Dependency updates

- update forsakringskassan/.github digest to cbc0db8 ([df866](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/df866ae9745a9cd) renovate[bot])  
### Other changes

**use 10.2.0 kogito verrsion**


[acbf8](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/acbf8046011f2af) Nils Elveros *2026-11-09 14:38:26*

**Update pom.xml**

* Co-authored-by: larpersso &lt;254442132+larpersso@users.noreply.github.com&gt; 

[08590](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/08590a6a6827a66) NilsElveros *2026-11-09 14:36:38*

**Update pom.xml**

* Co-authored-by: larpersso &lt;254442132+larpersso@users.noreply.github.com&gt; 

[cd716](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/cd716a2500a713f) NilsElveros *2026-11-09 14:36:27*


## 1.6.7 (2026-10-30)

### Bug Fixes

-  update asyncapi version ([098e0](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/098e00e9de9fdc4) Nils Elveros)  
-  remove replyTo ([e746d](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/e746d29be9aec48) Nils Elveros)  

## 1.6.6 (2026-10-29)

### Bug Fixes

-  Bump release version ([6148d](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/6148d39c015eebb) Lars Persson)  

## 1.6.5 (2026-10-28)

### Bug Fixes

-  Replace github workflows ([ead94](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/ead94bc875e207e) Lars Persson)  
-  **deps**  update dependency se.fk.rimfrost.framework.regel:rimfrost-framework-regel-asyncapi to v1.1.4 ([bca0c](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/bca0cb8e552fb37) renovate[bot])  
-  **deps**  update dependency se.fk.rimfrost:rimfrost-process-asyncapi to v1.2.3 ([8b66e](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/8b66ee2e86c492b) renovate[bot])  

### Dependency updates

- update forsakringskassan/.github digest to cbd74f1 ([626ba](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/626ba7c5489e656) renovate[bot])  
- update forsakringskassan/.github digest to bfb01f7 ([c7336](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/c7336b62344b8ba) renovate[bot])  
## rimfrost-1_2 (2026-09-22)

## 1.6.4 (2026-08-29)

### Dependency updates

- pin forsakringskassan/.github action to d1349e6 ([42054](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/420548e79ef8405) renovate[bot])  
## 1.6.3 (2026-06-26)

### Bug Fixes

-  add repo ([65422](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/6542275c317be9d) Nils Elveros)  
-  update to return RegelProcessResult ([81052](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/810529ca788008b) Nils Elveros)  
-  add handleError, handleTimeout and init methods ([cf083](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/cf0832760feb2cd) Nils Elveros)  

## 1.6.2 (2026-06-15)

### Bug Fixes

-  add responseTopicProperty to regelservice ([41a25](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/41a25316dfb213d) Nils Elveros)  

## 1.6.1 (2026-06-10)

### Bug Fixes

-  bump regel asyncapi ([6df61](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/6df611ee0b7bbbf) Nils Elveros)  

## 1.6.0 (2026-06-10)

### Features

-  bump version ([65f0b](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/65f0b3b17289dd5) Nils Elveros)  

### Bug Fixes

-  bump version ([0014a](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/0014a99c777181d) Nils Elveros)  
-  add app properties to test ([d6ee9](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/d6ee9fe6abd44cf) Nils Elveros)  
-  spotless ([2bb9f](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/2bb9f3c4973a58b) Nils Elveros)  
-  add responseTopicName prop ([c3022](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/c3022bd699c0dc8) Nils Elveros)  
-  **deps**  update dependency se.fk.rimfrost.framework.regel.error:rimfrost-framework-regel-error-codes to v0.0.3 ([51705](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/51705683b52f86d) renovate[bot])  

## rimfrost-1.1 (2026-06-02)

### Bug Fixes

-  bump versions ([10f13](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/10f130ebfdb5055) Nils Elveros)  

## 1.5.2 (2026-06-01)

### Bug Fixes

-  bump asyncapi versions ([c4b62](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/c4b622b1fbdceb0) Nils Elveros)  

## 1.5.1 (2026-05-25)

### Bug Fixes

-  Bump rimfrost-framework-regel-asyncapi version ([cf667](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/cf6671fdb0aac1a) Lars Persson)  
-  **deps**  update dependency se.fk.rimfrost:rimfrost-process-asyncapi to v1.2.0 ([8c697](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/8c6979ef8898127) renovate[bot])  

## 1.5.0 (2026-05-21)

### Other changes

**Merge branch 'feat/FKPOC-774-update-end-process-to-use-regel-process-result' of https://github.com/Forsakringskassan/rimfrost-framework-process into feat/FKPOC-774-update-end-process-to-use-regel-process-result**


[7c04b](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/7c04b2173596845) Jorgen Lindstrom *2026-05-21 11:00:05*

**refactor/FKPOC-774: improve error log message in endProcessWithError**


[4ea63](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/4ea63898ec7320a) Jorgen Lindstrom *2026-05-21 10:55:52*

**Merge branch 'main' into feat/FKPOC-774-update-end-process-to-use-regel-process-result**


[44cc2](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/44cc2e95b94eabc) JorgenDuctus *2026-05-21 10:14:10*

**fix/FKPOC-774: update ProcessServiceTest to pass RegelErrorInformation to endProcessWithError**


[51716](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/51716c3435c06ed) Jorgen Lindstrom *2026-05-21 10:03:48*

**feat/FKPOC-774: update endProcessWithError to accept RegelErrorInformation instead of RegelProcessResult**


[68174](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/681748c8194d2dd) Jorgen Lindstrom *2026-05-21 08:52:37*


## 1.4.1 (2026-05-20)

### Bug Fixes

-  Add basic tests for rimfrost-framework-process ([d6c47](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/d6c47f5d8a87c9e) Lars Persson)  

### Dependency updates

- add renovate.json ([e7c4f](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/e7c4f950be86996) renovate[bot])  
### Other changes

**refactor/FKPOC-774: rename parameter result to regelProcessResult in endProcess and endProcessWithError**


[311c9](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/311c9db0e2ad1f1) Jorgen Lindstrom *2026-05-20 07:05:09*


## 1.4.0 (2026-05-19)

### Other changes

**fix/FKPOC-774: add Utfall import and simplify usage in endProcess**


[98cd0](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/98cd06f87d55f65) Jorgen Lindstrom *2026-05-19 13:46:35*

**feat/FKPOC-774: add endProcess with RegelProcessResult and remove old endProcessWithError**


[0e966](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/0e966de075f6ad6) Jorgen Lindstrom *2026-05-19 13:39:52*

**refactor/FKPOC-774: simplify error extraction in endProcessWithError**


[3acc4](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/3acc464e11183b0) Jorgen Lindstrom *2026-05-19 12:42:29*

**feat/FKPOC-774: update endProcessWithError to accept RegelProcessResult and extract error details internally**


[13569](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/13569e7f4a1fe71) Jorgen Lindstrom *2026-05-19 11:41:00*


## 1.3.0 (2026-05-19)

### Other changes

**feat/FKPOC-774: update endProcess to accept RegelProcessResult instead of Utfall**


[2da85](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/2da852454209db9) Jorgen Lindstrom *2026-05-19 08:24:11*


## 1.2.0 (2026-05-13)

### Other changes

**Fix broken ignore target/ directory**


[d13db](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/d13db94448f311c) Lars Persson *2026-05-12 14:38:30*

**fix/FKPOC-770: add SuppressFBWarnings on constructor for EI_EXPOSE_REP2**


[c6369](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/c6369209f649e20) Jorgen Lindstrom *2026-05-12 14:22:33*

**refactor/FKPOC-770: return RegelErrorInformation directly with Nullable and SuppressFBWarnings**


[6175b](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/6175b3b6045d953) Jorgen Lindstrom *2026-05-12 14:10:02*

**Fix spotless error**


[b013e](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/b013ef65a3e50ea) Jorgen Lindstrom *2026-05-12 12:13:56*

**fix/FKPOC-770: extract felkod and felmeddelande to avoid mutable object exposure**


[55ec8](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/55ec888a4156170) Jorgen Lindstrom *2026-05-12 12:05:41*

**feat/FKPOC-770: add RegelProcessResult and update RegelService to return utfall and error**


[11d6a](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/11d6a6145fd8ae8) Jorgen Lindstrom *2026-05-12 10:52:53*


## 1.1.0 (2026-05-06)

### Other changes

**docs/FKPOC-635: add error handling documentation to README**


[33a92](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/33a92ccad7374e7) Jorgen Lindstrom *2026-05-05 14:28:13*

**feat/FKPOC-635: add error handling for rule errors in VAH process**


[d3bcb](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/d3bcb560bada054) Jorgen Lindstrom *2026-05-05 14:20:16*


## 1.0.0 (2026-04-28)

### Breaking changes

-  release 1.0 ([3be51](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/3be519469fcb228) Nils Elveros)  

### Features

-  release 1.0 ([3be51](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/3be519469fcb228) Nils Elveros)  

## 0.0.3 (2026-04-20)

### Bug Fixes

-  add logger instead of SYSO ([9f2a3](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/9f2a3541f762a6d) Nils Elveros)  

## 0.0.2 (2026-04-15)

### Bug Fixes

-  renamed to endProcess ([f3e61](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/f3e61e71043219c) Nils Elveros)  
-  add ProcessService ([273f6](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/273f6f8469867f1) Nils Elveros)  

## 0.0.1 (2026-04-10)

### Features

-  initial commit with a RegelService ([cd751](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/cd751df41ecacff) Nils Elveros)  

### Other changes

**Add missing .mvn folder**


[eb27f](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/eb27f892b949295) Lars Persson *2026-04-10 10:43:20*

**mvnw permissions**


[650b4](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/650b49e2e43bcd8) Ulf Slunga *2026-04-10 09:44:52*

**Initial commit**


[5d5aa](https://github.com/Forsakringskassan/rimfrost-framework-process/commit/5d5aa8f81b791e6) NilsElveros *2026-04-10 08:43:20*


