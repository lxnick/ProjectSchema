# Audit Report - gamepad-32f247

## 1. Audit Scope

- Target project: `C:\Project\gamepad-32f247`
- Report generated: 2026-07-09 17:31:49 +08:00
- Method: read-only filesystem scan, Git status inspection, extension/type statistics, size analysis, and SHA-256 duplicate grouping.
- Note: `.git/` internals are included as repository metadata for Git inspection, but omitted from the detailed directory tree and file statistics because they are tool-managed storage rather than project content.
- No source, document, binary, or project file in the target project was modified.

## 2. Project Summary from README

- Project purpose: SN32F247-based gamepad / joystick project for Quanta AT2526.
- MCU: Sonix SN32F247 / SN32F240B family, Cortex-M0, 64 KB flash, 8 KB RAM, LQFP48.
- Contents referenced by README: datasheets, quick-start material, SONiX tools, Keil/SN-Link/MP5 writer related utilities, tester manuals, firmware, and release packages.

## 3. High-Level Inventory

- Files scanned, excluding `.git`: 1280
- Directories scanned, excluding `.git`: 317
- Total project-content size, excluding `.git`: 251.37 MB
- Oldest file timestamp: 2001-01-01 08:00:00 - `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\hyphen-data\120.0.6050.0\hyph-kn.hyb`
- Newest file timestamp: 2026-05-28 10:02:05 - `F7H Manual\QCI_F7H_Development_Fixture_20251106_20260108.pdf`

## 4. Git / Repository State

- Git-tracked files: 144
- Untracked, not ignored files: 393
- Ignored working-tree entries/files reported by Git: 697
- Tracked files that currently match ignore rules: 10
- `git status --short` shows these top-level untracked areas: `AT-2526_Xbox360_Tester/`, `AllKeyTest/`, `External/`, `F7H Manual/`, `Read_Joystick_Trigger_Start_ADC/`, and three `document/*.pptx` files.
- Observation: `.gitignore` already lists several large areas such as `Release/`, `download/`, `INF/`, `Linux`, `tools/`, `SonixFlasherC/`, and calibration tool folders, but some matching files are already tracked. Ignore rules alone will not clean repository history or stop tracking existing files.

## 5. Directory Tree

```text
gamepad-32f247/
|-- .git/  [Git metadata omitted from detailed tree]
|-- AllKeyTest/
|   |-- AT2526_AllKeyTest_v1.4.2_20260313/
|   |   +-- AT2526_AllKeyTest_v1.4.2_20260313/
|   |       |-- GameControllerTest/
|   |       |   |-- GameControllerTest.exe.WebView2/
|   |       |   |   +-- EBWebView/
|   |       |   |       |-- AutoLaunchProtocolsComponent/
|   |       |   |       |   +-- 1.0.0.10/
|   |       |   |       |       |-- manifest.json
|   |       |   |       |       +-- protocols.json
|   |       |   |       |-- CertificateRevocation/
|   |       |   |       |   +-- 6498.2025.9.4/
|   |       |   |       |       |-- crl-set
|   |       |   |       |       +-- manifest.json
|   |       |   |       |-- component_crx_cache/
|   |       |   |       |   |-- 00af3f07b5abb71f6d30337e1eef62fa280f06ef19485c0cf6b72171f92ccc0a
|   |       |   |       |   |-- 68f081c49007522ff83daeee4add34836f1ec4f3b187f4f7419665f08525e588
|   |       |   |       |   |-- 6dbbf6ec975f97a56ea8ce5c81dab302db6740c89c8ddbf5774728bffaedd238
|   |       |   |       |   |-- 89f43cb3df807293de2772d5f01ac2fc1482b38ccc8fdaee859b80642b7a0487
|   |       |   |       |   |-- a81d1959892ae4180554347df1b97834abba2e1a5e6b9aeba000ecea26eabecc
|   |       |   |       |   |-- bcb93cba8636743d1fbd32be3bd8ce8ff602323895bf4d136c26b9bc64b0a6a4
|   |       |   |       |   +-- metadata.json
|   |       |   |       |-- Crashpad/
|   |       |   |       |   |-- attachments/
|   |       |   |       |   |-- reports/
|   |       |   |       |   |-- metadata
|   |       |   |       |   |-- settings.dat
|   |       |   |       |   +-- throttle_store.dat
|   |       |   |       |-- Default/
|   |       |   |       |   |-- AutofillAiModelCache/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- AutofillStrikeDatabase/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- blob_storage/
|   |       |   |       |   |   +-- 8a401f89-2829-479d-a977-ce29920e5527/
|   |       |   |       |   |-- BudgetDatabase/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- Cache/
|   |       |   |       |   |   |-- Cache_Data/
|   |       |   |       |   |   +-- No_Vary_Search/
|   |       |   |       |   |-- ClientCertificates/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- Code Cache/
|   |       |   |       |   |   |-- js/
|   |       |   |       |   |   |   |-- index-dir/
|   |       |   |       |   |   |   |   +-- the-real-index
|   |       |   |       |   |   |   +-- index
|   |       |   |       |   |   +-- wasm/
|   |       |   |       |   |       |-- index-dir/
|   |       |   |       |   |       |   +-- the-real-index
|   |       |   |       |   |       +-- index
|   |       |   |       |   |-- commerce_subscription_db/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- DawnGraphiteCache/
|   |       |   |       |   |   |-- data_0
|   |       |   |       |   |   |-- data_1
|   |       |   |       |   |   |-- data_2
|   |       |   |       |   |   |-- data_3
|   |       |   |       |   |   +-- index
|   |       |   |       |   |-- DawnWebGPUCache/
|   |       |   |       |   |   |-- data_0
|   |       |   |       |   |   |-- data_1
|   |       |   |       |   |   |-- data_2
|   |       |   |       |   |   |-- data_3
|   |       |   |       |   |   +-- index
|   |       |   |       |   |-- discount_infos_db/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- discounts_db/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- Extension Rules/
|   |       |   |       |   |   |-- 000003.log
|   |       |   |       |   |   |-- CURRENT
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- MANIFEST-000001
|   |       |   |       |   |-- Extension Scripts/
|   |       |   |       |   |   |-- 000003.log
|   |       |   |       |   |   |-- CURRENT
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- MANIFEST-000001
|   |       |   |       |   |-- Extension State/
|   |       |   |       |   |   |-- 000003.log
|   |       |   |       |   |   |-- CURRENT
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   |-- LOG.old
|   |       |   |       |   |   +-- MANIFEST-000001
|   |       |   |       |   |-- Feature Engagement Tracker/
|   |       |   |       |   |   |-- AvailabilityDB/
|   |       |   |       |   |   |   |-- LOCK
|   |       |   |       |   |   |   |-- LOG
|   |       |   |       |   |   |   +-- LOG.old
|   |       |   |       |   |   +-- EventDB/
|   |       |   |       |   |       |-- LOCK
|   |       |   |       |   |       |-- LOG
|   |       |   |       |   |       +-- LOG.old
|   |       |   |       |   |-- GPUCache/
|   |       |   |       |   |   |-- data_0
|   |       |   |       |   |   |-- data_1
|   |       |   |       |   |   |-- data_2
|   |       |   |       |   |   |-- data_3
|   |       |   |       |   |   +-- index
|   |       |   |       |   |-- Local Storage/
|   |       |   |       |   |   +-- leveldb/
|   |       |   |       |   |       |-- 000003.log
|   |       |   |       |   |       |-- CURRENT
|   |       |   |       |   |       |-- LOCK
|   |       |   |       |   |       |-- LOG
|   |       |   |       |   |       |-- LOG.old
|   |       |   |       |   |       +-- MANIFEST-000001
|   |       |   |       |   |-- Network/
|   |       |   |       |   |   |-- Cookies
|   |       |   |       |   |   |-- Cookies-journal
|   |       |   |       |   |   |-- Network Persistent State
|   |       |   |       |   |   |-- NetworkDataMigrated
|   |       |   |       |   |   |-- Reporting and NEL
|   |       |   |       |   |   |-- Reporting and NEL-journal
|   |       |   |       |   |   |-- SCT Auditing Pending Reports
|   |       |   |       |   |   |-- Sdch Dictionaries
|   |       |   |       |   |   |-- Trust Tokens
|   |       |   |       |   |   +-- Trust Tokens-journal
|   |       |   |       |   |-- optimization_guide_hint_cache_store/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- parcel_tracking_db/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- PersistentOriginTrials/
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   +-- LOG.old
|   |       |   |       |   |-- Safe Browsing Network/
|   |       |   |       |   |   |-- NetworkDataMigrated
|   |       |   |       |   |   |-- Safe Browsing Cookies
|   |       |   |       |   |   +-- Safe Browsing Cookies-journal
|   |       |   |       |   |-- Session Storage/
|   |       |   |       |   |   |-- 000003.log
|   |       |   |       |   |   |-- CURRENT
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   |-- LOG.old
|   |       |   |       |   |   +-- MANIFEST-000001
|   |       |   |       |   |-- Sessions/
|   |       |   |       |   |-- Shared Dictionary/
|   |       |   |       |   |   |-- cache/
|   |       |   |       |   |   |   |-- index-dir/
|   |       |   |       |   |   |   |   +-- the-real-index
|   |       |   |       |   |   |   +-- index
|   |       |   |       |   |   |-- db
|   |       |   |       |   |   +-- db-journal
|   |       |   |       |   |-- shared_proto_db/
|   |       |   |       |   |   |-- metadata/
|   |       |   |       |   |   |   |-- 000003.log
|   |       |   |       |   |   |   |-- CURRENT
|   |       |   |       |   |   |   |-- LOCK
|   |       |   |       |   |   |   |-- LOG
|   |       |   |       |   |   |   |-- LOG.old
|   |       |   |       |   |   |   +-- MANIFEST-000001
|   |       |   |       |   |   |-- 000003.log
|   |       |   |       |   |   |-- CURRENT
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   |-- LOG.old
|   |       |   |       |   |   +-- MANIFEST-000001
|   |       |   |       |   |-- Site Characteristics Database/
|   |       |   |       |   |   |-- 000003.log
|   |       |   |       |   |   |-- CURRENT
|   |       |   |       |   |   |-- LOCK
|   |       |   |       |   |   |-- LOG
|   |       |   |       |   |   |-- LOG.old
|   |       |   |       |   |   +-- MANIFEST-000001
|   |       |   |       |   |-- Sync Data/
|   |       |   |       |   |   +-- LevelDB/
|   |       |   |       |   |       |-- 000003.log
|   |       |   |       |   |       |-- CURRENT
|   |       |   |       |   |       |-- LOCK
|   |       |   |       |   |       |-- LOG
|   |       |   |       |   |       |-- LOG.old
|   |       |   |       |   |       +-- MANIFEST-000001
|   |       |   |       |   |-- BookmarkMergedSurfaceOrdering
|   |       |   |       |   |-- BrowsingTopicsSiteData
|   |       |   |       |   |-- BrowsingTopicsSiteData-journal
|   |       |   |       |   |-- BrowsingTopicsState
|   |       |   |       |   |-- DashTrackerDatabase
|   |       |   |       |   |-- DashTrackerDatabase-journal
|   |       |   |       |   |-- DIPS
|   |       |   |       |   |-- ExtensionActivityComp
|   |       |   |       |   |-- ExtensionActivityEdge
|   |       |   |       |   |-- ExtensionActivityEdge-journal
|   |       |   |       |   |-- Favicons
|   |       |   |       |   |-- Favicons-journal
|   |       |   |       |   |-- favorites_diagnostic.log
|   |       |   |       |   |-- heavy_ad_intervention_opt_out.db
|   |       |   |       |   |-- heavy_ad_intervention_opt_out.db-journal
|   |       |   |       |   |-- History
|   |       |   |       |   |-- History-journal
|   |       |   |       |   |-- LOCK
|   |       |   |       |   |-- LOG
|   |       |   |       |   |-- LOG.old
|   |       |   |       |   |-- Login Data
|   |       |   |       |   |-- Login Data For Account
|   |       |   |       |   |-- Login Data For Account-journal
|   |       |   |       |   |-- Login Data-journal
|   |       |   |       |   |-- Network Action Predictor
|   |       |   |       |   |-- Network Action Predictor-journal
|   |       |   |       |   |-- Preferences
|   |       |   |       |   |-- PreferredApps
|   |       |   |       |   |-- README
|   |       |   |       |   |-- Secure Preferences
|   |       |   |       |   |-- ServerCertificate
|   |       |   |       |   |-- ServerCertificate-journal
|   |       |   |       |   |-- SharedStorage
|   |       |   |       |   |-- Top Sites
|   |       |   |       |   |-- Top Sites-journal
|   |       |   |       |   |-- Vpn Tokens
|   |       |   |       |   |-- Vpn Tokens-journal
|   |       |   |       |   |-- Web Data
|   |       |   |       |   +-- Web Data-journal
|   |       |   |       |-- Domain Actions/
|   |       |   |       |   +-- 3.0.0.16/
|   |       |   |       |       |-- domain_actions.dll
|   |       |   |       |       +-- manifest.json
|   |       |   |       |-- extensions_crx_cache/
|   |       |   |       |   +-- metadata.json
|   |       |   |       |-- GraphiteDawnCache/
|   |       |   |       |   |-- data_0
|   |       |   |       |   |-- data_1
|   |       |   |       |   |-- data_2
|   |       |   |       |   |-- data_3
|   |       |   |       |   +-- index
|   |       |   |       |-- GrShaderCache/
|   |       |   |       |   |-- data_0
|   |       |   |       |   |-- data_1
|   |       |   |       |   |-- data_2
|   |       |   |       |   |-- data_3
|   |       |   |       |   |-- f_000001
|   |       |   |       |   |-- f_000002
|   |       |   |       |   |-- f_000003
|   |       |   |       |   |-- f_000004
|   |       |   |       |   +-- index
|   |       |   |       |-- hyphen-data/
|   |       |   |       |   +-- 120.0.6050.0/
|   |       |   |       |       |-- _metadata/
|   |       |   |       |       |   +-- verified_contents.json
|   |       |   |       |       |-- hyph-af.hyb
|   |       |   |       |       |-- hyph-as.hyb
|   |       |   |       |       |-- hyph-be.hyb
|   |       |   |       |       |-- hyph-bg.hyb
|   |       |   |       |       |-- hyph-bn.hyb
|   |       |   |       |       |-- hyph-cs.hyb
|   |       |   |       |       |-- hyph-cu.hyb
|   |       |   |       |       |-- hyph-cy.hyb
|   |       |   |       |       |-- hyph-da.hyb
|   |       |   |       |       |-- hyph-de-1901.hyb
|   |       |   |       |       |-- hyph-de-1996.hyb
|   |       |   |       |       |-- hyph-de-ch-1901.hyb
|   |       |   |       |       |-- hyph-el.hyb
|   |       |   |       |       |-- hyph-en-gb.hyb
|   |       |   |       |       |-- hyph-en-us.hyb
|   |       |   |       |       |-- hyph-es.hyb
|   |       |   |       |       |-- hyph-et.hyb
|   |       |   |       |       |-- hyph-eu.hyb
|   |       |   |       |       |-- hyph-fr.hyb
|   |       |   |       |       |-- hyph-ga.hyb
|   |       |   |       |       |-- hyph-gl.hyb
|   |       |   |       |       |-- hyph-gu.hyb
|   |       |   |       |       |-- hyph-hi.hyb
|   |       |   |       |       |-- hyph-hr.hyb
|   |       |   |       |       |-- hyph-hu.hyb
|   |       |   |       |       |-- hyph-hy.hyb
|   |       |   |       |       |-- hyph-it.hyb
|   |       |   |       |       |-- hyph-ka.hyb
|   |       |   |       |       |-- hyph-kn.hyb
|   |       |   |       |       |-- hyph-la.hyb
|   |       |   |       |       |-- hyph-lt.hyb
|   |       |   |       |       |-- hyph-lv.hyb
|   |       |   |       |       |-- hyph-ml.hyb
|   |       |   |       |       |-- hyph-mn-cyrl.hyb
|   |       |   |       |       |-- hyph-mr.hyb
|   |       |   |       |       |-- hyph-mul-ethi.hyb
|   |       |   |       |       |-- hyph-nb.hyb
|   |       |   |       |       |-- hyph-nl.hyb
|   |       |   |       |       |-- hyph-nn.hyb
|   |       |   |       |       |-- hyph-or.hyb
|   |       |   |       |       |-- hyph-pa.hyb
|   |       |   |       |       |-- hyph-pt.hyb
|   |       |   |       |       |-- hyph-ru.hyb
|   |       |   |       |       |-- hyph-sk.hyb
|   |       |   |       |       |-- hyph-sl.hyb
|   |       |   |       |       |-- hyph-sq.hyb
|   |       |   |       |       |-- hyph-sv.hyb
|   |       |   |       |       |-- hyph-ta.hyb
|   |       |   |       |       |-- hyph-te.hyb
|   |       |   |       |       |-- hyph-tk.hyb
|   |       |   |       |       |-- hyph-uk.hyb
|   |       |   |       |       |-- hyph-und-ethi.hyb
|   |       |   |       |       +-- manifest.json
|   |       |   |       |-- MEIPreload/
|   |       |   |       |-- OriginTrials/
|   |       |   |       |   +-- 0.0.1.7/
|   |       |   |       |       +-- manifest.json
|   |       |   |       |-- PKIMetadata/
|   |       |   |       |   +-- 28.0.0.1/
|   |       |   |       |       |-- crs.pb
|   |       |   |       |       |-- ct_config.pb
|   |       |   |       |       |-- kp_pinslist.pb
|   |       |   |       |       +-- manifest.json
|   |       |   |       |-- ShaderCache/
|   |       |   |       |   |-- data_0
|   |       |   |       |   |-- data_1
|   |       |   |       |   |-- data_2
|   |       |   |       |   |-- data_3
|   |       |   |       |   +-- index
|   |       |   |       |-- SmartScreen/
|   |       |   |       |   +-- RemoteData/
|   |       |   |       |       |-- customSettings
|   |       |   |       |       |-- customSettings_F95BA787499AB4FA9EFFF472CE383A14
|   |       |   |       |       |-- edgeSettings
|   |       |   |       |       +-- edgeSettings_2.0-0
|   |       |   |       |-- Snapshots/
|   |       |   |       |   |-- 142.0.3595.94/
|   |       |   |       |   |   |-- Default/
|   |       |   |       |   |   |   |-- AutofillStrikeDatabase/
|   |       |   |       |   |   |   |   |-- LOCK
|   |       |   |       |   |   |   |   |-- LOG
|   |       |   |       |   |   |   |   +-- LOG.old
|   |       |   |       |   |   |   |-- Sessions/
|   |       |   |       |   |   |   |-- Sync Data/
|   |       |   |       |   |   |   |   +-- LevelDB/
|   |       |   |       |   |   |   |       |-- 000003.log
|   |       |   |       |   |   |   |       |-- CURRENT
|   |       |   |       |   |   |   |       |-- LOCK
|   |       |   |       |   |   |   |       |-- LOG
|   |       |   |       |   |   |   |       |-- LOG.old
|   |       |   |       |   |   |   |       +-- MANIFEST-000001
|   |       |   |       |   |   |   |-- Favicons
|   |       |   |       |   |   |   |-- Favicons-journal
|   |       |   |       |   |   |   |-- History
|   |       |   |       |   |   |   |-- History-journal
|   |       |   |       |   |   |   |-- Login Data
|   |       |   |       |   |   |   |-- Login Data For Account
|   |       |   |       |   |   |   |-- Login Data For Account-journal
|   |       |   |       |   |   |   |-- Login Data-journal
|   |       |   |       |   |   |   |-- Preferences
|   |       |   |       |   |   |   |-- Secure Preferences
|   |       |   |       |   |   |   |-- Top Sites
|   |       |   |       |   |   |   |-- Top Sites-journal
|   |       |   |       |   |   |   |-- Web Data
|   |       |   |       |   |   |   +-- Web Data-journal
|   |       |   |       |   |   |-- Last Version
|   |       |   |       |   |   +-- Local State
|   |       |   |       |   +-- 144.0.3719.93/
|   |       |   |       |       |-- Default/
|   |       |   |       |       |   |-- AutofillStrikeDatabase/
|   |       |   |       |       |   |   |-- LOCK
|   |       |   |       |       |   |   |-- LOG
|   |       |   |       |       |   |   +-- LOG.old
|   |       |   |       |       |   |-- Sessions/
|   |       |   |       |       |   |-- Sync Data/
|   |       |   |       |       |   |   +-- LevelDB/
|   |       |   |       |       |   |       |-- 000003.log
|   |       |   |       |       |   |       |-- CURRENT
|   |       |   |       |       |   |       |-- LOCK
|   |       |   |       |       |   |       |-- LOG
|   |       |   |       |       |   |       |-- LOG.old
|   |       |   |       |       |   |       +-- MANIFEST-000001
|   |       |   |       |       |   |-- Favicons
|   |       |   |       |       |   |-- Favicons-journal
|   |       |   |       |       |   |-- History
|   |       |   |       |       |   |-- History-journal
|   |       |   |       |       |   |-- Login Data
|   |       |   |       |       |   |-- Login Data For Account
|   |       |   |       |       |   |-- Login Data For Account-journal
|   |       |   |       |       |   |-- Login Data-journal
|   |       |   |       |       |   |-- Preferences
|   |       |   |       |       |   |-- Secure Preferences
|   |       |   |       |       |   |-- Top Sites
|   |       |   |       |       |   |-- Top Sites-journal
|   |       |   |       |       |   |-- Web Data
|   |       |   |       |       |   +-- Web Data-journal
|   |       |   |       |       |-- Last Version
|   |       |   |       |       +-- Local State
|   |       |   |       |-- Speech Recognition/
|   |       |   |       |   +-- 1.15.0.1/
|   |       |   |       |       |-- manifest.json
|   |       |   |       |       +-- Microsoft.CognitiveServices.Speech.core.dll
|   |       |   |       |-- Subresource Filter/
|   |       |   |       |   |-- Indexed Rules/
|   |       |   |       |   |   +-- 37/
|   |       |   |       |   |       +-- 10.34.0.81/
|   |       |   |       |   |           |-- LICENSE
|   |       |   |       |   |           +-- Ruleset Data
|   |       |   |       |   +-- Unindexed Rules/
|   |       |   |       |       +-- 10.34.0.81/
|   |       |   |       |           |-- adblock_snippet.js
|   |       |   |       |           |-- Filtering Rules
|   |       |   |       |           |-- Filtering Rules-AA
|   |       |   |       |           |-- Filtering Rules-CA
|   |       |   |       |           |-- LICENSE
|   |       |   |       |           |-- manifest.json
|   |       |   |       |           |-- Part-DE
|   |       |   |       |           |-- Part-ES
|   |       |   |       |           |-- Part-FR
|   |       |   |       |           |-- Part-IT
|   |       |   |       |           |-- Part-NL
|   |       |   |       |           |-- Part-RU
|   |       |   |       |           +-- Part-ZH
|   |       |   |       |-- Trust Protection Lists/
|   |       |   |       |-- TrustTokenKeyCommitments/
|   |       |   |       |   |-- 2025.9.29.1/
|   |       |   |       |   |   |-- _metadata/
|   |       |   |       |   |   |   +-- verified_contents.json
|   |       |   |       |   |   |-- keys.json
|   |       |   |       |   |   |-- LICENSE
|   |       |   |       |   |   +-- manifest.json
|   |       |   |       |   +-- 2026.2.25.1/
|   |       |   |       |       |-- _metadata/
|   |       |   |       |       |   +-- verified_contents.json
|   |       |   |       |       |-- keys.json
|   |       |   |       |       |-- LICENSE
|   |       |   |       |       +-- manifest.json
|   |       |   |       |-- WidevineCdm/
|   |       |   |       |-- BrowserMetrics-spare.pma
|   |       |   |       |-- Last Version
|   |       |   |       |-- Local State
|   |       |   |       +-- Variations
|   |       |   |-- runtimes/
|   |       |   |   +-- win-x64/
|   |       |   |       +-- native/
|   |       |   |           +-- WebView2Loader.dll
|   |       |   |-- config.ini
|   |       |   |-- GameControllerTest.exe
|   |       |   |-- GameControllerTest.pdb
|   |       |   |-- gamepad.html
|   |       |   |-- Microsoft.Web.WebView2.Core.xml
|   |       |   |-- Microsoft.Web.WebView2.WinForms.xml
|   |       |   |-- Microsoft.Web.WebView2.Wpf.xml
|   |       |   +-- WebView2Loader.dll
|   |       |-- AT2526_AllKeyTest.exe
|   |       +-- set.ini
|   |-- AT2526_AllKeyTest_v1.0.1.7z
|   |-- AT2526_AllKeyTest_v1.3.2_20251119.7z
|   |-- AT2526_AllKeyTest_v1.3.7z
|   |-- AT2526_AllKeyTest_v1.4.0.7z
|   |-- AT2526_AllKeyTest_v1.4.0-20251126.7z
|   +-- AT2526_AllKeyTest_v1.4.2_20260313.7z
|-- AT-2526_Xbox360_Tester/
|   |-- AT-2526_Xbox360_Tester_x64/
|   |   |-- IPD_HID_Control.dll
|   |   |-- ThumbAnalogUI.dll
|   |   +-- Xbox360_Tester.exe
|   |-- AT-2526_Xbox360_Tester_x64_v1.21/
|   |   +-- AT-2526_Xbox360_Tester_x64/
|   |       |-- IPD_HID_Control.dll
|   |       |-- ThumbAnalogUI.dll
|   |       +-- Xbox360_Tester.exe
|   |-- AT2526_FullFunction_Tester_Manual.pdf
|   |-- AT-2526_Xbox360_Tester.7z
|   |-- AT-2526_Xbox360_Tester_x64.zip
|   +-- AT-2526_Xbox360_Tester_x64_v1.21.zip
|-- at-2526-CalCenter/
|   |-- at-2526-calcenter.c
|   |-- at-2526-calcenter.exe
|   |-- libhidapi-0.dll
|   |-- Makefile
|   +-- test.bat
|-- at-2526-CalRadius/
|   |-- at-2526-calcenter.c
|   |-- at-2526-calcenter.exe
|   |-- at-2526-calradius.c
|   |-- libhidapi-0.dll
|   |-- Makefile
|   +-- test.bat
|-- at-2526-Version/
|   |-- at-2526-version.c
|   |-- libhidapi-0.dll
|   |-- Makefile
|   +-- test.bat
|-- document/
|   |-- AT2526_FullFunction_Tester_Manual.docx
|   |-- AT2526_FullFunction_Tester_Manual.pdf
|   |-- AT2526_KeyTest_Manual-20251126.docx
|   |-- AT2526_KeyTest_Manual-20251203.docx
|   |-- AT2526_KeyTest_Manual-20251203.pdf
|   |-- AT-2526-binding.pptx
|   |-- AT-2526-Calibrate.pptx
|   +-- AT-2526-MFG-spec.pptx
|-- download/
|   |-- QTP Approval Form_V1.1_SC.pdf
|   |-- SN32F240B_QuickStart_V1.0_SC.pdf
|   |-- SN32F247B_V2.3_EN.pdf
|   |-- SN32F247B_V2.30_SC.pdf
|   +-- SN32F400_Startkit_Package_V2.6R.zip
|-- External/
|   |-- QCI/
|   |   |-- F7H_Uart_Guide.pdf
|   |   +-- QCI_F7H_Development_Fixture_20251106_20260108.pdf
|   |-- 正在寄送電子郵件_ F7H_UART_Guide/
|   |-- F7H_Uart_Guide (1).pdf
|   +-- 正在寄送電子郵件_ F7H_UART_Guide.zip
|-- F7H Manual/
|   |-- connect-to-wifi.md
|   |-- F7H_Uart_Guide.pdf
|   |-- F7H_update_image_SOP_V1.0.pdf
|   |-- QCI_F7H_Development_Fixture_20251106_20260108 (1).pdf
|   |-- QCI_F7H_Development_Fixture_20251106_20260108 (2).pdf
|   +-- QCI_F7H_Development_Fixture_20251106_20260108.pdf
|-- firmware/
|   |-- Gamepad_SN32F240B_01/
|   |   |-- develop/
|   |   |   |-- Helper/
|   |   |   |   |-- helper.c
|   |   |   |   +-- helper.h
|   |   |   |-- Trace/
|   |   |   |   |-- develop_trace.c
|   |   |   |   +-- develop_trace.h
|   |   |   |-- atan1024.c
|   |   |   |-- atan1024.h
|   |   |   |-- calculate.c
|   |   |   |-- calculate.h
|   |   |   |-- calibration.c
|   |   |   |-- calibration.h
|   |   |   |-- develop_hal.h
|   |   |   |-- develop_hid_mute.c
|   |   |   |-- develop_hid_mute.h
|   |   |   |-- develop_io.h
|   |   |   |-- develop_record.c
|   |   |   |-- develop_record.h
|   |   |   |-- develop_scan.c
|   |   |   |-- develop_scan.h
|   |   |   |-- develop_usb_send.c
|   |   |   |-- develop_usb_send.h
|   |   |   |-- develop_utils.h
|   |   |   |-- develop_vendor.c
|   |   |   |-- develop_vendor.h
|   |   |   |-- develop_vibrate.c
|   |   |   |-- develop_vibrate.h
|   |   |   |-- hal_adc.c
|   |   |   |-- hal_adc.h
|   |   |   |-- hal_pinin.c
|   |   |   |-- hal_pinin.h
|   |   |   |-- hal_pinout.c
|   |   |   |-- hal_pinout.h
|   |   |   |-- hal_pwm.c
|   |   |   +-- hal_pwm.h
|   |   |-- Interface/
|   |   |   |-- ADC/
|   |   |   |   |-- ADC.c
|   |   |   |   +-- ADC.h
|   |   |   |-- CT/
|   |   |   |   |-- CT16.h
|   |   |   |   |-- CT16B0.c
|   |   |   |   |-- CT16B0.h
|   |   |   |   |-- CT16B1.c
|   |   |   |   |-- CT16B1.h
|   |   |   |   |-- CT16B2.c
|   |   |   |   +-- CT16B2.h
|   |   |   |-- Flash/
|   |   |   |   |-- Flash.c
|   |   |   |   +-- Flash.h
|   |   |   |-- GPIO/
|   |   |   |   |-- GPIO.c
|   |   |   |   +-- GPIO.h
|   |   |   |-- PMU/
|   |   |   |   |-- PMU_drive.c
|   |   |   |   +-- PMU_drive.h
|   |   |   |-- SysTick/
|   |   |   |   |-- SysTick.c
|   |   |   |   +-- SysTick.h
|   |   |   |-- UART/
|   |   |   |   |-- UART.h
|   |   |   |   |-- UART0.c
|   |   |   |   |-- UART1.c
|   |   |   |   |-- UART2.c
|   |   |   |   |-- UARTP.c
|   |   |   |   +-- UARTP.h
|   |   |   +-- WDT/
|   |   |       |-- WDT.c
|   |   |       +-- WDT.h
|   |   |-- obj/
|   |   |   |-- adc.crf
|   |   |   |-- adc.d
|   |   |   |-- adc.o
|   |   |   |-- at-2526-boot.bat
|   |   |   |-- at-2526-boot-upgrade.bat
|   |   |   |-- at-2526-calcenter.exe
|   |   |   |-- AT2526-FW-1.3.4.bin
|   |   |   |-- at-2526-live.bat
|   |   |   |-- at-2526-live-upgrade.bat
|   |   |   |-- at-2526-version.exe
|   |   |   |-- atan1024.crf
|   |   |   |-- atan1024.d
|   |   |   |-- atan1024.o
|   |   |   |-- calculate.crf
|   |   |   |-- calculate.d
|   |   |   |-- calculate.o
|   |   |   |-- calibration.crf
|   |   |   |-- calibration.d
|   |   |   |-- calibration.o
|   |   |   |-- ct16b1.crf
|   |   |   |-- ct16b1.d
|   |   |   |-- ct16b1.o
|   |   |   |-- develop_adc.crf
|   |   |   |-- develop_adc.d
|   |   |   |-- develop_adc.o
|   |   |   |-- develop_button.crf
|   |   |   |-- develop_button.d
|   |   |   |-- develop_button.o
|   |   |   |-- develop_cmd.crf
|   |   |   |-- develop_cmd.d
|   |   |   |-- develop_cmd.o
|   |   |   |-- develop_event.crf
|   |   |   |-- develop_event.d
|   |   |   |-- develop_event.o
|   |   |   |-- develop_hal.crf
|   |   |   |-- develop_hal.d
|   |   |   |-- develop_hal.o
|   |   |   |-- develop_hid_mute.crf
|   |   |   |-- develop_hid_mute.d
|   |   |   |-- develop_hid_mute.o
|   |   |   |-- develop_io.crf
|   |   |   |-- develop_io.d
|   |   |   |-- develop_io.o
|   |   |   |-- develop_pad_record.crf
|   |   |   |-- develop_pad_record.d
|   |   |   |-- develop_pad_record.o
|   |   |   |-- develop_record.crf
|   |   |   |-- develop_record.d
|   |   |   |-- develop_record.o
|   |   |   |-- develop_scan.crf
|   |   |   |-- develop_scan.d
|   |   |   |-- develop_scan.o
|   |   |   |-- develop_trace.crf
|   |   |   |-- develop_trace.d
|   |   |   |-- develop_trace.o
|   |   |   |-- develop_usb_send.crf
|   |   |   |-- develop_usb_send.d
|   |   |   |-- develop_usb_send.o
|   |   |   |-- develop_vendor.crf
|   |   |   |-- develop_vendor.d
|   |   |   |-- develop_vendor.o
|   |   |   |-- develop_vibrate.crf
|   |   |   |-- develop_vibrate.d
|   |   |   |-- develop_vibrate.o
|   |   |   |-- ExtDll.iex
|   |   |   |-- flash.crf
|   |   |   |-- flash.d
|   |   |   |-- flash.o
|   |   |   |-- gpio.crf
|   |   |   |-- gpio.d
|   |   |   |-- gpio.o
|   |   |   |-- hal_adc.crf
|   |   |   |-- hal_adc.d
|   |   |   |-- hal_adc.o
|   |   |   |-- hal_button.crf
|   |   |   |-- hal_button.d
|   |   |   |-- hal_button.o
|   |   |   |-- hal_pinin.crf
|   |   |   |-- hal_pinin.d
|   |   |   |-- hal_pinin.o
|   |   |   |-- hal_pinout.crf
|   |   |   |-- hal_pinout.d
|   |   |   |-- hal_pinout.o
|   |   |   |-- hal_pwm.crf
|   |   |   |-- hal_pwm.d
|   |   |   |-- hal_pwm.o
|   |   |   |-- helper.crf
|   |   |   |-- helper.d
|   |   |   |-- helper.o
|   |   |   |-- hid_report.crf
|   |   |   |-- hid_report.d
|   |   |   |-- hid_report.o
|   |   |   |-- hidram.crf
|   |   |   |-- hidram.d
|   |   |   |-- hidram.o
|   |   |   |-- hiduser.crf
|   |   |   |-- hiduser.d
|   |   |   |-- hiduser.o
|   |   |   |-- host_command.crf
|   |   |   |-- host_command.d
|   |   |   |-- host_command.o
|   |   |   |-- libhidapi-0.dll
|   |   |   |-- main.crf
|   |   |   |-- main.d
|   |   |   |-- main.o
|   |   |   |-- pmu_drive.crf
|   |   |   |-- pmu_drive.d
|   |   |   |-- pmu_drive.o
|   |   |   |-- SN32F240B.axf
|   |   |   |-- SN32F240B.build_log.htm
|   |   |   |-- SN32F240B.hex
|   |   |   |-- SN32F240B.hexa
|   |   |   |-- SN32F240B.htm
|   |   |   |-- SN32F240B.lnp
|   |   |   |-- SN32F240B.RED
|   |   |   |-- SN32F240B.sct
|   |   |   |-- SN32F240B.WRT
|   |   |   |-- SN32F240B_Demo_SN32F240B.dep
|   |   |   |-- sonixflasher.exe
|   |   |   |-- startup_sn32f240b.d
|   |   |   |-- startup_sn32f240b.o
|   |   |   |-- system_sn32f240b.crf
|   |   |   |-- system_sn32f240b.d
|   |   |   |-- system_sn32f240b.o
|   |   |   |-- systick.crf
|   |   |   |-- systick.d
|   |   |   |-- systick.o
|   |   |   |-- uart0.crf
|   |   |   |-- uart0.d
|   |   |   |-- uart0.o
|   |   |   |-- uart1.crf
|   |   |   |-- uart1.d
|   |   |   |-- uart1.o
|   |   |   |-- uart2.crf
|   |   |   |-- uart2.d
|   |   |   |-- uart2.o
|   |   |   |-- uartp.crf
|   |   |   |-- uartp.d
|   |   |   |-- uartp.o
|   |   |   |-- usbdesc.crf
|   |   |   |-- usbdesc.d
|   |   |   |-- usbdesc.o
|   |   |   |-- usbepfunc.crf
|   |   |   |-- usbepfunc.d
|   |   |   |-- usbepfunc.o
|   |   |   |-- usbhw.crf
|   |   |   |-- usbhw.d
|   |   |   |-- usbhw.o
|   |   |   |-- usbram.crf
|   |   |   |-- usbram.d
|   |   |   |-- usbram.o
|   |   |   |-- usbuser.crf
|   |   |   |-- usbuser.d
|   |   |   |-- usbuser.o
|   |   |   |-- utility.crf
|   |   |   |-- utility.d
|   |   |   |-- utility.o
|   |   |   |-- version.crf
|   |   |   |-- version.d
|   |   |   |-- version.o
|   |   |   |-- wdt.crf
|   |   |   |-- wdt.d
|   |   |   +-- wdt.o
|   |   |-- RTE/
|   |   |   |-- _SN32F240B/
|   |   |   |   +-- RTE_Components.h
|   |   |   +-- Device/
|   |   |       |-- SN32F247BF/
|   |   |       |   |-- startup_SN32F240B.s
|   |   |       |   |-- startup_SN32F240B.s.base@1.1.1
|   |   |       |   |-- system_SN32F240B.c
|   |   |       |   +-- system_SN32F240B.c.base@1.0.2
|   |   |       +-- SN32F248BF/
|   |   |           |-- startup_SN32F240B.s
|   |   |           +-- system_SN32F240B.c
|   |   |-- Usb/
|   |   |   |-- usb.h
|   |   |   |-- usbdesc.c
|   |   |   |-- usbdesc.h
|   |   |   |-- usbepfunc.c
|   |   |   |-- usbepfunc.h
|   |   |   |-- usbhw.c
|   |   |   |-- usbhw.h
|   |   |   |-- usbram.c
|   |   |   |-- usbram.h
|   |   |   |-- usbuser.c
|   |   |   +-- usbuser.h
|   |   |-- UsbHid/
|   |   |   |-- .gitignore
|   |   |   |-- hid.h
|   |   |   |-- hidram.c
|   |   |   |-- hidram.h
|   |   |   |-- hiduser.c
|   |   |   +-- hiduser.h
|   |   |-- Utility/
|   |   |   |-- Utility.c
|   |   |   +-- Utility.h
|   |   |-- Version/
|   |   |   |-- Version.c
|   |   |   +-- Version.h
|   |   |-- .gitignore
|   |   |-- application.h
|   |   |-- chicony_pin_definition.h
|   |   |-- Command_Process.h
|   |   |-- compiler.h
|   |   |-- constants.h
|   |   |-- EventRecorderStub.scvd
|   |   |-- flash_layout.h
|   |   |-- main.c
|   |   |-- pack-release.bat
|   |   |-- README.md
|   |   |-- SN32F240B.map
|   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |-- SN32F240B_Demo.uvoptx
|   |   |-- SN32F240B_Demo.uvprojx
|   |   |-- System_Define.h
|   |   +-- type.h
|   |-- SN32F240B_CMSIS Firmware Library_V1.4/
|   |   |-- ClockSwitch/
|   |   |   |-- Interface/
|   |   |   |   +-- FLASH/
|   |   |   |       +-- Flash.h
|   |   |   |-- obj/
|   |   |   |   +-- SN32F240B.sct
|   |   |   |-- RTE/
|   |   |   |   |-- _SN32F240B/
|   |   |   |   |   +-- RTE_Components.h
|   |   |   |   +-- Device/
|   |   |   |       +-- SN32F248BF/
|   |   |   |           |-- startup_SN32F240B.s
|   |   |   |           +-- system_SN32F240B.c
|   |   |   |-- System/
|   |   |   |   |-- SYS_con_drive.c
|   |   |   |   +-- SYS_con_drive.h
|   |   |   |-- Utility/
|   |   |   |   |-- Utility.c
|   |   |   |   +-- Utility.h
|   |   |   |-- main.c
|   |   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   +-- SN32F240B_Demo.uvprojx
|   |   |-- LEDtoggle/
|   |   |   |-- Interface/
|   |   |   |   |-- CT/
|   |   |   |   |   |-- CT16.h
|   |   |   |   |   |-- CT16B0.c
|   |   |   |   |   +-- CT16B0.h
|   |   |   |   +-- SysTick/
|   |   |   |       |-- SysTick.c
|   |   |   |       +-- SysTick.h
|   |   |   |-- obj/
|   |   |   |   |-- ct16b0.crf
|   |   |   |   |-- ct16b0.d
|   |   |   |   |-- ct16b0.o
|   |   |   |   |-- ExtDll.iex
|   |   |   |   |-- main.crf
|   |   |   |   |-- main.d
|   |   |   |   |-- main.o
|   |   |   |   |-- SN32F240B.axf
|   |   |   |   |-- SN32F240B.BIN
|   |   |   |   |-- SN32F240B.build_log.htm
|   |   |   |   |-- SN32F240B.hex
|   |   |   |   |-- SN32F240B.hexa
|   |   |   |   |-- SN32F240B.htm
|   |   |   |   |-- SN32F240B.lnp
|   |   |   |   |-- SN32F240B.sct
|   |   |   |   |-- SN32F240B_Demo_SN32F240B.dep
|   |   |   |   |-- startup_sn32f240b.d
|   |   |   |   |-- startup_sn32f240b.o
|   |   |   |   |-- system_sn32f240b.crf
|   |   |   |   |-- system_sn32f240b.d
|   |   |   |   |-- system_sn32f240b.o
|   |   |   |   |-- systick.crf
|   |   |   |   |-- systick.d
|   |   |   |   +-- systick.o
|   |   |   |-- RTE/
|   |   |   |   |-- _SN32F240B/
|   |   |   |   |   +-- RTE_Components.h
|   |   |   |   +-- Device/
|   |   |   |       +-- SN32F248BF/
|   |   |   |           |-- startup_SN32F240B.s
|   |   |   |           +-- system_SN32F240B.c
|   |   |   |-- EventRecorderStub.scvd
|   |   |   |-- log.txt
|   |   |   |-- main.c
|   |   |   |-- SN32F240B.map
|   |   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |-- SN32F240B_Demo.uvprojx
|   |   |   +-- startup_sn32f240b.lst
|   |   |-- Peripheral/
|   |   |   |-- ADC/
|   |   |   |   |-- Interface/
|   |   |   |   |   |-- ADC/
|   |   |   |   |   |   |-- ADC.c
|   |   |   |   |   |   +-- ADC.h
|   |   |   |   |   +-- FLASH/
|   |   |   |   |       +-- Flash.h
|   |   |   |   |-- obj/
|   |   |   |   |   +-- SN32F240B.sct
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- Utility/
|   |   |   |   |   |-- Utility.c
|   |   |   |   |   +-- Utility.h
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   +-- SN32F240B_Demo.uvprojx
|   |   |   |-- Flash/
|   |   |   |   |-- Interface/
|   |   |   |   |   +-- Flash/
|   |   |   |   |       |-- Flash.c
|   |   |   |   |       +-- Flash.h
|   |   |   |   |-- obj/
|   |   |   |   |   +-- SN32F240B.sct
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   +-- SN32F240B_Demo.uvprojx
|   |   |   |-- GPIO/
|   |   |   |   |-- Interface/
|   |   |   |   |   +-- GPIO/
|   |   |   |   |       |-- GPIO.c
|   |   |   |   |       +-- GPIO.h
|   |   |   |   |-- obj/
|   |   |   |   |   |-- ExtDll.iex
|   |   |   |   |   |-- gpio.crf
|   |   |   |   |   |-- gpio.d
|   |   |   |   |   |-- gpio.o
|   |   |   |   |   |-- main.crf
|   |   |   |   |   |-- main.d
|   |   |   |   |   |-- main.o
|   |   |   |   |   |-- SN32F240B.axf
|   |   |   |   |   |-- SN32F240B.BIN
|   |   |   |   |   |-- SN32F240B.build_log.htm
|   |   |   |   |   |-- SN32F240B.hex
|   |   |   |   |   |-- SN32F240B.hexa
|   |   |   |   |   |-- SN32F240B.htm
|   |   |   |   |   |-- SN32F240B.lnp
|   |   |   |   |   |-- SN32F240B.sct
|   |   |   |   |   |-- SN32F240B_Demo_SN32F240B.dep
|   |   |   |   |   |-- startup_sn32f240b.d
|   |   |   |   |   |-- startup_sn32f240b.o
|   |   |   |   |   |-- system_sn32f240b.crf
|   |   |   |   |   |-- system_sn32f240b.d
|   |   |   |   |   |-- system_sn32f240b.o
|   |   |   |   |   |-- utility.crf
|   |   |   |   |   |-- utility.d
|   |   |   |   |   +-- utility.o
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- Utility/
|   |   |   |   |   |-- Utility.c
|   |   |   |   |   +-- Utility.h
|   |   |   |   |-- EventRecorderStub.scvd
|   |   |   |   |-- log.txt
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B.map
|   |   |   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   |-- SN32F240B_Demo.uvprojx
|   |   |   |   +-- startup_sn32f240b.lst
|   |   |   |-- I2C_EEPROM/
|   |   |   |   |-- Interface/
|   |   |   |   |   |-- I2C/
|   |   |   |   |   |   |-- I2C.c
|   |   |   |   |   |   +-- I2C.h
|   |   |   |   |   +-- SysTick/
|   |   |   |   |       |-- SysTick.c
|   |   |   |   |       +-- SysTick.h
|   |   |   |   |-- obj/
|   |   |   |   |   |-- ExtDll.iex
|   |   |   |   |   |-- i2c.crf
|   |   |   |   |   |-- i2c.d
|   |   |   |   |   |-- i2c.o
|   |   |   |   |   |-- main.crf
|   |   |   |   |   |-- main.d
|   |   |   |   |   |-- main.o
|   |   |   |   |   |-- SN32F240B.axf
|   |   |   |   |   |-- SN32F240B.BIN
|   |   |   |   |   |-- SN32F240B.build_log.htm
|   |   |   |   |   |-- SN32F240B.hex
|   |   |   |   |   |-- SN32F240B.hexa
|   |   |   |   |   |-- SN32F240B.htm
|   |   |   |   |   |-- SN32F240B.lnp
|   |   |   |   |   |-- SN32F240B.sct
|   |   |   |   |   |-- SN32F240B_Demo_SN32F240B.dep
|   |   |   |   |   |-- startup_sn32f240b.d
|   |   |   |   |   |-- startup_sn32f240b.o
|   |   |   |   |   |-- system_sn32f240b.crf
|   |   |   |   |   |-- system_sn32f240b.d
|   |   |   |   |   |-- system_sn32f240b.o
|   |   |   |   |   |-- systick.crf
|   |   |   |   |   |-- systick.d
|   |   |   |   |   |-- systick.o
|   |   |   |   |   |-- utility.crf
|   |   |   |   |   |-- utility.d
|   |   |   |   |   +-- utility.o
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- Utility/
|   |   |   |   |   |-- Utility.c
|   |   |   |   |   +-- Utility.h
|   |   |   |   |-- EventRecorderStub.scvd
|   |   |   |   |-- log.txt
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B.map
|   |   |   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   |-- SN32F240B_Demo.uvprojx
|   |   |   |   +-- startup_sn32f240b.lst
|   |   |   |-- SPI/
|   |   |   |   |-- SPI0_Nbytes_Interrupt/
|   |   |   |   |   |-- Interface/
|   |   |   |   |   |   +-- SPI/
|   |   |   |   |   |       |-- SPI.h
|   |   |   |   |   |       +-- SPI0.c
|   |   |   |   |   |-- obj/
|   |   |   |   |   |   +-- SN32F240B.sct
|   |   |   |   |   |-- RTE/
|   |   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   |   |-- Device/
|   |   |   |   |   |   |   +-- SN32F248BF/
|   |   |   |   |   |   |       |-- startup_SN32F240B.s
|   |   |   |   |   |   |       +-- system_SN32F240B.c
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   |-- Utility/
|   |   |   |   |   |   |-- Utility.c
|   |   |   |   |   |   +-- Utility.h
|   |   |   |   |   |-- main.c
|   |   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   |   +-- SN32F240B_Demo.uvprojx
|   |   |   |   +-- SPI0_Nbytes_Polling/
|   |   |   |       |-- Interface/
|   |   |   |       |   +-- SPI/
|   |   |   |       |       |-- SPI.h
|   |   |   |       |       +-- SPI0.c
|   |   |   |       |-- obj/
|   |   |   |       |   +-- SN32F240B.sct
|   |   |   |       |-- RTE/
|   |   |   |       |   |-- _SN32F240B/
|   |   |   |       |   |   +-- RTE_Components.h
|   |   |   |       |   |-- Device/
|   |   |   |       |   |   +-- SN32F248BF/
|   |   |   |       |   |       |-- startup_SN32F240B.s
|   |   |   |       |   |       +-- system_SN32F240B.c
|   |   |   |       |   +-- RTE_Components.h
|   |   |   |       |-- Utility/
|   |   |   |       |   |-- Utility.c
|   |   |   |       |   +-- Utility.h
|   |   |   |       |-- main.c
|   |   |   |       |-- SN32F240B_Demo.uvoptx
|   |   |   |       +-- SN32F240B_Demo.uvprojx
|   |   |   |-- SysTick/
|   |   |   |   |-- Interface/
|   |   |   |   |   +-- SysTick/
|   |   |   |   |       |-- SysTick.c
|   |   |   |   |       +-- SysTick.h
|   |   |   |   |-- obj/
|   |   |   |   |   +-- SN32F240B.sct
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   +-- SN32F240B_Demo.uvprojx
|   |   |   |-- TimerCapturePWM/
|   |   |   |   |-- Interface/
|   |   |   |   |   +-- CT/
|   |   |   |   |       |-- CT16.h
|   |   |   |   |       |-- CT16B0.c
|   |   |   |   |       |-- CT16B0.h
|   |   |   |   |       |-- CT16B1.c
|   |   |   |   |       |-- CT16B1.h
|   |   |   |   |       |-- CT16B2.c
|   |   |   |   |       +-- CT16B2.h
|   |   |   |   |-- obj/
|   |   |   |   |   +-- SN32F240B.sct
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- Utility/
|   |   |   |   |   |-- Utility.c
|   |   |   |   |   +-- Utility.h
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   +-- SN32F240B_Demo.uvprojx
|   |   |   |-- UART/
|   |   |   |   |-- Interface/
|   |   |   |   |   +-- UART/
|   |   |   |   |       |-- UART.h
|   |   |   |   |       |-- UART0.c
|   |   |   |   |       |-- UART1.c
|   |   |   |   |       +-- UART2.c
|   |   |   |   |-- obj/
|   |   |   |   |   |-- main.crf
|   |   |   |   |   |-- main.d
|   |   |   |   |   |-- main.o
|   |   |   |   |   |-- SN32F240B.axf
|   |   |   |   |   |-- SN32F240B.BIN
|   |   |   |   |   |-- SN32F240B.build_log.htm
|   |   |   |   |   |-- SN32F240B.hex
|   |   |   |   |   |-- SN32F240B.hexa
|   |   |   |   |   |-- SN32F240B.htm
|   |   |   |   |   |-- SN32F240B.lnp
|   |   |   |   |   |-- SN32F240B.sct
|   |   |   |   |   |-- SN32F240B_Demo_SN32F240B.dep
|   |   |   |   |   |-- startup_sn32f240b.d
|   |   |   |   |   |-- startup_sn32f240b.o
|   |   |   |   |   |-- system_sn32f240b.crf
|   |   |   |   |   |-- system_sn32f240b.d
|   |   |   |   |   |-- system_sn32f240b.o
|   |   |   |   |   |-- uart0.crf
|   |   |   |   |   |-- uart0.d
|   |   |   |   |   |-- uart0.o
|   |   |   |   |   |-- uart1.crf
|   |   |   |   |   |-- uart1.d
|   |   |   |   |   |-- uart1.o
|   |   |   |   |   |-- uart2.crf
|   |   |   |   |   |-- uart2.d
|   |   |   |   |   |-- uart2.o
|   |   |   |   |   |-- utility.crf
|   |   |   |   |   |-- utility.d
|   |   |   |   |   +-- utility.o
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- Utility/
|   |   |   |   |   |-- Utility.c
|   |   |   |   |   +-- Utility.h
|   |   |   |   |-- log.txt
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B.map
|   |   |   |   |-- SN32F240B_Demo.uvguix.lxnic
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   |-- SN32F240B_Demo.uvprojx
|   |   |   |   +-- startup_sn32f240b.lst
|   |   |   +-- WDT/
|   |   |       |-- Interface/
|   |   |       |   +-- WDT/
|   |   |       |       |-- WDT.c
|   |   |       |       +-- WDT.h
|   |   |       |-- obj/
|   |   |       |   +-- SN32F240B.sct
|   |   |       |-- RTE/
|   |   |       |   |-- _SN32F240B/
|   |   |       |   |   +-- RTE_Components.h
|   |   |       |   +-- Device/
|   |   |       |       +-- SN32F248BF/
|   |   |       |           |-- startup_SN32F240B.s
|   |   |       |           +-- system_SN32F240B.c
|   |   |       |-- Utility/
|   |   |       |   |-- Utility.c
|   |   |       |   +-- Utility.h
|   |   |       |-- main.c
|   |   |       |-- SN32F240B_Demo.uvoptx
|   |   |       +-- SN32F240B_Demo.uvprojx
|   |   |-- PMU/
|   |   |   |-- DeepSleep/
|   |   |   |   |-- Interface/
|   |   |   |   |   +-- GPIO/
|   |   |   |   |       |-- GPIO.c
|   |   |   |   |       +-- GPIO.h
|   |   |   |   |-- obj/
|   |   |   |   |   +-- SN32F240B.sct
|   |   |   |   |-- PMU/
|   |   |   |   |   |-- PMU_drive.c
|   |   |   |   |   +-- PMU_drive.h
|   |   |   |   |-- RTE/
|   |   |   |   |   |-- _SN32F240B/
|   |   |   |   |   |   +-- RTE_Components.h
|   |   |   |   |   +-- Device/
|   |   |   |   |       +-- SN32F248BF/
|   |   |   |   |           |-- startup_SN32F240B.s
|   |   |   |   |           +-- system_SN32F240B.c
|   |   |   |   |-- Utility/
|   |   |   |   |   |-- Utility.c
|   |   |   |   |   +-- Utility.h
|   |   |   |   |-- main.c
|   |   |   |   |-- SN32F240B_Demo.uvoptx
|   |   |   |   +-- SN32F240B_Demo.uvprojx
|   |   |   +-- Sleep/
|   |   |       |-- Interface/
|   |   |       |   +-- GPIO/
|   |   |       |       |-- GPIO.c
|   |   |       |       +-- GPIO.h
|   |   |       |-- obj/
|   |   |       |   +-- SN32F240B.sct
|   |   |       |-- PMU/
|   |   |       |   |-- PMU_drive.c
|   |   |       |   +-- PMU_drive.h
|   |   |       |-- RTE/
|   |   |       |   |-- _SN32F240B/
|   |   |       |   |   +-- RTE_Components.h
|   |   |       |   +-- Device/
|   |   |       |       +-- SN32F248BF/
|   |   |       |           |-- startup_SN32F240B.s
|   |   |       |           +-- system_SN32F240B.c
|   |   |       |-- Utility/
|   |   |       |   |-- Utility.c
|   |   |       |   +-- Utility.h
|   |   |       |-- main.c
|   |   |       |-- SN32F240B_Demo.uvoptx
|   |   |       +-- SN32F240B_Demo.uvprojx
|   |   +-- SN32F240B_USB_Library_V1.04/
|   |       |-- obj/
|   |       |   +-- SN32F240B.hex
|   |       |-- RTE/
|   |       |   |-- _SN32F240B/
|   |       |   |   +-- RTE_Components.h
|   |       |   +-- Device/
|   |       |       +-- SN32F248BF/
|   |       |           |-- startup_SN32F240B.s
|   |       |           +-- system_SN32F240B.c
|   |       |-- Usb/
|   |       |   |-- usb.h
|   |       |   |-- usbdesc.c
|   |       |   |-- usbdesc.h
|   |       |   |-- usbepfunc.c
|   |       |   |-- usbepfunc.h
|   |       |   |-- usbhw.c
|   |       |   |-- usbhw.h
|   |       |   |-- usbram.c
|   |       |   |-- usbram.h
|   |       |   |-- usbuser.c
|   |       |   +-- usbuser.h
|   |       |-- UsbHid/
|   |       |   |-- hid.h
|   |       |   |-- hidram.c
|   |       |   |-- hidram.h
|   |       |   |-- hiduser.c
|   |       |   +-- hiduser.h
|   |       |-- Utility/
|   |       |   |-- Utility.c
|   |       |   +-- Utility.h
|   |       |-- compiler.h
|   |       |-- main.c
|   |       |-- SN32F240B_Demo.uvguix.lxnic
|   |       |-- SN32F240B_Demo.uvoptx
|   |       |-- SN32F240B_Demo.uvprojx
|   |       +-- type.h
|   |-- Gamepad_SN32F240B_01-1.0.7z
|   |-- Gamepad_SN32F240B_01-1.2.0.7z
|   |-- Gamepad_SN32F240B_01-1.2.1.7z
|   |-- Gamepad_SN32F240B_01-1.2.2.7z
|   |-- Gamepad_SN32F240B_01-1.3.1.7z
|   |-- Gamepad_SN32F240B_01-1.3.2.7z
|   |-- Gamepad_SN32F240B_01-1.3.4.7z
|   +-- SN32F240B_CMSIS Firmware Library_V1.4.7z
|-- INF/
|   |-- inf-v0/
|   |   |-- at2526-04f2-if0.inf
|   |   +-- at-2526-04f2-winusb.cat
|   |-- inf-v1/
|   |   +-- at2526-04f2-if0.inf
|   |-- 01-inf2cat.bat
|   |-- 02-sign.bat
|   |-- 03-signtool.bat
|   |-- 04-instal.bat
|   |-- 05-view.bat
|   |-- 06--01-reinistall.bat
|   |-- 06-02-reinstall.bat
|   |-- 07-reg.bat
|   |-- at2526-04f2-if0.inf
|   |-- at2526-04f2-install.bat
|   |-- at-2526-04f2-winusb.cat
|   |-- LabTestCert-IF0.cer
|   +-- LabTestCert-IF0.pfx
|-- Linux/
|   |-- at-2526-CalCenter/
|   |   |-- at-2526-calcenter.c
|   |   |-- at-2526-calcenter.exe
|   |   |-- libhidapi-0.dll
|   |   |-- Makefile
|   |   +-- test.bat
|   |-- at-2526-Version/
|   |   |-- at-2526-version.c
|   |   |-- at-2526-version.exe
|   |   |-- libhidapi-0.dll
|   |   |-- Makefile
|   |   +-- test.bat
|   |-- SonixFlasherC/
|   |   |-- .gitignore
|   |   |-- at-2526-boot.bat
|   |   |-- at-2526-boot.png
|   |   |-- at-2526-boot.sh
|   |   |-- AT2526-FW-1.3.1A.bin
|   |   |-- AT2526-FW-1.3.1B.bin
|   |   |-- AT2526-FW-1.3.1C.bin
|   |   |-- AT2526-FW-1.3.1D.bin
|   |   |-- AT2526-FW-1.3.1E.bin
|   |   |-- AT2526-FW-1.3.1F.bin
|   |   |-- at-2526-live.bat
|   |   |-- at-2526-live.png
|   |   |-- find-source.sh
|   |   |-- full-update.bat
|   |   |-- full-update-debug.bat
|   |   |-- libhidapi-0.dll
|   |   |-- LICENSE
|   |   |-- Makefile
|   |   |-- README.md
|   |   |-- README-Update.md
|   |   |-- SN32F240B.BIN
|   |   |-- sonixflasher.c
|   |   |-- sonixflasher.exe
|   |   +-- sonixflasher.o
|   |-- at-2526-CalCenter.7z
|   |-- at-2526-Version.7z
|   +-- SonixFlasherC.7z
|-- notebook/
|   |-- image/
|   |   |-- azshara-02.jpeg
|   |   |-- MSYS2-menu.png
|   |   |-- sn32f247-pinout.png
|   |   |-- sn32f247-usb-isp-tool.png
|   |   +-- sonixflasher-flash.png
|   |-- AT-2526-Calibration-Command.md
|   |-- AT-2526-Firmware-Layout.md
|   |-- AT-2526-Linux-X360-bind.md
|   |-- AT-2526-SonixFlasherC.md
|   |-- Create-Downstream-github.md
|   |-- Game-Host-Command.md
|   |-- linux-add-xbox-support.md
|   |-- Linux-with-X360-guide.md
|   |-- linux-x360-with-hid.md
|   |-- README.md
|   |-- rumble-record.png
|   |-- sn32f247b-pinout.xlsx
|   |-- sn32f247b-pinout-0624.xlsx
|   +-- usb-descriptor.md
|-- Read_Joystick_Trigger_Start_ADC/
|   |-- HID_Tester_Logs/
|   |   |-- 20250425-LOGS-HID Tester.csv
|   |   |-- 20250429-LOGS-HID Tester.csv
|   |   |-- 20250519-LOGS-HID Tester.csv
|   |   |-- 20250520-LOGS-HID Tester.csv
|   |   |-- 20250527-LOGS-HID Tester.csv
|   |   |-- 20251007-LOGS-HID Tester.csv
|   |   |-- 20251030-LOGS-HID Tester.csv
|   |   |-- 20251121-LOGS-HID Tester.csv
|   |   |-- 20251127-LOGS-HID Tester.csv
|   |   +-- 20260129-LOGS-HID Tester.csv
|   |-- HID_Tester.exe
|   +-- HID_Tester.ini
|-- Release/
|   |-- flash-at2526-1.2.0/
|   |   |-- AT2526-FW-1.2.0.bin
|   |   |-- AT2526-FW-1.2.0.hex
|   |   +-- GameControllerToolbox-1.2.0.exe
|   |-- flash-at2526-1.2.1/
|   |   |-- AT2526-FW-1.2.1.bin
|   |   |-- AT2526-FW-1.2.1.hex
|   |   +-- GameControllerToolbox-1.2.1.exe
|   |-- flash-at2526-1.2.2/
|   |   |-- AT-2526-Calibration-Command.md
|   |   |-- at-2526-flash.bat
|   |   |-- AT2526-FW-1.2.2.bin
|   |   |-- AT2526-FW-1.2.2.hex
|   |   |-- libhidapi-0.dll
|   |   |-- sonixflasher.exe
|   |   +-- version.txt
|   |-- flash-at2526-1.2.2-package/
|   |   |-- at-2526-flash.bat
|   |   |-- AT2526-FW-1.2.2.bin
|   |   |-- AT2526-FW-1.2.2.hex
|   |   |-- libhidapi-0.dll
|   |   +-- sonixflasher.exe
|   |-- flash-at2526-1.3.1/
|   |   |-- at-2526-boot.bat
|   |   |-- at-2526-boot.sh
|   |   |-- AT-2526-Calibration-Command.md
|   |   |-- at-2526-flash.sh
|   |   |-- AT2526-FW-1.3.1.bin
|   |   |-- AT2526-FW-1.3.1A.bin
|   |   |-- AT2526-FW-1.3.1B.bin
|   |   |-- AT2526-FW-1.3.1C.bin
|   |   |-- AT2526-FW-1.3.1D.bin
|   |   |-- AT2526-FW-1.3.1E.bin
|   |   |-- AT2526-FW-1.3.1F.bin
|   |   |-- at-2526-live.bat
|   |   |-- at-2526-live.sh
|   |   |-- libhidapi-0.dll
|   |   |-- sonixflasher
|   |   +-- sonixflasher.exe
|   |-- flash-at2526-1.3.2/
|   |   |-- at-2526-boot.bat
|   |   |-- at-2526-boot.sh
|   |   |-- AT-2526-Calibration-Command.md
|   |   |-- at-2526-flash.sh
|   |   |-- AT2526-FW-1.3.2.bin
|   |   |-- at-2526-live.bat
|   |   |-- at-2526-live.sh
|   |   |-- libhidapi-0.dll
|   |   |-- sonixflasher
|   |   +-- sonixflasher.exe
|   |-- flash-at2526-1.3.2.V/
|   |   |-- at-2526-boot.bat
|   |   |-- at-2526-boot.sh
|   |   |-- AT2526-FW-1.3.2.A.bin
|   |   |-- AT2526-FW-1.3.2.B.bin
|   |   |-- AT2526-FW-1.3.2.bin
|   |   |-- AT2526-FW-1.3.2.C.bin
|   |   |-- AT2526-FW-1.3.2.D.bin
|   |   |-- at-2526-live.bat
|   |   |-- at-2526-live.sh
|   |   |-- at-2526-version.exe
|   |   |-- libhidapi-0.dll
|   |   |-- sonixflasher
|   |   +-- sonixflasher.exe
|   |-- flash-at2526-1.3.2-package/
|   |   |-- at-2526-boot.bat
|   |   |-- at-2526-boot.sh
|   |   |-- AT2526-FW-1.3.2.bin
|   |   |-- at-2526-live.bat
|   |   |-- at-2526-live.sh
|   |   |-- libhidapi-0.dll
|   |   |-- sonixflasher
|   |   +-- sonixflasher.exe
|   |-- flash-at2526-1.3.2-U/
|   |   |-- at-2526-boot-133.bat
|   |   |-- AT2526-FW-1.3.3.bin
|   |   |-- at-2526-live.bat
|   |   |-- at-2526-live.sh
|   |   |-- libhidapi-0.dll
|   |   +-- sonixflasher.exe
|   |-- flash-at2526-1.3.3/
|   |   |-- at-2526-calcenter.exe
|   |   |-- AT2526-FW-1.3.3.bin
|   |   |-- at-2526-version.exe
|   |   |-- libhidapi-0.dll
|   |   |-- sonixflasher.exe
|   |   +-- upgrade-2526.bat
|   |-- flash-at2526-1.3.3.update/
|   |   |-- log/
|   |   |   |-- calibrate-center-04202512_163453.txt
|   |   |   |-- calibrate-center-04202512_163543.txt
|   |   |   |-- calibrate-center-08202512_142319.txt
|   |   |   |-- calibrate-center-08202512_142833.txt
|   |   |   |-- calibrate-center-08202512_143028.txt
|   |   |   |-- calibrate-center-08202512_143228.txt
|   |   |   |-- calibrate-center-08202512_143354.txt
|   |   |   |-- calibrate-center-08202512_143530.txt
|   |   |   |-- calibrate-center-08202512_144308.txt
|   |   |   |-- calibrate-center-08202512_144438.txt
|   |   |   |-- calibrate-center-08202512_144544.txt
|   |   |   |-- calibrate-center-08202512_144656.txt
|   |   |   |-- calibrate-center-08202512_144822.txt
|   |   |   |-- calibrate-center-08202512_144959.txt
|   |   |   |-- calibrate-center-08202512_145305.txt
|   |   |   |-- calibrate-center-08202512_145430.txt
|   |   |   |-- calibrate-center-08202512_145807.txt
|   |   |   |-- calibrate-center-08202512_145943.txt
|   |   |   |-- calibrate-center-08202512_150108.txt
|   |   |   |-- calibrate-center-08202512_150229.txt
|   |   |   |-- calibrate-center-08202512_150351.txt
|   |   |   |-- calibrate-center-08202512_150507.txt
|   |   |   |-- calibrate-center-08202512_150719.txt
|   |   |   |-- calibrate-center-08202512_150818.txt
|   |   |   |-- calibrate-center-08202512_151254.txt
|   |   |   |-- calibrate-center-08202512_151347.txt
|   |   |   |-- calibrate-center-08202512_151504.txt
|   |   |   |-- calibrate-center-08202512_151619.txt
|   |   |   |-- calibrate-center-08202512_151733.txt
|   |   |   |-- calibrate-center-08202512_151839.txt
|   |   |   |-- calibrate-center-08202512_151956.txt
|   |   |   |-- calibrate-center-08202512_152114.txt
|   |   |   |-- calibrate-center-08202512_152457.txt
|   |   |   |-- calibrate-center-08202512_152552.txt
|   |   |   |-- calibrate-center-08202512_152704.txt
|   |   |   |-- calibrate-center-08202512_152906.txt
|   |   |   |-- calibrate-center-08202512_153010.txt
|   |   |   |-- calibrate-center-08202512_153110.txt
|   |   |   |-- calibrate-center-08202512_153218.txt
|   |   |   |-- calibrate-center-08202512_153325.txt
|   |   |   +-- calibrate-center-26202512_103955.txt
|   |   |-- at-2526-boot.bat
|   |   |-- at-2526-boot-upgrade.bat
|   |   |-- at-2526-calcenter.exe
|   |   |-- AT2526-FW-1.3.3.bin
|   |   |-- at-2526-live.bat
|   |   |-- at-2526-live-upgrade.bat
|   |   |-- at-2526-version.exe
|   |   |-- libhidapi-0.dll
|   |   +-- sonixflasher.exe
|   |-- flash-at2526-1.3.4/
|   |   |-- at-2526-calcenter.exe
|   |   |-- AT2526-FW-1.3.4.bin
|   |   |-- at-2526-version.exe
|   |   |-- libhidapi-0.dll
|   |   |-- sonixflasher.exe
|   |   +-- upgrade-2526.bat
|   |-- TEST/
|   |   |-- flash-at2526-1.3.4/
|   |   |   +-- flash-at2526-1.3.4/
|   |   |       |-- at-2526-calcenter.exe
|   |   |       |-- AT2526-FW-1.3.4.bin
|   |   |       |-- at-2526-version.exe
|   |   |       |-- libhidapi-0.dll
|   |   |       |-- sonixflasher.exe
|   |   |       +-- upgrade-2526.bat
|   |   +-- flash-at2526-1.3.4.7z
|   |-- flash-at2526-1.2.0.7z
|   |-- flash-at2526-1.2.1.7z
|   |-- flash-at2526-1.2.2.7z
|   |-- flash-at2526-1.2.2-package.7z
|   |-- flash-at2526-1.3.1.7z
|   |-- flash-at2526-1.3.2.7z
|   |-- flash-at2526-1.3.2-package.7z
|   |-- flash-at2526-1.3.2-release.7z
|   |-- flash-at2526-1.3.2-U.7z
|   |-- flash-at2526-1.3.3.7z
|   |-- flash-at2526-1.3.3.update.7z
|   |-- flash-at2526-1.3.3-d.7z
|   |-- GameControllerToolbox-1.2.1.exe
|   +-- release-history.md
|-- SonixFlasherC/
|   |-- .gitignore
|   |-- at-2526-boot.bat
|   |-- at-2526-boot.png
|   |-- at-2526-boot.sh
|   |-- AT2526-FW-1.3.1A.bin
|   |-- AT2526-FW-1.3.1B.bin
|   |-- AT2526-FW-1.3.1C.bin
|   |-- AT2526-FW-1.3.1D.bin
|   |-- AT2526-FW-1.3.1E.bin
|   |-- AT2526-FW-1.3.1F.bin
|   |-- at-2526-live.bat
|   |-- at-2526-live.png
|   |-- find-source.sh
|   |-- full-update.bat
|   |-- full-update-debug.bat
|   |-- libhidapi-0.dll
|   |-- LICENSE
|   |-- Makefile
|   |-- README.md
|   |-- README-Update.md
|   |-- SN32F240B.BIN
|   |-- sonixflasher.c
|   |-- sonixflasher.exe
|   +-- sonixflasher.o
|-- tools/
|   |-- SN32F240B_Blank/
|   |   +-- SN32F240B_Blank.exe
|   |-- UsbTreeView_x64/
|   |   +-- x64/
|   |       |-- UsbTreeView.exe
|   |       +-- UsbTreeView.ini
|   |-- Gamepad Tester - Check Controllers and Joysticks Online.url
|   |-- SN32F240B_Blank.zp
|   |-- SONiX_USB_MCU_ISP_Tool_V2.3.3.6.7z
|   |-- SONiX_USB_MCU_ISP_Tool_V2.3.3.6.exe
|   |-- test-tool.md
|   |-- XInputTest.7z
|   +-- XInputTest.exe
|-- .gitignore
|-- add-remote.bat
|-- project.md
|-- push-ipd.bat
|-- quanta-joystick-2526.md
|-- README.md
|-- sn32f240b-quick-start.md
|-- x360-configure.md
|-- x360-device.md
+-- x360-tree-desc.md
```

## 6. File Type Statistics by Extension

| Extension | Count | Size |
|---|---:|---:|
| `[no extension]` | 236 | 25.95 MB |
| `.c` | 119 | 948.26 KB |
| `.h` | 114 | 400.71 KB |
| `.o` | 73 | 3.92 MB |
| `.d` | 71 | 47.71 KB |
| `.crf` | 66 | 5.16 MB |
| `.hyb` | 52 | 1.68 MB |
| `.bat` | 48 | 9.04 KB |
| `.txt` | 46 | 3.42 KB |
| `.bin` | 42 | 2.63 MB |
| `.exe` | 41 | 44.26 MB |
| `.7z` | 33 | 58.92 MB |
| `.md` | 29 | 63.92 KB |
| `.dll` | 27 | 6.10 MB |
| `.old` | 24 | 4.97 KB |
| `.json` | 18 | 33.17 KB |
| `.s` | 17 | 108.18 KB |
| `.uvoptx` | 16 | 155.23 KB |
| `.uvprojx` | 16 | 328.83 KB |
| `.pdf` | 15 | 33.70 MB |
| `.sct` | 15 | 7.02 KB |
| `.sh` | 15 | 2.16 KB |
| `.log` | 12 | 12.00 KB |
| `.csv` | 10 | 8.82 KB |
| `.hex` | 10 | 904.27 KB |
| `.htm` | 10 | 252.42 KB |
| `.lxnic` | 9 | 1.10 MB |
| `.png` | 9 | 1.41 MB |
| `.axf` | 5 | 678.11 KB |
| `.dep` | 5 | 60.30 KB |
| `.gitignore` | 5 | 1.53 KB |
| `.hexa` | 5 | 451.56 KB |
| `.lnp` | 5 | 2.49 KB |
| `.map` | 5 | 382.35 KB |
| `.iex` | 4 | 76 B |
| `.ini` | 4 | 5.36 KB |
| `.lst` | 4 | 106.60 KB |
| `.scvd` | 4 | 1.32 KB |
| `.zip` | 4 | 44.63 MB |
| `.docx` | 3 | 3.48 MB |
| `.inf` | 3 | 2.54 KB |
| `.pb` | 3 | 276.54 KB |
| `.pptx` | 3 | 8.56 MB |
| `.xml` | 3 | 746.12 KB |
| `.cat` | 2 | 1.60 KB |
| `.dat` | 2 | 308 B |
| `.xlsx` | 2 | 25.20 KB |
| `.0-0` | 1 | 3.47 KB |
| `.1` | 1 | 6.36 KB |
| `.2` | 1 | 4.93 KB |
| `.cer` | 1 | 776 B |
| `.db` | 1 | 16.00 KB |
| `.db-journal` | 1 | 0 B |
| `.html` | 1 | 2.29 KB |
| `.jpeg` | 1 | 121.49 KB |
| `.js` | 1 | 2.27 KB |
| `.pdb` | 1 | 14.00 KB |
| `.pfx` | 1 | 2.54 KB |
| `.pma` | 1 | 1.25 MB |
| `.red` | 1 | 800.01 KB |
| `.url` | 1 | 60 B |
| `.wrt` | 1 | 800.00 KB |
| `.zp` | 1 | 1,009.17 KB |

## 7. File Type Statistics by Category

| Category | Count | Size |
|---|---:|---:|
| Other / extensionless | 331 | 30.31 MB |
| Build / IDE / runtime artifacts | 308 | 11.69 MB |
| Source / header / assembly | 250 | 1.42 MB |
| Binaries / firmware / certificates | 135 | 55.00 MB |
| Text / config / structured docs | 121 | 1.09 MB |
| Scripts / shortcuts | 64 | 11.26 KB |
| Archives / packages | 38 | 104.54 MB |
| Office / PDF documents | 23 | 45.77 MB |
| Images | 10 | 1.53 MB |

## 8. Top-Level Directory Size / File Count

| Directory | Files | Size |
|---|---:|---:|
| `AllKeyTest` | 358 | 75.70 MB |
| `download` | 5 | 52.30 MB |
| `Release` | 154 | 44.46 MB |
| `firmware` | 592 | 22.18 MB |
| `document` | 8 | 18.38 MB |
| `AT-2526_Xbox360_Tester` | 10 | 11.00 MB |
| `External` | 4 | 8.62 MB |
| `F7H Manual` | 6 | 5.53 MB |
| `tools` | 10 | 4.92 MB |
| `Linux` | 37 | 3.87 MB |
| `SonixFlasherC` | 24 | 1.45 MB |
| `notebook` | 19 | 1.17 MB |
| `at-2526-CalRadius` | 6 | 728.49 KB |
| `at-2526-CalCenter` | 5 | 710.64 KB |
| `at-2526-Version` | 4 | 186.01 KB |
| `Read_Joystick_Trigger_Start_ADC` | 12 | 172.45 KB |
| `x360-tree-desc.md` | 1 | 9.74 KB |
| `INF` | 16 | 9.07 KB |
| `x360-configure.md` | 1 | 8.52 KB |
| `sn32f240b-quick-start.md` | 1 | 2.59 KB |
| `README.md` | 1 | 2.04 KB |
| `x360-device.md` | 1 | 639 B |
| `quanta-joystick-2526.md` | 1 | 493 B |
| `.gitignore` | 1 | 464 B |
| `project.md` | 1 | 276 B |
| `add-remote.bat` | 1 | 157 B |
| `push-ipd.bat` | 1 | 75 B |

## 9. Largest Files

| Size | Modified | Path |
|---:|---|---|
| 41.22 MB | 2025-11-10 | `download\SN32F400_Startkit_Package_V2.6R.zip` |
| 10.47 MB | 2025-11-24 | `AllKeyTest\AT2526_AllKeyTest_v1.4.0.7z` |
| 10.22 MB | 2025-11-26 | `AllKeyTest\AT2526_AllKeyTest_v1.4.0-20251126.7z` |
| 9.71 MB | 2026-03-13 | `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313.7z` |
| 7.99 MB | 2025-10-16 | `document\AT-2526-MFG-spec.pptx` |
| 6.58 MB | 2025-11-08 | `Release\GameControllerToolbox-1.2.1.exe` |
| 6.58 MB | 2025-11-08 | `Release\flash-at2526-1.2.1\GameControllerToolbox-1.2.1.exe` |
| 6.58 MB | 2025-11-08 | `Release\flash-at2526-1.2.0\GameControllerToolbox-1.2.0.exe` |
| 5.50 MB | 2025-11-19 | `AllKeyTest\AT2526_AllKeyTest_v1.3.2_20251119.7z` |
| 5.29 MB | 2025-12-10 | `AT-2526_Xbox360_Tester\AT2526_FullFunction_Tester_Manual.pdf` |
| 5.29 MB | 2025-12-10 | `document\AT2526_FullFunction_Tester_Manual.pdf` |
| 4.85 MB | 2025-12-11 | `AT-2526_Xbox360_Tester\AT-2526_Xbox360_Tester.7z` |
| 4.49 MB | 2025-11-21 | `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Subresource Filter\Indexed Rules\37\10.34.0.81\Ruleset Data` |
| 4.23 MB | 2026-03-13 | `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest.exe` |
| 4.20 MB | 2025-09-11 | `download\SN32F247B_V2.30_SC.pdf` |
| 4.15 MB | 2025-09-11 | `download\SN32F247B_V2.3_EN.pdf` |
| 4.01 MB | 2026-03-13 | `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\GrShaderCache\data_3` |
| 3.86 MB | 2025-11-08 | `Release\flash-at2526-1.2.1.7z` |
| 3.86 MB | 2025-11-08 | `Release\flash-at2526-1.2.0.7z` |
| 3.14 MB | 2026-01-13 | `External\正在寄送電子郵件_ F7H_UART_Guide.zip` |

## 10. Possible Duplicate Files

The following are exact duplicate groups by SHA-256. Some are expected vendor/library duplication, but many indicate packaging or runtime output copied repeatedly into the project tree.

### Duplicate Group 1 - 19 files, 163.00 KB each

- SHA-256: `D4C05BA2138CB5259A7F796464B5EAA63B9F8F67BB5CB003F96989244EE01583`
- `at-2526-CalCenter\libhidapi-0.dll`
- `at-2526-CalRadius\libhidapi-0.dll`
- `at-2526-Version\libhidapi-0.dll`
- `firmware\Gamepad_SN32F240B_01\obj\libhidapi-0.dll`
- `Linux\at-2526-CalCenter\libhidapi-0.dll`
- `Linux\at-2526-Version\libhidapi-0.dll`
- `Linux\SonixFlasherC\libhidapi-0.dll`
- `Release\flash-at2526-1.2.2\libhidapi-0.dll`
- `Release\flash-at2526-1.2.2-package\libhidapi-0.dll`
- `Release\flash-at2526-1.3.1\libhidapi-0.dll`
- `Release\flash-at2526-1.3.2\libhidapi-0.dll`
- `Release\flash-at2526-1.3.2-package\libhidapi-0.dll`
- `Release\flash-at2526-1.3.2-U\libhidapi-0.dll`
- `Release\flash-at2526-1.3.2.V\libhidapi-0.dll`
- `Release\flash-at2526-1.3.3\libhidapi-0.dll`
- `Release\flash-at2526-1.3.3.update\libhidapi-0.dll`
- `Release\flash-at2526-1.3.4\libhidapi-0.dll`
- `Release\TEST\flash-at2526-1.3.4\flash-at2526-1.3.4\libhidapi-0.dll`
- `SonixFlasherC\libhidapi-0.dll`

### Duplicate Group 2 - 18 files, 6.36 KB each

- SHA-256: `FB473F36ED81471188191FE369BFC9E74847E987AB62955DB4DD67EC6A9A546A`
- `firmware\Gamepad_SN32F240B_01\RTE\Device\SN32F247BF\startup_SN32F240B.s`
- `firmware\Gamepad_SN32F240B_01\RTE\Device\SN32F247BF\startup_SN32F240B.s.base@1.1.1`
- `firmware\Gamepad_SN32F240B_01\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\ClockSwitch\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\ADC\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\Flash\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Interrupt\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Polling\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SysTick\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\TimerCapturePWM\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\WDT\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\DeepSleep\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\Sleep\RTE\Device\SN32F248BF\startup_SN32F240B.s`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\SN32F240B_USB_Library_V1.04\RTE\Device\SN32F248BF\startup_SN32F240B.s`

### Duplicate Group 3 - 18 files, 4.93 KB each

- SHA-256: `84BE7F5375F85B4EB08DE94B205805DB4ED298FD40E1AAB4BBDFF457D25A432D`
- `firmware\Gamepad_SN32F240B_01\RTE\Device\SN32F247BF\system_SN32F240B.c`
- `firmware\Gamepad_SN32F240B_01\RTE\Device\SN32F247BF\system_SN32F240B.c.base@1.0.2`
- `firmware\Gamepad_SN32F240B_01\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\ClockSwitch\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\ADC\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\Flash\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Interrupt\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Polling\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SysTick\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\TimerCapturePWM\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\WDT\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\DeepSleep\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\Sleep\RTE\Device\SN32F248BF\system_SN32F240B.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\SN32F240B_USB_Library_V1.04\RTE\Device\SN32F248BF\system_SN32F240B.c`

### Duplicate Group 4 - 16 files, 355 B each

- SHA-256: `59C93854070A9956B9FD313DBF3317762932DCD2A32328FAD2EBA764CCE3BAF7`
- `firmware\Gamepad_SN32F240B_01\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\ClockSwitch\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\ADC\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\Flash\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Interrupt\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Polling\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SysTick\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\TimerCapturePWM\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\WDT\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\DeepSleep\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\Sleep\RTE\_SN32F240B\RTE_Components.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\SN32F240B_USB_Library_V1.04\RTE\_SN32F240B\RTE_Components.h`

### Duplicate Group 5 - 15 files, 479 B each

- SHA-256: `277112C90EF12925C72696B6FEFE886AF978E90C67F01EA76B3C18C4C60ABCC7`
- `firmware\Gamepad_SN32F240B_01\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\ClockSwitch\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\ADC\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\Flash\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Interrupt\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Polling\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SysTick\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\TimerCapturePWM\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\WDT\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\DeepSleep\obj\SN32F240B.sct`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\Sleep\obj\SN32F240B.sct`

### Duplicate Group 6 - 11 files, 16 B each

- SHA-256: `0F1BAD70C7BD1E0A69562853EC529355462FCD0423263A3D39D6D0D70B780443`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Extension Rules\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Extension Scripts\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Extension State\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Local Storage\leveldb\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Session Storage\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\shared_proto_db\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\shared_proto_db\metadata\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Site Characteristics Database\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Sync Data\LevelDB\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\142.0.3595.94\Default\Sync Data\LevelDB\CURRENT`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\144.0.3719.93\Default\Sync Data\LevelDB\CURRENT`

### Duplicate Group 7 - 11 files, 41 B each

- SHA-256: `F9D31B278E215EB0D0E9CD709EDFA037E828F36214AB7906F612160FEAD4B2B4`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Extension Rules\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Extension Scripts\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Extension State\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Local Storage\leveldb\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Session Storage\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\shared_proto_db\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\shared_proto_db\metadata\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Site Characteristics Database\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Sync Data\LevelDB\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\142.0.3595.94\Default\Sync Data\LevelDB\MANIFEST-000001`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\144.0.3719.93\Default\Sync Data\LevelDB\MANIFEST-000001`

### Duplicate Group 8 - 10 files, 547.43 KB each

- SHA-256: `7B9B6330FF6E2F727E54EF72325BE236A3ECB8B0BD5333E43F6B68EC53464983`
- `firmware\Gamepad_SN32F240B_01\obj\sonixflasher.exe`
- `Linux\SonixFlasherC\sonixflasher.exe`
- `Release\flash-at2526-1.3.1\sonixflasher.exe`
- `Release\flash-at2526-1.3.2\sonixflasher.exe`
- `Release\flash-at2526-1.3.2-package\sonixflasher.exe`
- `Release\flash-at2526-1.3.2-U\sonixflasher.exe`
- `Release\flash-at2526-1.3.2.V\sonixflasher.exe`
- `Release\flash-at2526-1.3.3\sonixflasher.exe`
- `Release\flash-at2526-1.3.3.update\sonixflasher.exe`
- `SonixFlasherC\sonixflasher.exe`

### Duplicate Group 9 - 10 files, 523 B each

- SHA-256: `12C9D2ADBF14A8A9DB0BC85A0AE2AC3F401BEF218A8C57AE22512CDC6E8EDA7B`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\ClockSwitch\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\ADC\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Interrupt\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Polling\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\TimerCapturePWM\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\DeepSleep\Utility\Utility.h`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\Sleep\Utility\Utility.h`

### Duplicate Group 10 - 8 files, 608 B each

- SHA-256: `C315F98E1B383A2FF66AE0A4D4AB58ABB4AB850E31921454178F85751108436A`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20250425-LOGS-HID Tester.csv`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20250429-LOGS-HID Tester.csv`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20250519-LOGS-HID Tester.csv`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20251007-LOGS-HID Tester.csv`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20251030-LOGS-HID Tester.csv`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20251121-LOGS-HID Tester.csv`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20251127-LOGS-HID Tester.csv`
- `Read_Joystick_Trigger_Start_ADC\HID_Tester_Logs\20260129-LOGS-HID Tester.csv`

### Duplicate Group 11 - 8 files, 2.21 KB each

- SHA-256: `98A29708824A71674167731B6E3335A8686411017AD848E47B5E66A4B43D6020`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\ADC\Utility\Utility.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\Utility\Utility.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\Utility\Utility.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Interrupt\Utility\Utility.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\SPI\SPI0_Nbytes_Polling\Utility\Utility.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\Utility\Utility.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\DeepSleep\Utility\Utility.c`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\PMU\Sleep\Utility\Utility.c`

### Duplicate Group 12 - 6 files, 8.00 KB each

- SHA-256: `EC1702806F4CC7C42A82FC2B38E89835FDE7C64BB32060E0823C9077CA92EFB7`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\DawnGraphiteCache\data_2`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\DawnWebGPUCache\data_2`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\GPUCache\data_2`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\GraphiteDawnCache\data_2`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\GrShaderCache\data_2`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\ShaderCache\data_2`

### Duplicate Group 13 - 6 files, 61 B each

- SHA-256: `0AAC87FD3E4DED5E1D2CBE0DD0FF5D298C3E692D4AA9CCAA55C583358DCBCAB7`
- `Linux\SonixFlasherC\at-2526-boot.sh`
- `Release\flash-at2526-1.3.1\at-2526-boot.sh`
- `Release\flash-at2526-1.3.2\at-2526-boot.sh`
- `Release\flash-at2526-1.3.2-package\at-2526-boot.sh`
- `Release\flash-at2526-1.3.2.V\at-2526-boot.sh`
- `SonixFlasherC\at-2526-boot.sh`

### Duplicate Group 14 - 6 files, 42.00 KB each

- SHA-256: `06AB298EDD12857CC70F080AF232C29FF4CC2196F26ACE01C13849FDDC1F00E4`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Login Data`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\Login Data For Account`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\142.0.3595.94\Default\Login Data`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\142.0.3595.94\Default\Login Data For Account`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\144.0.3719.93\Default\Login Data`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Snapshots\144.0.3719.93\Default\Login Data For Account`

### Duplicate Group 15 - 6 files, 528.50 KB each

- SHA-256: `26AFFEBDC08A3A5972414805212DC16F6896C74ED859338CDF7398AFF6169307`
- `at-2526-CalCenter\at-2526-calcenter.exe`
- `at-2526-CalRadius\at-2526-calcenter.exe`
- `firmware\Gamepad_SN32F240B_01\obj\at-2526-calcenter.exe`
- `Linux\at-2526-CalCenter\at-2526-calcenter.exe`
- `Release\flash-at2526-1.3.3\at-2526-calcenter.exe`
- `Release\flash-at2526-1.3.3.update\at-2526-calcenter.exe`

### Duplicate Group 16 - 6 files, 83 B each

- SHA-256: `D5843FE8E9D5FC8AEB2C0B63355BCF5F538D22AB0DB9D8B9ED6346149D8758D7`
- `Linux\SonixFlasherC\at-2526-live.bat`
- `Release\flash-at2526-1.3.1\at-2526-live.bat`
- `Release\flash-at2526-1.3.2\at-2526-live.bat`
- `Release\flash-at2526-1.3.2-package\at-2526-live.bat`
- `Release\flash-at2526-1.3.2-U\at-2526-live.bat`
- `SonixFlasherC\at-2526-live.bat`

### Duplicate Group 17 - 5 files, 8.00 KB each

- SHA-256: `E09F42C398D688DCE168570291F1F92D079987DEDA3099A34ADB9E8C0522B30C`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\DawnGraphiteCache\data_3`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\DawnWebGPUCache\data_3`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\GPUCache\data_3`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\GraphiteDawnCache\data_3`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\ShaderCache\data_3`

### Duplicate Group 18 - 5 files, 8.00 KB each

- SHA-256: `D6A5FE39CD672781B256E0E3102F7022635F1D4BB7CFCC90A80FFFE4D0F3877E`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\DawnGraphiteCache\data_0`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\DawnWebGPUCache\data_0`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\Default\GPUCache\data_0`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\GraphiteDawnCache\data_0`
- `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2\EBWebView\ShaderCache\data_0`

### Duplicate Group 19 - 5 files, 212 B each

- SHA-256: `3227CA6AF25226F4B3DD331E09B34E2C155700877B1826D585D0A901153AF54A`
- `Release\flash-at2526-1.3.1\at-2526-live.sh`
- `Release\flash-at2526-1.3.2\at-2526-live.sh`
- `Release\flash-at2526-1.3.2-package\at-2526-live.sh`
- `Release\flash-at2526-1.3.2-U\at-2526-live.sh`
- `Release\flash-at2526-1.3.2.V\at-2526-live.sh`

### Duplicate Group 20 - 4 files, 339 B each

- SHA-256: `C0BC76C307786AE399F79BF32D410F7D6C46E0AC1208CC882F60AC2649CBA601`
- `firmware\Gamepad_SN32F240B_01\EventRecorderStub.scvd`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\EventRecorderStub.scvd`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\EventRecorderStub.scvd`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\EventRecorderStub.scvd`

### Duplicate Group 21 - 4 files, 19 B each

- SHA-256: `93EF77447ACAFAED3FB015AF57B4C066B48DD9194A52D477177C90A5742A973E`
- `firmware\Gamepad_SN32F240B_01\obj\ExtDll.iex`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\obj\ExtDll.iex`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\obj\ExtDll.iex`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\obj\ExtDll.iex`

### Duplicate Group 22 - 4 files, 529.74 KB each

- SHA-256: `9D47C7F63E00EEBE562BA8807628DB6B68620D6F297DB547B0E6122C5BADDD2C`
- `firmware\Gamepad_SN32F240B_01\obj\at-2526-version.exe`
- `Release\flash-at2526-1.3.2.V\at-2526-version.exe`
- `Release\flash-at2526-1.3.3\at-2526-version.exe`
- `Release\flash-at2526-1.3.3.update\at-2526-version.exe`

### Duplicate Group 23 - 4 files, 829.75 KB each

- SHA-256: `9A1A0A89C25D5B598A20DCA945B17B955142F15EF0258C48E77B433A4AEABF33`
- `External\QCI\QCI_F7H_Development_Fixture_20251106_20260108.pdf`
- `F7H Manual\QCI_F7H_Development_Fixture_20251106_20260108 (1).pdf`
- `F7H Manual\QCI_F7H_Development_Fixture_20251106_20260108 (2).pdf`
- `F7H Manual\QCI_F7H_Development_Fixture_20251106_20260108.pdf`

### Duplicate Group 24 - 4 files, 70 B each

- SHA-256: `5F18F2FA6CE61D4F210983F93408F13948D7D5DEE1F47E8947C2A9500BE2B093`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\obj\startup_sn32f240b.d`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\obj\startup_sn32f240b.d`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\obj\startup_sn32f240b.d`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\obj\startup_sn32f240b.d`

### Duplicate Group 25 - 4 files, 26.65 KB each

- SHA-256: `30F2D3B7910D2E51B601C3DA4251F509B22B8127262D95E54B76D515B5D9DC37`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\LEDtoggle\startup_sn32f240b.lst`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\GPIO\startup_sn32f240b.lst`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\I2C_EEPROM\startup_sn32f240b.lst`
- `firmware\SN32F240B_CMSIS Firmware Library_V1.4\Peripheral\UART\startup_sn32f240b.lst`

Total exact duplicate groups found: 123. This report lists the first 25 groups by duplicate count.

## 11. Possible Obsolete, Unused, or Generated Files

These are not automatically safe to delete; they are candidates for owner review.

| Pattern / Area | Files | Size | Reason |
|---|---:|---:|---|
| WebView2 runtime/cache/profile | 346 | 32.64 MB | generated/runtime artifacts are usually reproducible or environment-specific |
| Keil/build output artifacts | 285 | 15.05 MB | generated/runtime artifacts are usually reproducible or environment-specific |
| Runtime/test logs | 51 | 11.82 KB | generated/runtime artifacts are usually reproducible or environment-specific |
| Keil user/options files | 25 | 1.25 MB | generated/runtime artifacts are usually reproducible or environment-specific |
| Debug symbols | 1 | 14.00 KB | generated/runtime artifacts are usually reproducible or environment-specific |
| `AllKeyTest\AT2526_AllKeyTest_v1.4.2_20260313\AT2526_AllKeyTest_v1.4.2_20260313\GameControllerTest\GameControllerTest.exe.WebView2` | 341 | 31.60 MB | review as large packaged/vendor/runtime area |
| `firmware\Gamepad_SN32F240B_01\obj` | 163 | 10.24 MB | review as large packaged/vendor/runtime area |
| `Release\flash-at2526-1.3.3.update\log` | 41 | 3.00 KB | review as large packaged/vendor/runtime area |
| `firmware\SN32F240B_CMSIS Firmware Library_V1.4` | 318 | 6.83 MB | review as large packaged/vendor/runtime area |
| `download` | 5 | 52.30 MB | review as large packaged/vendor/runtime area |

Specific candidates observed:

- `AllKeyTest/` contains old archives (`v1.0.1`, `v1.3`, `v1.3.2`, `v1.4.0`) plus the latest `v1.4.2_20260313.7z` and an expanded copy of that package.
- `AllKeyTest/.../GameControllerTest.exe.WebView2/` contains WebView2 runtime/profile/cache data, including browser cache, history-like stores, and `Login Data` files. This is runtime state, not source.
- `Release/` contains many historical release folders and matching `.7z` packages. Keeping both folder and archive copies multiplies storage and review noise.
- `firmware/Gamepad_SN32F240B_01/obj/` contains Keil object/build outputs and copied release helper binaries. These should be build output unless explicitly designated as release artifacts.
- `firmware/SN32F240B_CMSIS Firmware Library_V1.4/` and `firmware/SN32F240B_CMSIS Firmware Library_V1.4.7z` duplicate vendor library content in expanded and archived forms.
- `download/` contains large third-party/vendor downloads, including `SN32F400_Startkit_Package_V2.6R.zip` at about 41 MB.
- `F7H Manual/`, `External/`, and `External/QCI/` contain repeated F7H/QCI PDFs; several filenames indicate copied variants such as `(1)` and `(2)`.
- `AT-2526_Xbox360_Tester/` contains both zip/7z packages and expanded tester executables/dlls.
- `Read_Joystick_Trigger_Start_ADC/HID_Tester_Logs/` contains repeated CSV log captures; several are exact duplicates.
- `INF/` includes `.pfx` signing material. Private signing keys should normally not live in a shared project tree.

## 12. Current Directory Problems

1. Source code, vendor SDKs, release packages, unpacked executable tools, logs, generated build artifacts, manuals, and ad-hoc external files are mixed together.
2. The repository has a split-brain state: `.gitignore` excludes major directories, but existing tracked files still match those ignore rules, and many ignored/untracked files remain physically present.
3. Release management is unclear because both archived releases and expanded release folders are kept side by side, across multiple versions and naming schemes (`1.3.2`, `1.3.2-U`, `1.3.2.V`, `1.3.3.update`, `TEST`).
4. Build output is present under firmware source directories, especially `firmware/Gamepad_SN32F240B_01/obj/`, which makes source review and clean rebuilds less reliable.
5. Runtime profile/cache folders from WebView2 are present. These are environment-specific, noisy, and can include local-user state.
6. Third-party/vendor downloads and SDK examples are stored inside the same project tree rather than referenced by versioned external dependency notes or artifact storage.
7. Naming conventions are inconsistent: mixed case, spaces in directory names, copied suffixes like `(1)` / `(2)`, multiple version formats, and Chinese email-derived archive names.
8. Some potentially sensitive files exist in-tree, especially `INF/LabTestCert-IF0.pfx` and WebView2 `Login Data` stores.
9. Documentation is scattered across root markdown files, `notebook/`, `document/`, `F7H Manual/`, `External/`, and release folders, with no clear canonical document index.
10. Some tool folders duplicate executables and `libhidapi-0.dll` many times across `Release/`, `Linux/`, `SonixFlasherC/`, calibration folders, and firmware `obj/`.

## 13. Cleanup Recommendations

1. Define repository ownership: keep only firmware source, project docs, build scripts, and small canonical metadata in Git.
2. Move binary release packages to a separate artifact area, for example `artifacts/releases/AT2526/<version>/`, or attach them to GitHub/GitLab Releases instead of storing all versions in the working tree.
3. Keep one canonical latest unpacked tester package for local use outside the repo, and keep only checksums/version notes in Git.
4. Remove or quarantine WebView2 runtime/profile/cache directories from project content. Add a targeted ignore rule such as `*.exe.WebView2/` after confirming no required deploy-time runtime files are inside.
5. Treat `firmware/Gamepad_SN32F240B_01/obj/` as generated output. Keep firmware binaries only under a release folder or artifact store, not in source folders.
6. Choose either archived vendor SDK downloads or expanded vendor SDK reference copies, not both. Prefer external artifact storage plus a `third_party/README.md` with source URL, version, checksum, and license notes.
7. Normalize release naming to one scheme, for example `flash-at2526-v1.3.4/` and `flash-at2526-v1.3.4.7z`; avoid suffixes whose meaning is undocumented.
8. Consolidate documentation into `docs/`, with an index that links manuals, calibration notes, firmware layout, Linux binding notes, and tester manuals.
9. Review and remove private/sensitive material from the repo, especially `.pfx` files and browser/runtime profile stores. Rotate certificates if they were shared unintentionally.
10. After deciding what should remain tracked, use a staged cleanup plan: first inventory and backup, then `git rm --cached` for tracked-but-ignored generated files, then update `.gitignore`, then verify with clean clone/build/release tests.

## 14. Suggested Target Layout

```text
gamepad-32f247/
|-- README.md
|-- docs/
|   |-- index.md
|   |-- hardware/
|   |-- firmware/
|   |-- manufacturing/
|   `-- test-tools/
|-- firmware/
|   `-- Gamepad_SN32F240B_01/
|-- scripts/
|-- tools-src/
|   |-- at-2526-CalCenter/
|   |-- at-2526-CalRadius/
|   `-- at-2526-Version/
|-- third_party/
|   `-- README.md
|-- releases/        [optional local-only or Git LFS/artifact-managed]
`-- .gitignore
```

## 15. Recommended Next Actions

1. Confirm the canonical latest firmware release and tester release.
2. Decide which historical releases are legally/operationally required to keep locally.
3. Move or archive runtime caches, old release folders, old package archives, and logs outside the repo after backup.
4. Update `.gitignore` for generated folders: `obj/`, `*.exe.WebView2/`, build logs, object files, Keil user files, local logs, and unpacked release folders.
5. Re-run audit after cleanup and compare file count, size, duplicate groups, and `git status --short`.
