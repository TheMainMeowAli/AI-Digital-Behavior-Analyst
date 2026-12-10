DATABASE_SCHEMA.md

AI Digital Behavior Analyst

Version: 1.1
Status: Approved
Database: SQLite + Android Room
Architecture: Repository + MVVM

---

1. Purpose

This document defines the local database schema for AI Digital Behavior Analyst.

The database must support:

- Persistent collection of Android usage data.
- Reliable event processing and deduplication.
- Recovery after process termination and device reboot.
- Session reconstruction.
- Daily and long-term statistical aggregation.
- Data quality monitoring.
- Optional AI-powered behavioral analysis.
- Privacy-first local data management.

The local database is the source of truth. External AI services must never be treated as the authoritative source of usage statistics.

2. Technical Principles

Component| Technology
Database| SQLite
Persistence| Android Room
Language| Kotlin
Timestamp| Unix epoch milliseconds
Timezone| Java ZoneId
Data access| Repository pattern
Architecture| MVVM
AI| Optional external API

Core principles:

1. All collected data must first be stored locally.
2. AI must interpret calculated statistics, not invent or modify them.
3. Core functionality must work without internet access.
4. Database operations must support recovery and idempotent processing.
5. Aggregated statistics must survive temporary event deletion.
6. All status fields must use explicitly defined values.
7. Nullable database fields must be represented by nullable Kotlin types.

3. Apps

Stores information about installed or observed applications.

Field| SQLite Type| Nullable| Description
package_name| TEXT| No| Unique package identifier
app_name| TEXT| No| Display name
category| TEXT| No| Application category
category_source| TEXT| No| Classification source
is_system_app| INTEGER| No| 0 or 1
first_seen_ms| INTEGER| No| First observation
last_seen_ms| INTEGER| No| Last observation
manually_categorized| INTEGER| No| 0 or 1

Primary Key: "package_name"

Room maps INTEGER values 0/1 to Kotlin Boolean.

Application categorization should work offline using an internal mapping, manual user classification, and an Uncategorized fallback.

4. StagedEvents

Temporarily stores collected Android UsageEvents before processing.

Field| SQLite Type| Nullable| Description
id| INTEGER| No| Internal identifier
event_fingerprint| TEXT| No| Event fingerprint
event_timestamp_ms| INTEGER| No| Event timestamp
package_name| TEXT| No| Application package
class_name| TEXT| Yes| Class name, if available
event_type| INTEGER| No| Android event type
instance_id| INTEGER| Yes| Instance identifier, if available
processing_state| TEXT| No| Processing state
received_at_ms| INTEGER| No| Collection timestamp

Primary Key: "id"

Unique Constraint: "(event_fingerprint, event_timestamp_ms)"

Indexes:

- "event_timestamp_ms"
- "processing_state"

Fingerprint generation should use available event attributes, such as package name, class name, event type, timestamp, and instance ID.

This mechanism reduces duplicate processing but does not mathematically guarantee unique event identity.

Processing states:

- "PENDING"
- "PROCESSED"
- "FAILED"

5. UsageSessions

Stores reconstructed application usage sessions.

Field| SQLite Type| Nullable| Description
session_id| TEXT| No| Unique session identifier
package_name| TEXT| No| Application package
start_ms| INTEGER| No| Session start
end_ms| INTEGER| Yes| Session end
duration_ms| INTEGER| Yes| Calculated duration
status| TEXT| No| Session status
confidence| TEXT| No| Confidence level
last_event_ms| INTEGER| No| Last related event

Primary Key: "session_id"

Allowed status values:

- "OPEN"
- "CLOSED"
- "PARTIAL"
- "RECOVERED"

Allowed confidence values:

- "HIGH"
- "MEDIUM"
- "LOW"
- "UNKNOWN"

Open sessions must be recoverable after process termination or device reboot.

For OPEN sessions, "end_ms" and "duration_ms" may remain NULL until a valid closing or recovery decision is made.

Session processing rules are defined separately in "SESSION_PROCESSING.md".

6. DailyAppUsage

Stores daily usage statistics for each application.

Field| SQLite Type| Nullable| Description
date| TEXT| No| Local calendar date
package_name| TEXT| No| Application package
total_duration_ms| INTEGER| No| Total usage duration
session_count| INTEGER| No| Number of sessions
first_usage_ms| INTEGER| No| First usage timestamp
last_usage_ms| INTEGER| No| Last usage timestamp
background_duration_ms| INTEGER| Yes| Background duration, if reliably calculated

Composite Primary Key: "(date, package_name)"

An additional index on "(package_name, date)" supports application-specific historical queries.

7. DailySummary

Stores daily aggregated statistics.

Field| SQLite Type| Nullable| Description
date| TEXT| No| Local calendar date
timezone_id| TEXT| No| Timezone identifier
day_start_ms| INTEGER| No| Start of local day
day_end_ms| INTEGER| No| End of local day
total_screen_usage_ms| INTEGER| No| Calculated usage duration
total_sessions| INTEGER| No| Number of sessions
total_unlocks| INTEGER| No| Reliably identifiable unlocks
app_switch_count| INTEGER| No| Calculated application switches
night_usage_ms| INTEGER| No| Usage during defined night period
data_quality_status| TEXT| No| Data quality status
last_calculated_ms| INTEGER| No| Last calculation time
calculation_version| INTEGER| No| Aggregation algorithm version

Primary Key: "date"

Allowed data quality values:

- "GOOD"
- "DEGRADED"
- "INCOMPLETE"
- "UNKNOWN"

Rules:

1. Each date represents one local calendar day under the selected timezone policy.
2. "day_start_ms" and "day_end_ms" explicitly define its boundaries.
3. Days may have 23 or 25 hours because of daylight-saving transitions.
4. Timezone changes require recalculation of affected dates and updating existing records rather than creating duplicate date records.
5. Unlock statistics must not be presented as reliable until validated on the target device.

8. ProcessingCheckpoint

Stores processing progress and recovery information.

Field| SQLite Type| Nullable| Description
collector_id| TEXT| No| Unique collector identifier
last_processed_timestamp_ms| INTEGER| No| Last safely processed timestamp
last_successful_sync_ms| INTEGER| Yes| Last successful synchronization
boot_session_id| TEXT| Yes| Device boot session identifier
timezone_id| TEXT| No| Current timezone
updated_at_ms| INTEGER| No| Last update timestamp

Primary Key: "collector_id"

The initial implementation uses a stable collector identifier. If additional independent collectors are introduced, each must have its own checkpoint.

A checkpoint must only advance after the corresponding data has been safely persisted.

9. DataQualityReport

Stores detected data quality issues.

Field| SQLite Type| Nullable| Description
report_id| TEXT| No| Unique report identifier
date| TEXT| No| Related local date
issue_type| TEXT| No| Issue classification
severity| TEXT| No| Severity
description| TEXT| No| Issue details
detected_at_ms| INTEGER| No| Detection timestamp
resolved| INTEGER| No| 0 or 1
resolved_at_ms| INTEGER| Yes| Resolution timestamp

Primary Key: "report_id"

Multiple reports with the same date and issue type are permitted.

No unique constraint is applied to "(date, issue_type)", because the same issue may occur multiple times or have independent instances.

Allowed severity values:

- "INFO"
- "WARNING"
- "ERROR"
- "CRITICAL"

10. AIReports

Stores AI-generated behavioral reports.

Field| SQLite Type| Nullable| Description
id| INTEGER| No| Internal identifier
period_start| TEXT| No| Report period start
period_end| TEXT| No| Report period end
generated_at_ms| INTEGER| No| Generation timestamp
provider| TEXT| No| AI provider
model| TEXT| No| AI model
input_version| INTEGER| No| Input contract version
report_content| TEXT| No| Generated report
status| TEXT| No| Generation status

Primary Key: "id"

Allowed status values:

- "PENDING"
- "GENERATING"
- "COMPLETED"
- "FAILED"

AI reports must remain distinguishable from locally calculated statistics.

11. Privacy and AI Data Transmission

AI is an optional feature.

The agreed policy is:

1. The application must operate without AI or internet access.
2. External transmission is disabled until the user explicitly enables AI and approves the relevant data-sharing disclosure.
3. When AI is enabled, actual application display names are included in the report input, according to the user's selected "all" policy.
4. The user must be able to disable AI and stop future transmissions.
5. No message content, contacts, passwords, banking details, notification contents, or authentication codes are collected or transmitted.
6. Only information necessary for usage analysis may be transmitted.
7. API credentials must not be embedded as reusable secrets in the application APK or public repository.

12. Data Retention Policy

Data| Retention
UsageSessions| 180 days
StagedEvents| Up to 30 days
DailyAppUsage| Unlimited
DailySummary| Unlimited
DataQualityReport| Long-term
AIReports| Long-term, user-controllable

StagedEvents cleanup rules:

1. "PROCESSED" events may be deleted before 30 days after successful persistence and validation of their processing results.
2. "PENDING" and "FAILED" events must not be deleted merely because they are old.
3. Unresolved events require a separate recovery or error-handling policy.
4. The 30-day retention period is a maximum retention window for safely removable temporary events, not an unconditional deletion deadline.
5. Cleanup must never delete or invalidate aggregated statistics.

13. Transaction and Idempotency Rules

Processing must be recoverable and resistant to duplicate events.

A processing cycle must account for:

1. Event insertion and deduplication.
2. Session state updates.
3. Daily aggregation updates.
4. Data quality reporting.
5. Checkpoint advancement.

Related changes should use SQLite transactions where atomicity is required.

The checkpoint must not advance before the corresponding source data and required processing state have been safely persisted.

If aggregation is performed separately, it must be versioned and recoverable so interrupted calculations can be repeated safely.

14. Indexes

Recommended indexes:

- "StagedEvents(event_timestamp_ms)"
- "StagedEvents(processing_state)"
- "UsageSessions(package_name, start_ms)"
- "UsageSessions(start_ms, end_ms)"
- "DailyAppUsage(date)"
- "DailyAppUsage(package_name, date)"
- "DataQualityReport(date)"
- "AIReports(period_start, period_end)"

SQLite automatically creates an index for the composite primary key "(date, package_name)".

15. Migration Strategy

All schema changes must use versioned Room migrations.

Requirements:

- Preserve existing user data.
- Avoid destructive migrations.
- Test migrations from previous database versions.
- Support recalculation when aggregation algorithms change.
- Validate schema integrity after migration.

16. Room Implementation Notes

The following implementation conventions must be applied:

1. "StagedEvents.id" must use an auto-generated INTEGER primary key.
2. "AIReports.id" must use an auto-generated INTEGER primary key.
3. Nullable database fields must use nullable Kotlin types.
4. Boolean fields stored as SQLite INTEGER must use Room Boolean mapping.
5. Unique constraints and indexes must be declared explicitly in Room entities.
6. Database insertion and update operations must use appropriate conflict strategies, such as "OnConflictStrategy.IGNORE" for deduplication and "OnConflictStrategy.REPLACE" or explicit upsert logic where appropriate.
7. Upsert behavior must preserve the intended data integrity and must not silently overwrite unrelated records.

Example primary key convention:

"@PrimaryKey(autoGenerate = true)"

This convention applies to the integer primary keys in "StagedEvents" and "AIReports".

17. Related Documents

- "SESSION_PROCESSING.md"
- "DATA_COLLECTION.md"
- "DATA_QUALITY.md"
- "AI_ANALYSIS_CONTRACT.md"
- "PRIVACY_POLICY.md"
- "APP_ARCHITECTURE.md"

---

Review Status: Approved
Document Version: 1.1
