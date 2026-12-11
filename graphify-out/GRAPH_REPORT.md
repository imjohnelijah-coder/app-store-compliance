# Graph Report - app-store-compliance  (2026-12-11)

## Corpus Check
- 133 files · ~377,765 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 7, .cff 1)

## Summary
- 1960 nodes · 2919 edges · 129 communities (120 shown, 9 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 17 edges (avg confidence: 0.66)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `4baf7feb`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Detailed Compliance Records
- app-store-compliance-guard-test.sh
- app-store-compliance-guard.sh
- Monitored Requirements Update Log
- Monitored Security Requirements Update Log
- run
- Rules. Google Play specific
- Changelog
- metadata-audit.py
- ruling-register.py
- Monitored Requirements Update Log
- Rules. Performance and completeness
- 2. Google Play and Android mechanics
- accessibility-audit.py
- EU Regulatory Hard Rules (2026)
- fleet-sweep.py
- 3. Other global markets
- Global and Regional Regulatory Compliance Gap Report (2026)
- references/README.md
- Accessibility for App Store and Google Play apps
- release-audit.py
- install_harness.py
- App Store Compliance Playbook
- monitor-ai-policy.py
- _config.yml
- Questions from X, answered
- Gap analysis, November 2026
- monitor.py
- Mandatory Verification Checklist
- 2. Android Privacy Compliance
- json
- monitor-privacy.py
- Automated Migration Recommendations & Implementation Tasks
- Gaps these repositories surfaced, and what we adopted
- Rules. Privacy and data
- no-ai-attribution.yml
- env
- The eight root cause patterns
- subprocess
- monitor-regulatory.py
- Code of Conduct
- Advanced and 2026 Enforcement Layer
- Policy categories and what triggers enforcement
- Pre Submission Checklist
- install.sh
- shown
- monitor-android.py
- sys
- datetime
- Fleet Sweep and the Waiver Ledger
- os
- unregister
- install-harness-test.sh script
- validate.py
- Rejection Map by App Type
- Rules. Metadata and store listing
- Rules. Payments, in app purchase, subscriptions
- Contributing
- fleet-sweep-test.sh
- uninstall
- How to run it
- Cross-Platform Framework Coverage
- ruling-register-test.sh
- argparse
- updates
- verify-citations.py
- home
- install-test.sh script
- Apple App Store Review Guidelines. Rejection Map
- Credits and Sources
- Beyond Apple and Google. Other App Stores and the Patterns Worth Adopting
- What the scan proves, and what it cannot
- ci.yml
- steps
- re
- pull-metadata-test.sh
- TestDatabaseReadAsUtf8
- Open Source Patterns. What the Community Already Codified
- PULL_REQUEST_TEMPLATE.md
- Rules. Design and login
- App Store and Google Play compliance questions
- tooling-bug.md
- validate-privacy-manifest.py
- App Store and Google Play rejection playbook
- Mobile Security Requirements and Best Practices (2026)
- Global Regulatory Compliance Timeline
- citation-problem.md
- Rules. Safety and user generated content
- check-docs-test.sh script
- monitor-ai-policy-test.sh
- monitor-privacy-test.sh
- TestDeadlineDayBoundary
- Latest Monitored Policy Changes
- Loot Box and Gambling Matrix by Country
- pattern-contribution.md
- on
- accessibility-audit-test.sh
- monitor-android-test.sh
- monitor-security-test.sh
- validate-privacy-manifest-test.sh script
- verify-citations-test.sh script
- App Store Audit
- References
- deadline-checker-test.sh script
- monitor-no-write-test.sh
- monitor-test.sh
- release-audit-test.sh script
- 11. Intent Filters (Android Specific)
- 12. Deep Links
- 13. Universal Links (iOS Specific)
- 14. App Links (Android Specific)
- 15. Authentication Flows
- 16. Session Handling
- 17. Token Storage
- 1.2 Platform Implementation & Best Practices
- 2. Keychain (iOS Specific)
- 3. Android Keystore (Android Specific)
- 4. Biometric Authentication
- 5. Certificate Pinning
- 6. Jailbreak Detection (iOS)
- 7. Root Detection (Android)
- 8. SSL Configuration
- 9. Backup Rules
- entitlements.md
- pull-metadata.sh
- Android and Google Play Policy Migration & Requirements Report
- monitor-regulatory-test.sh
- monitor-simulated-notice-test.sh

## God Nodes (most connected - your core abstractions)
1. `Detailed Compliance Records` - 118 edges
2. `app-store-compliance-guard-test.sh script` - 71 edges
3. `Rules. Google Play specific` - 40 edges
4. `Monitored Requirements Update Log` - 35 edges
5. `Rules. Performance and completeness` - 35 edges
6. `scan_tree()` - 30 edges
7. `run()` - 23 edges
8. `Monitored Requirements Update Log` - 23 edges
9. `entry()` - 22 edges
10. `Questions from X, answered` - 22 edges

## Surprising Connections (you probably didn't know these)
- `What is inside` --references--> `uninstall()`  [INFERRED]
  README.md → scripts/install_harness.py
- `Added` --references--> `due()`  [INFERRED]
  CHANGELOG.md → scripts/ruling-register.py
- `Fixed` --references--> `tail()`  [INFERRED]
  CHANGELOG.md → scripts/release-audit.py

## Import Cycles
- None detected.

## Communities (129 total, 9 thin omitted)

### Community 0 - "Detailed Compliance Records"
Cohesion: 0.02
Nodes (118): Detailed Compliance Records, ID: ANDROID-DEVELOPER-VERIFICATION, ID: ANDROID-DEVELOPER-VERIFICATION-GLOBAL-2027, ID: APPLE-18-PLUS-BLOCK, ID: APPLE-ADPLA-ATTACHMENT-12-BRAZIL, ID: APPLE-AGE-RATING-LOCATION-DATING-2027, ID: APPLE-AGE-RATING-QUESTIONNAIRE, ID: APPLE-CALIFORNIA-SALES-TAX-DIGITAL-2027 (+110 more)

### Community 1 - "app-store-compliance-guard-test.sh"
Cohesion: 0.06
Nodes (70): bad(), cmt_case(), cx_payload(), dl_app(), dl_check(), dl_pbx(), dl_proj(), f837() (+62 more)

### Community 2 - "app-store-compliance-guard.sh"
Cohesion: 0.08
Nodes (58): abi_missing_64(), advertising_id_at(), app_roots(), apple_has(), bare_native_apart(), block_unchecked(), build_blob(), build_code() (+50 more)

### Community 3 - "Monitored Requirements Update Log"
Cohesion: 0.05
Nodes (42): 10. [Health permissions] Google Play Health Connect Integration and Fitness Permissions, 11. [IndexedDB] IndexedDB Structured Client-Side Databases and User Consent Control, 12. [Local storage] Secure Client-Side Local Storage Guidelines under GDPR, 13. [Privacy Manifest] Apple Mandatory Privacy Manifest Requirements for App Store Submissions, 14. [Privacy Manifest] Apple Stricter Required Reason API Usage Guidelines, 15. [Privacy Nutrition Labels] Apple App Store Privacy Nutrition Labels Questionnaire Update, 16. [Required Reason APIs] Apple Mandatory Privacy Manifest Requirements for App Store Submissions, 17. [Required Reason APIs] Apple Stricter Required Reason API Usage Guidelines (+34 more)

### Community 4 - "Monitored Security Requirements Update Log"
Cohesion: 0.05
Nodes (40): 10. [SSL configuration] SSL Configuration Policies: Global Enforcement of TLS 1.3 and Disabling Cleartext Traffic, 11. [backup rules] Insecure Backup Controls: Configuring Data Extraction Rules and Backup Exclusions, 12. [exported activities] Exported Activities Security: Mandatory Explicit Export Controls on Android Components, 13. [intent filters] Intent Filter Audits: Preventing Implicit Intent Spoofing and Component Hijacking, 14. [deep links] Deep Link Security: Preventing Custom URL Scheme Hijacking and Parameter Injection, 15. [universal links] Universal Links Verification: Secure Association via AASA Hosting on iOS, 16. [app links] Android App Links Verification: Digitally Binding Web Domains via Digital Asset Links, 17. [authentication flows] Authentication Flows: Requiring OAuth 2.1 and PKCE to Secure Mobile Auth Tokens (+32 more)

### Community 5 - "run"
Cohesion: 0.12
Nodes (9): day(), entry(), run(), run_with(), TestDataFilesReadAsUtf8, TestDateOrder, TestPassedDeadlineNeedsOwner, TestSourceProvenance (+1 more)

### Community 6 - "Rules. Google Play specific"
Cohesion: 0.05
Nodes (40): ANDROID-64BIT-ABI-MISSING, ANDROID-ACCESSIBILITY-FONTSCALING, ANDROID-ACCESSIBILITY-HIGHCONTRAST, ANDROID-ACCESSIBILITY-SCANNER, ANDROID-ACCESSIBILITY-TALKBACK, ANDROID-ADVERTISING-ID, ANDROID-DYNAMIC-CODE-LOADING, ANDROID-FGS-SPECIAL-USE-UNDECLARED (+32 more)

### Community 7 - "Changelog"
Cohesion: 0.05
Nodes (38): 1.0.0 (2026-06-06), 2.0.0 (2026-10-16), 2.1.0 (2026-10-17), 2.2.0 (2026-11-05), 2.3.0 (2026-11-15), 2.4.0 (2026-11-15), 2.5.0 (2026-11-22), 2.5.1 (2026-11-22) (+30 more)

### Community 8 - "metadata-audit.py"
Cohesion: 0.10
Nodes (22): add(), audit_fields(), _char_script(), _fields_from(), group_platform(), has_emoji(), _is_below(), is_terms_url() (+14 more)

### Community 9 - "ruling-register.py"
Cohesion: 0.08
Nodes (16): applies(), blocking(), csv_set(), due(), git_commit(), is_date(), load(), main() (+8 more)

### Community 10 - "Monitored Requirements Update Log"
Cohesion: 0.06
Nodes (35): 10. [Android permission model] Android Permission Model Update: Scoped Media and Storage Consent, 11. [User Data policy] Android Permission Model Update: Scoped Media and Storage Consent, 12. [Background execution restrictions] Strict Restrictions on Android Background execution and Exact Alarms, 13. [Play Console announcements] New Foreground Service Type Declaration Mandate on Play Console, 14. [Foreground service policies] New Foreground Service Type Declaration Mandate on Play Console, 15. [Privacy Sandbox] Privacy Sandbox Technologies Scheduled for Phase-Out on Android, 16. [Google Play Developer Policies] Play Integrity API Update: Nonce Verification and Integrity Token Enforcement, 17. [Play Console announcements] Play Integrity API Update: Nonce Verification and Integrity Token Enforcement (+27 more)

### Community 11 - "Rules. Performance and completeness"
Cohesion: 0.06
Nodes (35): ANDROID-DEBUGGABLE-RELEASE, APPLE-2.1-CLOUD-NOT-IN-PRODUCTION, APPLE-2.1-DEBUG-FEATURES, APPLE-2.1-MISSING-DEMO-ACCOUNT, APPLE-2.1-PLACEHOLDER-CONTENT, APPLE-2.1-REVIEW-NOTES-INCOMPLETE, APPLE-2.1-STAGING-BACKEND, APPLE-2.5.19-HIDDEN-OR-DORMANT-FEATURE (+27 more)

### Community 12 - "2. Google Play and Android mechanics"
Cohesion: 0.06
Nodes (33): 1.1 macOS notarization for distribution outside the Mac App Store (HARD), 1.2 Guideline 4.2 minimum functionality and 4.3 spam or duplicate (HARD, top rejection bucket), 1.3 Reader apps, the External Link Account Entitlement (Guideline 3.1.3(a)), 1.4 France ANSSI encryption declaration (beyond ITSAppUsesNonExemptEncryption), 1.5 Content-rights declaration in App Store Connect (maps to Guideline 5.2), 1.6 visionOS, watchOS, and tvOS submission specifics, 1.7 In-App Events, Custom Product Pages, and the submission-concurrency limit, 1.8 iPhone Duo readiness (foldable iPhone, ships 23 October 2026) (+25 more)

### Community 13 - "accessibility-audit.py"
Cohesion: 0.10
Nodes (17): _any_in(), _bracket_pairs(), _button_context(), find_icon_only_buttons(), _label_closure_after(), _labels_button(), main(), _modifier_chain() (+9 more)

### Community 14 - "EU Regulatory Hard Rules (2026)"
Cohesion: 0.06
Nodes (32): 1.1 Timeline (HARD dates), 1.2 Article 50 transparency (HARD, from 2 Aug 2026), 1.3 Article 4 AI literacy (HARD, live since 2 Feb 2025, wording replaced 27 July 2026), 1.4 Article 5 prohibited practices (HARD, live since 2 Feb 2025), 1.5 Provider versus deployer (scope the obligation correctly), 1.6 Penalties, Article 99, 1.7 The Apple and Google rules that overlap the AI Act, 1. EU AI Act, Regulation (EU) 2024/1689 (+24 more)

### Community 15 - "fleet-sweep.py"
Cohesion: 0.11
Nodes (17): attestation_problem(), check_waiver(), expand(), fingerprint(), in_scope_regions(), InputError, integrity_problem(), is_text() (+9 more)

### Community 16 - "3. Other global markets"
Cohesion: 0.07
Nodes (30): 1.1 Apple's cross-region age-assurance spine, 1.2 Google Play Age Signals API (v3 / beta), 1. Storefront-backed age-assurance spines (Apple and Google-backed), 2.1 COPPA and the amended COPPA Rule (FTC), 2.2 US state App Store Accountability Acts (ASAA), 2.3 US external purchase links and anti-steering (Epic v. Apple), 2.4 California (CCPA and CPRA, CPPA 2026 regulations, AADC), 2.5 Other US state privacy laws and Global Privacy Control (+22 more)

### Community 17 - "Global and Regional Regulatory Compliance Gap Report (2026)"
Cohesion: 0.07
Nodes (29): 1.1 Regulatory Overview and Background, 1.2 Comprehensive Gap Analysis Across the Eight Compliance Categories, 1.3 Remediation and Action Plan, 1. EU General Product Safety Regulation (GPSR), 2.1 Regulatory Overview and Background, 2.2 Comprehensive Gap Analysis Across the Eight Compliance Categories, 2.3 Remediation and Action Plan, 2. EU e-Evidence Package (+21 more)

### Community 18 - "references/README.md"
Cohesion: 0.07
Nodes (13): AI and generative apps, Crypto, finance, and trading, Google Play, Games, Health, fitness, and medical, Kids category and families, macOS and the Mac App Store, Social and user generated content (+5 more)

### Community 19 - "Accessibility for App Store and Google Play apps"
Cohesion: 0.07
Nodes (27): 10. Pre-ship checklist, 11. Unverified and left out, 12. Accessibility of this repository, 1. The EU layer in one table, 2.1 The nine features you can declare, 2.2 Optional now, required later, no date, 2.3 The bar for claiming a feature, 2.4 How to publish (+19 more)

### Community 20 - "release-audit.py"
Cohesion: 0.12
Nodes (16): Fixed, area_status(), child_env(), compile_report(), decide_status(), find_affected_files(), get_areas_for_pattern(), is_deadline_line() (+8 more)

### Community 21 - "install_harness.py"
Cohesion: 0.12
Nodes (13): dispatches(), is_ours(), kimi_live(), kiro_hits(), kiro_live(), kiro_matcher_ok(), kiro_repair(), kiro_timeout_ok() (+5 more)

### Community 22 - "App Store Compliance Playbook"
Cohesion: 0.08
Nodes (25): App Store Compliance Playbook, Apple Developer Requirements Monitor, Check, update, or remove it, Citation integrity, Contributing, Credits, Found this useful? Three taps that help a lot, How you actually use this (+17 more)

### Community 23 - "monitor-ai-policy.py"
Cohesion: 0.12
Nodes (10): analyze_announcements(), clean_html_text(), _feed_text(), generate_pull_request_draft(), main(), parse_rss_feed(), scan_codebase(), update_documentation() (+2 more)

### Community 24 - "_config.yml"
Cohesion: 0.09
Nodes (22): author, baseurl, description, github_username, include, lang, plugins, relative_links (+14 more)

### Community 25 - "Questions from X, answered"
Cohesion: 0.09
Nodes (22): After a rejection, should I change the binary, the listing, or the account?, Can it scan permissions requested inside third-party SDKs?, Can the guard catch subtle design guideline violations?, Does every finding cite the exact guideline number and the file and line?, Does it catch device frames in App Preview videos?, Does it check different things depending on the type of app?, Does it check Mac App Store, watchOS, tvOS or visionOS apps?, Does it check the privacy policy and account data, or only the code? (+14 more)

### Community 26 - "Gap analysis, November 2026"
Cohesion: 0.09
Nodes (21): 1. Method, 2. What developers are saying (the pains behind the gaps), 3. The r/appledevelopers verification question, validated, 4. Apple, verified deltas, 5. Google Play and Android, verified deltas, 6. Regulation, verified deltas, 7. Process improvements shipped with this sweep, 8. Unverified, deliberately not encoded (+13 more)

### Community 27 - "monitor.py"
Cohesion: 0.14
Nodes (12): clean_xml_tag(), fetch_apple_rss(), generate_pull_request(), main(), match_announcement_to_tracks(), parse_rss_items(), print_text_report(), run_monitor() (+4 more)

### Community 28 - "Mandatory Verification Checklist"
Cohesion: 0.09
Nodes (21): 10. Legal Documents, 11. Support URL, 12. Privacy Policy, 13. Terms of Service, 14. Export Compliance & Encryption Declarations, 15. Cross-Platform Framework Coverage, 1. Permissions, 2. Privacy Disclosures (+13 more)

### Community 29 - "2. Android Privacy Compliance"
Cohesion: 0.09
Nodes (21): 1.1 Privacy Manifest (PrivacyInfo.xcprivacy), 1.2 Required Reason APIs, 1.3 App Tracking Transparency (ATT), 1.4 Privacy Nutrition Labels, 1. Apple Privacy Compliance, 2.1 Data Safety, 2.2 User Data Policy, 2.3 Advertising ID (+13 more)

### Community 30 - "json"
Cohesion: 0.16
Nodes (14): container(), events(), guard_of(), kimi_block(), kimi_entry(), kimi_hooks_taken(), kiro_entry(), manual_block() (+6 more)

### Community 31 - "monitor-privacy.py"
Cohesion: 0.14
Nodes (9): classify_announcements(), classify_source_and_verify(), generate_pull_request_draft(), host_matches(), main(), parse_rss_feed(), scan_codebase_for_privacy_signals(), source_host() (+1 more)

### Community 32 - "Automated Migration Recommendations & Implementation Tasks"
Cohesion: 0.10
Nodes (20): Automated Migration Recommendations & Implementation Tasks, Tasks for Accessibility requirements, Tasks for AI-generated content policies, Tasks for Android API deprecations, Tasks for Android Enterprise requirements, Tasks for Android permission model, Tasks for Background execution restrictions, Tasks for Data Safety section (+12 more)

### Community 33 - "Gaps these repositories surfaced, and what we adopted"
Cohesion: 0.10
Nodes (19): 1. App type specific checklists. ADOPTED, 2. macOS as a first class target. ADOPTED, 3. Pulling real App Store Connect metadata. ADOPTED as guidance, 4. Specific metadata rejection rules. ADOPTED into the taxonomy, 5. The user generated content 24 hour rule. ADOPTED, 6. Financial apps require a company developer account. ADOPTED, 7. New app versus update split. ADOPTED into the checklist, 8. Real rejection case studies. ADOPTED into the mistake patterns (+11 more)

### Community 34 - "Rules. Privacy and data"
Cohesion: 0.10
Nodes (20): ANDROID-ACCOUNT-DELETION-URL, APPLE-5.1.1-MISSING-PRIVACY-POLICY, APPLE-5.1.1-MISSING-USAGE-DESCRIPTION, APPLE-5.1.1-NO-ACCOUNT-DELETION, APPLE-5.1.1-PRE-PROMPT-ALLOW-BUTTON, APPLE-5.1.1-RESCIND-CONSENT-UNHANDLED, APPLE-5.1.1-UNNECESSARY-DATA, APPLE-5.1.1-VAGUE-PURPOSE-STRING (+12 more)

### Community 35 - "no-ai-attribution.yml"
Cohesion: 0.11
Nodes (17): no-ai-attribution.sh script, runs-on, steps, jobs, check, name, on, pull_request (+9 more)

### Community 36 - "env"
Cohesion: 0.11
Nodes (18): AUTHOR, AUTHOR_TYPE, GH_TOKEN, PR, REPO, runs-on, steps, jobs (+10 more)

### Community 37 - "The eight root cause patterns"
Cohesion: 0.11
Nodes (18): 1. The invisible feature, 2. The declaration mismatch, 3. The payment shortcut, 4. The thin wrapper, 5. The spam signature, 6. The permission grab, 7. The missing exit, 8. The compounding resubmit (+10 more)

### Community 38 - "subprocess"
Cohesion: 0.14
Nodes (7): check_gold(), main(), run_case(), run_hook(), run_plugin(), sample_app(), RegisterScope

### Community 39 - "monitor-regulatory.py"
Cohesion: 0.16
Nodes (9): classify_source_and_verify(), generate_pull_request(), host_matches(), main(), match_announcement_to_tracks(), print_text_report(), run_monitor(), scan_target_repo() (+1 more)

### Community 40 - "Code of Conduct"
Cohesion: 0.12
Nodes (15): Attribution, Code of Conduct, Enforcement, Our pledge, Scope, The short version, What good participation looks like here, What is not acceptable (+7 more)

### Community 42 - "Advanced and 2026 Enforcement Layer"
Cohesion: 0.13
Nodes (15): 10. Android specifics the base map underweights, 11. Ratings, reviews, and metadata integrity, 12. Account deletion must truly delete, 13. Enterprise distribution and account blast radius, 14. Caveats and verification, 1. Apple upload time enforcement (the modern first wall), 2. Pre review account preconditions (you cannot even submit), 3. In app purchase and payments depth (+7 more)

### Community 43 - "Policy categories and what triggers enforcement"
Cohesion: 0.13
Nodes (15): 2026 policy rounds you must act on (verified 5 September 2026, updated 27 November 2026), Families and Designed for Families, Google Play Developer Program Policies. Rejection Map, Impersonation and intellectual property, Malware and mobile unwanted software, Monetization and ads, Policy categories and what triggers enforcement, Privacy, deception, and device abuse (+7 more)

### Community 44 - "Pre Submission Checklist"
Cohesion: 0.13
Nodes (15): Account and program readiness (added September 2026), Apple specific, EU specific (legal layer, if the app reaches EU users), Global specific (USA and other markets, if the app reaches those users), Google Play specific, Metadata and listing, Mobile Security and Best Practices, Monetization (+7 more)

### Community 45 - "install.sh"
Cohesion: 0.34
Nodes (14): ASC_MATCHER, do_install(), do_uninstall(), fail(), good(), have(), manual_block(), registered_cmd() (+6 more)

### Community 46 - "shown"
Cohesion: 0.32
Nodes (12): check_hooks(), check_kimi(), check_kiro(), check_plugin(), fail(), note(), ok(), payload_for() (+4 more)

### Community 47 - "monitor-android.py"
Cohesion: 0.18
Nodes (6): classify_announcements(), generate_pull_request_draft(), main(), parse_rss_feed(), scan_codebase_for_android_signals(), update_documentation_report()

### Community 48 - "sys"
Cohesion: 0.18
Nodes (6): classify_announcements(), generate_pull_request_draft(), main(), parse_rss_feed(), scan_codebase_for_security_signals(), update_documentation_report()

### Community 50 - "Fleet Sweep and the Waiver Ledger"
Cohesion: 0.14
Nodes (12): Fleet Sweep and the Waiver Ledger, From install to first verdict, Outputs for CI, Waive a reviewed false positive, What it does not do, What you get, Add or change a requirement, From install to first answer (+4 more)

### Community 51 - "os"
Cohesion: 0.24
Nodes (9): categorize(), esc(), load_recipes(), write_by_app_type(), write_index(), write_rules(), format_sections(), load_deadlines() (+1 more)

### Community 52 - "unregister"
Cohesion: 0.18
Nodes (9): hook_cmd(), kimi_bounds(), kiro_is_ours(), legacy_plugin(), load_json(), owned_plugin(), unregister(), unregister_kiro() (+1 more)

### Community 53 - "install-harness-test.sh script"
Cohesion: 0.31
Nodes (13): bad(), cfg(), count(), crun(), fresh(), gdir(), kiro_get(), kiro_set() (+5 more)

### Community 54 - "validate.py"
Cohesion: 0.23
Nodes (8): check_versions(), finish(), main(), parse_day(), validate_date(), validate_deadline_dates(), validate_provenance(), validate_section_paths()

### Community 55 - "Rejection Map by App Type"
Cohesion: 0.15
Nodes (12): AI and generative apps, Crypto, finance, and trading, Games, Google Play, Health, fitness, and medical, Kids category and families, macOS and the Mac App Store, Rejection Map by App Type (+4 more)

### Community 56 - "Rules. Metadata and store listing"
Cohesion: 0.15
Nodes (12): APPLE-2.3.14-CREATIVE-ASSET-CONTENT, APPLE-2.3.4-DEVICE-FRAMES-PREVIEW, APPLE-2.3.6-SOCIAL-MEDIA-DECLARATION, APPLE-2.3-AGE-RATING-2026, APPLE-2.3-CROSS-PLATFORM-REFERENCE, APPLE-2.3-FUTURE-FUNCTIONALITY, APPLE-2.3-NEGATIVE-APPLE-SENTIMENT, APPLE-5.2.5-APPLE-DEVICE-IMAGE (+4 more)

### Community 57 - "Rules. Payments, in app purchase, subscriptions"
Cohesion: 0.15
Nodes (12): ANDROID-RESTORE-CREDENTIALS-REQUIRED, APPLE-3.1.1-EXTERNAL-LINK-REGION-GATING, APPLE-3.1.1-EXTERNAL-PAYMENT, APPLE-3.1.2-MISLEADING-PRICING, APPLE-GAMBLING-BRAZIL-LICENSE, APPLE-RESTORE-PURCHASES-MISSING, BOTH-LOOTBOX-ODDS, BOTH-SUBSCRIPTION-HARD-CANCEL (+4 more)

### Community 58 - "Contributing"
Cohesion: 0.17
Nodes (12): Contributing, Core Guidelines and Pull Request Rules, Cutting a release, How to add a rejection pattern, How to fix a wrong citation, License, Pull request checklist, Source Hierarchy and Trust Priorities (+4 more)

### Community 59 - "fleet-sweep-test.sh"
Cohesion: 0.27
Nodes (11): app(), bad(), fleet(), FLEET_SWEEP_GUARD, FLEET_SWEEP_TEST_TODAY, FLEET_SWEEP_TESTING, has(), ok() (+3 more)

### Community 60 - "uninstall"
Cohesion: 0.35
Nodes (9): command_text(), copy_payload(), main(), read_guards(), read_owners(), skill_dir(), uninstall(), write_guards() (+1 more)

### Community 61 - "How to run it"
Cohesion: 0.18
Nodes (10): App Store Compliance Audit, How to run it, Output contract, Step 1. Locate the project and the reference, Step 2. Run the automated scan, Step 3. Run the human checks the scanner cannot see, Step 4. Produce the fix plan, Step 5. If the app was already rejected (+2 more)

### Community 62 - "Cross-Platform Framework Coverage"
Cohesion: 0.18
Nodes (10): Cross-Platform Framework Coverage, Detection, Flutter checks, Ionic / Capacitor / Cordova checks, Known gaps (found in review, not yet fixed), React Native / Expo checks, Submission commands the guard recognizes, The honest limit (+2 more)

### Community 63 - "ruling-register-test.sh"
Cohesion: 0.29
Nodes (10): att(), bad(), fleet(), FLEET_SWEEP_GUARD, FLEET_SWEEP_TEST_TODAY, FLEET_SWEEP_TESTING, has(), ok() (+2 more)

### Community 64 - "argparse"
Cohesion: 0.33
Nodes (5): load_deadlines(), main(), other_store(), platform_set(), print_brief()

### Community 65 - "updates"
Cohesion: 0.20
Nodes (9): prefix, interval, updates, commit-message, directory, open-pull-requests-limit, package-ecosystem, schedule (+1 more)

### Community 66 - "verify-citations.py"
Cohesion: 0.36
Nodes (6): collect_urls(), fetch(), fingerprint(), host_of(), main(), trust_of()

### Community 67 - "home"
Cohesion: 0.27
Nodes (6): copilot_dir(), has_hooks_key(), home(), kimi_dir(), layout(), qwen_dir()

### Community 68 - "install-test.sh script"
Cohesion: 0.38
Nodes (9): bad(), bash_entries(), fresh(), hooks(), mkasync(), noasync(), ok(), run() (+1 more)

### Community 69 - "Apple App Store Review Guidelines. Rejection Map"
Cohesion: 0.22
Nodes (9): 2026 changes you must act on, Apple App Store Review Guidelines. Rejection Map, Ranked reality (where rejections actually come from), Section 1. Safety, Section 2. Performance, Section 3. Business, Section 4. Design, Section 5. Legal (+1 more)

### Community 70 - "Credits and Sources"
Cohesion: 0.19
Nodes (7): Credits and Sources, People who contributed, Primary canonical sources, Repositories we learned from, Tools and references we point at, For an app update, Review Notes Template

### Community 71 - "Beyond Apple and Google. Other App Stores and the Patterns Worth Adopting"
Cohesion: 0.22
Nodes (9): Amazon Appstore, Beyond Apple and Google. Other App Stores and the Patterns Worth Adopting, How this feeds the guard, Huawei AppGallery, Microsoft Store, RuStore (Russia), Samsung Galaxy Store, The Chinese Android stores (Huawei, Tencent, Xiaomi, OPPO, vivo) (+1 more)

### Community 72 - "What the scan proves, and what it cannot"
Cohesion: 0.22
Nodes (9): 1. The two halves of being ready, 2. How current are the rules, 3. Both stores, at similar depth, 4. Guideline 4.3 spam and 4.2 minimum functionality, honestly, 5. Rejections people reported, and whether this catches them, 6. A clear scan is not an approval, 7. When the guard runs, and what its exit code means, 8. Is it safe to run (+1 more)

### Community 73 - "ci.yml"
Cohesion: 0.28
Nodes (6): name, bad(), ok(), metadata-audit-test.sh script, pull-metadata-test.sh script, run-monitor-tests.sh script

### Community 74 - "steps"
Cohesion: 0.22
Nodes (9): jobs, validate, name, run, uses, with, runs-on, steps (+1 more)

### Community 75 - "re"
Cohesion: 0.44
Nodes (6): anchors(), check_file(), flags_of(), main(), markdown_files(), slug()

### Community 76 - "pull-metadata-test.sh"
Cohesion: 0.22
Nodes (8): APP_ID, CALLS, DIR, GOOGLE_ACCESS_TOKEN, HOME, PACKAGE_NAME, PATH, VERSION

### Community 78 - "Open Source Patterns. What the Community Already Codified"
Cohesion: 0.25
Nodes (7): Community rejection pattern repositories worth mining, fastlane precheck. The open source metadata rule set, Google Play pre-launch report. The built in open check, How to use this with fastlane, Open Source Patterns. What the Community Already Codified, The Android side. Google's own and open source tooling, What we adopted into the guard

### Community 79 - "PULL_REQUEST_TEMPLATE.md"
Cohesion: 0.25
Nodes (7): Anything a reviewer should look at first, Checks I ran, Declarations, Sources, What still fires, What this changes, Why

### Community 80 - "Rules. Design and login"
Cohesion: 0.25
Nodes (7): APPLE-4.0-SIWA-RELAY-DOMAIN, APPLE-4.0-SIWA-UX, APPLE-4.2-WEB-WRAPPER, APPLE-4.8-SOCIAL-LOGIN-ONLY, APPLE-ASCAPI-AGERATING-ENDPOINT-REMOVED, IONIC-4.2-THIN-WRAPPER, Rules. Design and login

### Community 81 - "App Store and Google Play compliance questions"
Cohesion: 0.29
Nodes (6): App Store and Google Play compliance questions, Fix recipes (107), Guides (360), Ideas (30), Questions and answers (712), Regulatory deadlines (93)

### Community 82 - "tooling-bug.md"
Cohesion: 0.29
Nodes (6): Environment, What it printed, What you expected instead, What you ran, Which kind of problem, Which script

### Community 83 - "validate-privacy-manifest.py"
Cohesion: 0.52
Nodes (4): check(), main(), _rec(), _validate()

### Community 84 - "App Store and Google Play rejection playbook"
Cohesion: 0.33
Nodes (6): App Store and Google Play rejection playbook, Frequently asked questions, Laws and deadlines, Privacy, security and payments, Run the guard, Start here

### Community 85 - "Mobile Security Requirements and Best Practices (2026)"
Cohesion: 0.33
Nodes (6): 10.1 Overview, 10.2 Secure Implementation Recommendations, 10. Exported Activities (Android Specific), 1.1 Overview, 1. Secure Storage, Mobile Security Requirements and Best Practices (2026)

### Community 86 - "Global Regulatory Compliance Timeline"
Cohesion: 0.33
Nodes (5): Active and Approaching Compliance Warnings, Active / Overdue Deadlines (Action Required), Approaching Deadlines (Within 90 Days), Full Chronological Timeline, Global Regulatory Compliance Timeline

### Community 87 - "citation-problem.md"
Cohesion: 0.33
Nodes (5): Source, Type of problem, What it currently says, What it should say, Where it is

### Community 88 - "Rules. Safety and user generated content"
Cohesion: 0.33
Nodes (5): APPLE-1.2-UGC-24H-ACTION, APPLE-5-TRAFFICKING-CHILD-EXPLOITATION, BOTH-AI-GENERATED-CONTENT, BOTH-GPSR-COMPLIANCE-MISSING, Rules. Safety and user generated content

### Community 89 - "check-docs-test.sh script"
Cohesion: 0.80
Nodes (5): bad(), expect_fail(), ok(), run(), check-docs-test.sh script

### Community 90 - "monitor-ai-policy-test.sh"
Cohesion: 0.67
Nodes (4): bad(), feed_case(), ok(), monitor-ai-policy-test.sh script

### Community 91 - "monitor-privacy-test.sh"
Cohesion: 0.53
Nodes (4): bad(), has_emojis(), ok(), monitor-privacy-test.sh script

### Community 93 - "Latest Monitored Policy Changes"
Cohesion: 0.40
Nodes (4): AI Policy Monitoring & Compliance Report, Latest Monitored Policy Changes, Sample. Apple App Review Guidelines, generative AI section (illustrative) (Apple), Sample. Google Play generative AI content policy (illustrative) (Google Play)

### Community 94 - "Loot Box and Gambling Matrix by Country"
Cohesion: 0.40
Nodes (4): How to use this, Loot Box and Gambling Matrix by Country, Loot box and paid random reward positions, Real money gambling and adjacent categories

### Community 95 - "pattern-contribution.md"
Cohesion: 0.40
Nodes (4): Source, The fix, The rejection, The trigger

### Community 96 - "on"
Cohesion: 0.40
Nodes (5): on, pull_request, push, branches, branches

### Community 97 - "accessibility-audit-test.sh"
Cohesion: 0.60
Nodes (3): bad(), ok(), accessibility-audit-test.sh script

### Community 98 - "monitor-android-test.sh"
Cohesion: 0.60
Nodes (3): bad(), ok(), monitor-android-test.sh script

### Community 99 - "monitor-security-test.sh"
Cohesion: 0.60
Nodes (3): bad(), ok(), monitor-security-test.sh script

### Community 100 - "validate-privacy-manifest-test.sh script"
Cohesion: 0.70
Nodes (4): bad(), ok(), validate-privacy-manifest-test.sh script, write_manifest()

### Community 101 - "verify-citations-test.sh script"
Cohesion: 0.70
Nodes (4): bad(), net_up(), ok(), verify-citations-test.sh script

### Community 102 - "App Store Audit"
Cohesion: 0.50
Nodes (3): App Store Audit, Reference, What to do

### Community 103 - "References"
Cohesion: 0.50
Nodes (4): Guidelines by app type, How an AI agent should use this, References, Rules by category

### Community 104 - "deadline-checker-test.sh script"
Cohesion: 0.83
Nodes (3): check(), ncheck(), deadline-checker-test.sh script

### Community 105 - "monitor-no-write-test.sh"
Cohesion: 0.83
Nodes (3): bad(), ok(), monitor-no-write-test.sh script

### Community 106 - "monitor-test.sh"
Cohesion: 0.83
Nodes (3): bad(), ok(), monitor-test.sh script

### Community 107 - "release-audit-test.sh script"
Cohesion: 0.83
Nodes (3): bad(), ok(), release-audit-test.sh script

### Community 108 - "11. Intent Filters (Android Specific)"
Cohesion: 0.67
Nodes (3): 11.1 Overview, 11.2 Secure Implementation Recommendations, 11. Intent Filters (Android Specific)

### Community 109 - "12. Deep Links"
Cohesion: 0.67
Nodes (3): 12.1 Overview, 12.2 Secure Implementation Recommendations, 12. Deep Links

### Community 110 - "13. Universal Links (iOS Specific)"
Cohesion: 0.67
Nodes (3): 13.1 Overview, 13.2 Secure Implementation Recommendations, 13. Universal Links (iOS Specific)

### Community 111 - "14. App Links (Android Specific)"
Cohesion: 0.67
Nodes (3): 14.1 Overview, 14.2 Secure Implementation Recommendations, 14. App Links (Android Specific)

### Community 112 - "15. Authentication Flows"
Cohesion: 0.67
Nodes (3): 15.1 Overview, 15.2 Secure Implementation Recommendations, 15. Authentication Flows

### Community 113 - "16. Session Handling"
Cohesion: 0.67
Nodes (3): 16.1 Overview, 16.2 Secure Implementation Recommendations, 16. Session Handling

### Community 114 - "17. Token Storage"
Cohesion: 0.67
Nodes (3): 17.1 Overview, 17.2 Secure Implementation Recommendations, 17. Token Storage

### Community 115 - "1.2 Platform Implementation & Best Practices"
Cohesion: 0.67
Nodes (3): 1.2 Platform Implementation & Best Practices, Android: Secure Storage, iOS: Secure Storage

### Community 116 - "2. Keychain (iOS Specific)"
Cohesion: 0.67
Nodes (3): 2.1 Overview, 2.2 Secure Implementation Recommendations, 2. Keychain (iOS Specific)

### Community 117 - "3. Android Keystore (Android Specific)"
Cohesion: 0.67
Nodes (3): 3.1 Overview, 3.2 Secure Implementation Recommendations, 3. Android Keystore (Android Specific)

### Community 118 - "4. Biometric Authentication"
Cohesion: 0.67
Nodes (3): 4.1 Overview, 4.2 Secure Implementation Recommendations, 4. Biometric Authentication

### Community 119 - "5. Certificate Pinning"
Cohesion: 0.67
Nodes (3): 5.1 Overview, 5.2 Secure Implementation Recommendations, 5. Certificate Pinning

### Community 120 - "6. Jailbreak Detection (iOS)"
Cohesion: 0.67
Nodes (3): 6.1 Overview, 6.2 Secure Implementation Recommendations, 6. Jailbreak Detection (iOS)

### Community 121 - "7. Root Detection (Android)"
Cohesion: 0.67
Nodes (3): 7.1 Overview, 7.2 Secure Implementation Recommendations, 7. Root Detection (Android)

### Community 122 - "8. SSL Configuration"
Cohesion: 0.67
Nodes (3): 8.1 Overview, 8.2 Secure Implementation Recommendations, 8. SSL Configuration

### Community 123 - "9. Backup Rules"
Cohesion: 0.67
Nodes (3): 9.1 Overview, 9.2 Secure Implementation Recommendations, 9. Backup Rules

## Knowledge Gaps
- **15 isolated node(s):** `FLEET_SWEEP_TESTING`, `FLEET_SWEEP_TEST_TODAY`, `FLEET_SWEEP_GUARD`, `ASC_MATCHER`, `PATH` (+10 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1140 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **9 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `App Store Compliance Playbook` connect `App Store Compliance Playbook` to `index.md`?**
  _High betweenness centrality (0.271) - this node is a cross-community bridge._
- **What connects `FLEET_SWEEP_TESTING`, `FLEET_SWEEP_TEST_TODAY`, `FLEET_SWEEP_GUARD` to the rest of the system?**
  _15 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Detailed Compliance Records` be split into smaller, more focused modules?**
  _Cohesion score 0.01694915254237288 - nodes in this community are weakly interconnected._
- **Why does `What is inside` connect `App Store Compliance Playbook` to `uninstall`?**
  _High betweenness centrality (0.267) - this node is a cross-community bridge._
- **Should `app-store-compliance-guard-test.sh` be split into smaller, more focused modules?**
  _Cohesion score 0.06354642313546423 - nodes in this community are weakly interconnected._
- **Why does `uninstall()` connect `uninstall` to `shown`, `os`, `unregister`, `install_harness.py`, `App Store Compliance Playbook`?**
  _High betweenness centrality (0.266) - this node is a cross-community bridge._
- **Should `app-store-compliance-guard.sh` be split into smaller, more focused modules?**
  _Cohesion score 0.08087431693989071 - nodes in this community are weakly interconnected._