# Schema inventory (generated 28/12/2026 from apps/api/migrations, Up sections only)

Private note, git-ignored. Columns and keys of every CREATE TABLE; seed migrations listed by name.

## 0001_outbox_events.sql
```sql
CREATE TABLE outbox_events (
    id              BINARY(16)        NOT NULL,
    aggregate_type  VARCHAR(64)       NOT NULL,
    aggregate_id    BINARY(16)        NOT NULL,
    event_type      VARCHAR(100)      NOT NULL,
    event_version   SMALLINT UNSIGNED NOT NULL,
    payload         JSON              NOT NULL,
    created_at      DATETIME(3)       NOT NULL,
    published_at    DATETIME(3)       NULL,
    attempts        SMALLINT UNSIGNED NOT NULL DEFAULT 0,
    PRIMARY KEY (id),
    KEY idx_outbox_events_relay (published_at, id),
    KEY idx_outbox_events_aggregate (aggregate_type, aggregate_id, id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0002_idempotency_keys.sql
```sql
CREATE TABLE idempotency_keys (
    scope             VARCHAR(128)      NOT NULL,
    key_hash          BINARY(32)        NOT NULL,
    request_hash      BINARY(32)        NOT NULL,
    response_status   SMALLINT UNSIGNED NULL,
    response_body_ref VARCHAR(512)      NULL,
    created_at        DATETIME(3)       NOT NULL,
    expires_at        DATETIME(3)       NOT NULL,
    PRIMARY KEY (scope, key_hash),
    KEY idx_idempotency_keys_expires (expires_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0003_number_counters.sql
```sql
CREATE TABLE number_counters (
    counter_type VARCHAR(48)     NOT NULL,
    scope        VARCHAR(32)     NOT NULL DEFAULT '',
    next_value   BIGINT UNSIGNED NOT NULL,
    updated_at   DATETIME(3)     NOT NULL,
    PRIMARY KEY (counter_type, scope)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0004_audit_log.sql
```sql
CREATE TABLE audit_log (
    id            BINARY(16)       NOT NULL,
    created_at    DATETIME(3)      NOT NULL,
    actor_type    VARCHAR(24)      NOT NULL,
    actor_id      BINARY(16)       NULL,
    action        VARCHAR(64)      NOT NULL,
    entity_type   VARCHAR(64)      NOT NULL,
    entity_id     BINARY(16)       NULL,
    request_id    VARCHAR(64)      NULL,
    before_json   JSON             NULL,
    after_json    JSON             NULL,
    chain_seq     BIGINT UNSIGNED  NOT NULL,
    hash_version  TINYINT UNSIGNED NOT NULL,
    prev_hash     BINARY(32)       NOT NULL,
    row_hash      BINARY(32)       NOT NULL,
    PRIMARY KEY (id, created_at),
    KEY idx_audit_log_entity (entity_type, entity_id, created_at, id),
    KEY idx_audit_log_actor (actor_id, created_at, id),
    KEY idx_audit_log_chain (chain_seq)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
```

## 0005_outbox_next_attempt_at.sql

First statement: `ALTER TABLE outbox_events`

## 0006_outbox_due_index.sql

First statement: `ALTER TABLE outbox_events`

## 0007_scheduler_job_slots.sql
```sql
CREATE TABLE scheduler_job_slots (
    job_name   VARCHAR(64) NOT NULL,
    slot_at    DATETIME(3) NOT NULL,
    created_at DATETIME(3) NOT NULL,
    PRIMARY KEY (job_name, slot_at),
    KEY idx_scheduler_job_slots_slot (slot_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0009_audit_log_read_indexes.sql

First statement: `ALTER TABLE audit_log`

## 0100_identity_roles.sql
```sql
CREATE TABLE roles (
    id          BINARY(16)   NOT NULL,
    code        VARCHAR(48)  NOT NULL,
    name        VARCHAR(80)  NOT NULL,
    description VARCHAR(255) NOT NULL DEFAULT '',
    audience    VARCHAR(16)  NOT NULL,
    is_system   TINYINT(1)   NOT NULL DEFAULT 0,
    status      VARCHAR(16)  NOT NULL DEFAULT 'active',
    created_at  DATETIME(3)  NOT NULL,
    updated_at  DATETIME(3)  NOT NULL,
    version     INT          NOT NULL DEFAULT 1,
    PRIMARY KEY (id),
    UNIQUE KEY uq_roles_code (code),
    CONSTRAINT ck_roles_audience CHECK (audience IN ('staff', 'customer')),
    CONSTRAINT ck_roles_status CHECK (status IN ('active', 'retired'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0101_identity_permissions.sql
```sql
CREATE TABLE permissions (
    id            BINARY(16)   NOT NULL,
    code          VARCHAR(64)  NOT NULL,
    module        VARCHAR(32)  NOT NULL,
    description   VARCHAR(255) NOT NULL DEFAULT '',
    audience      VARCHAR(16)  NOT NULL,
    is_sensitive  TINYINT(1)   NOT NULL DEFAULT 0,
    scopes        VARCHAR(64)  NOT NULL DEFAULT 'all',
    deprecated_at DATETIME(3)  NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_permissions_code (code),
    CONSTRAINT ck_permissions_audience CHECK (audience IN ('staff', 'customer'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0102_identity_role_permissions.sql
```sql
CREATE TABLE role_permissions (
    role_id       BINARY(16)  NOT NULL,
    permission_id BINARY(16)  NOT NULL,
    scope         VARCHAR(16) NOT NULL DEFAULT 'all',
    PRIMARY KEY (role_id, permission_id),
    KEY ix_rp_permission (permission_id, role_id),
    CONSTRAINT fk_rp_role FOREIGN KEY (role_id) REFERENCES roles (id),
    CONSTRAINT fk_rp_permission FOREIGN KEY (permission_id) REFERENCES permissions (id),
    CONSTRAINT ck_rp_scope CHECK (scope IN ('all', 'assigned', 'own', 'customer'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0103_identity_users.sql
```sql
CREATE TABLE users (
    id                   BINARY(16)        NOT NULL,
    user_type            VARCHAR(16)       NOT NULL,
    customer_id          BINARY(16)        NULL,
    role_id              BINARY(16)        NOT NULL,
    email_enc            VARBINARY(512)    NOT NULL,
    email_bidx           BINARY(32)        NOT NULL,
    key_ver              SMALLINT UNSIGNED NOT NULL,
    bidx_ver             SMALLINT UNSIGNED NOT NULL,
    password_hash        VARCHAR(255)      NULL,
    password_changed_at  DATETIME(3)       NULL,
    must_change_password TINYINT(1)        NOT NULL DEFAULT 0,
    status               VARCHAR(16)       NOT NULL,
    locked_until         DATETIME(3)       NULL,
    lockout_level        SMALLINT UNSIGNED NOT NULL DEFAULT 0,
    last_lockout_at      DATETIME(3)       NULL,
    authz_version        INT               NOT NULL DEFAULT 1,
    last_login_at        DATETIME(3)       NULL,
    anonymised_at        DATETIME(3)       NULL,
    created_at           DATETIME(3)       NOT NULL,
    updated_at           DATETIME(3)       NOT NULL,
    created_by           BINARY(16)        NULL,
    version              INT               NOT NULL DEFAULT 1,
    PRIMARY KEY (id),
    UNIQUE KEY uq_users_email_bidx (email_bidx),
    KEY ix_users_status_id (status, id),
    KEY ix_users_role (role_id, id),
    KEY ix_users_customer (customer_id, id),
    CONSTRAINT fk_users_role FOREIGN KEY (role_id) REFERENCES roles (id),
    CONSTRAINT ck_users_type CHECK (user_type IN ('staff', 'customer')),
    CONSTRAINT ck_users_customer CHECK ((user_type = 'customer' AND customer_id IS NOT NULL) OR (user_type = 'staff' AND customer_id IS NULL)),
    CONSTRAINT ck_users_status CHECK (status IN ('invited', 'active', 'locked', 'deactivated', 'anonymised')),
    CONSTRAINT ck_users_lockout_level CHECK (lockout_level <= 3)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0104_identity_user_profiles.sql
```sql
CREATE TABLE user_profiles (
    user_id          BINARY(16)        NOT NULL,
    display_name_enc VARBINARY(512)    NULL,
    key_ver          SMALLINT UNSIGNED NOT NULL,
    updated_at       DATETIME(3)       NOT NULL,
    PRIMARY KEY (user_id),
    CONSTRAINT fk_user_profiles_user FOREIGN KEY (user_id) REFERENCES users (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0105_identity_mfa_factors.sql
```sql
CREATE TABLE mfa_factors (
    id             BINARY(16)        NOT NULL,
    user_id        BINARY(16)        NOT NULL,
    type           VARCHAR(16)       NOT NULL DEFAULT 'totp',
    secret_enc     VARBINARY(256)    NOT NULL,
    key_ver        SMALLINT UNSIGNED NOT NULL,
    status         VARCHAR(16)       NOT NULL,
    active_flag    TINYINT(1) GENERATED ALWAYS AS (IF(status = 'active', 1, NULL)) STORED,
    last_used_step BIGINT            NULL,
    confirmed_at   DATETIME(3)       NULL,
    revoked_at     DATETIME(3)       NULL,
    created_at     DATETIME(3)       NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_mfa_user_active (user_id, active_flag),
    KEY ix_mfa_user (user_id, status),
    KEY ix_mfa_status_created (status, created_at),
    CONSTRAINT fk_mfa_user FOREIGN KEY (user_id) REFERENCES users (id),
    CONSTRAINT ck_mfa_type CHECK (type IN ('totp')),
    CONSTRAINT ck_mfa_status CHECK (status IN ('pending', 'active', 'revoked'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0106_identity_recovery_codes.sql
```sql
CREATE TABLE recovery_codes (
    id         BINARY(16)  NOT NULL,
    user_id    BINARY(16)  NOT NULL,
    code_hash  BINARY(32)  NOT NULL,
    batch_id   BINARY(16)  NOT NULL,
    used_at    DATETIME(3) NULL,
    created_at DATETIME(3) NOT NULL,
    PRIMARY KEY (id),
    KEY ix_rc_user_unused (user_id, used_at),
    CONSTRAINT fk_rc_user FOREIGN KEY (user_id) REFERENCES users (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0107_identity_user_tokens.sql
```sql
CREATE TABLE user_tokens (
    id            BINARY(16)        NOT NULL,
    user_id       BINARY(16)        NOT NULL,
    purpose       VARCHAR(16)       NOT NULL,
    token_hash    BINARY(32)        NOT NULL,
    new_email_enc  VARBINARY(512)    NULL,
    new_email_bidx BINARY(32)      NULL,
    key_ver       SMALLINT UNSIGNED NULL,
    expires_at    DATETIME(3)       NOT NULL,
    consumed_at   DATETIME(3)       NULL,
    superseded_at DATETIME(3)       NULL,
    created_by    BINARY(16)        NULL,
    created_at    DATETIME(3)       NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_ut_hash (token_hash),
    KEY ix_ut_user (user_id, purpose, consumed_at),
    KEY ix_ut_expiry (expires_at),
    CONSTRAINT fk_ut_user FOREIGN KEY (user_id) REFERENCES users (id),
    CONSTRAINT ck_ut_purpose CHECK (purpose IN ('invite', 'password_reset', 'email_change'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0108_identity_sessions.sql
```sql
CREATE TABLE sessions (
    id                    BINARY(16)     NOT NULL,
    user_id               BINARY(16)     NOT NULL,
    client_type           VARCHAR(16)    NOT NULL,
    created_at            DATETIME(3)    NOT NULL,
    last_seen_at          DATETIME(3)    NOT NULL,
    idle_expires_at       DATETIME(3)    NULL,
    absolute_expires_at   DATETIME(3)    NOT NULL,
    ended_at              DATETIME(3)    NULL,
    end_reason            VARCHAR(24)    NULL,
    user_agent            VARCHAR(255)   NULL,
    client_ip_enc         VARBINARY(128) NULL,
    anonymised_at         DATETIME(3)    NULL,
    device_label          VARCHAR(80)    NULL,
    device_id             BINARY(16)     NULL,
    last_sensitive_mfa_at DATETIME(3)    NULL,
    revoked_by            BINARY(16)     NULL,
    PRIMARY KEY (id),
    KEY ix_sess_user (user_id, ended_at, created_at),
    KEY ix_sess_expiry (absolute_expires_at),
    KEY ix_sess_anon (anonymised_at, created_at),
    CONSTRAINT fk_sess_user FOREIGN KEY (user_id) REFERENCES users (id),
    CONSTRAINT ck_sess_client CHECK (client_type IN ('web', 'native'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0109_identity_refresh_tokens.sql
```sql
CREATE TABLE refresh_tokens (
    id                BINARY(16)     NOT NULL,
    session_id        BINARY(16)     NOT NULL,
    family_id         BINARY(16)     NOT NULL,
    token_hash        BINARY(32)     NOT NULL,
    status            VARCHAR(16)    NOT NULL,
    device_id         BINARY(16)     NULL,
    device_public_key VARBINARY(256) NULL,
    issued_at         DATETIME(3)    NOT NULL,
    rotated_at        DATETIME(3)    NULL,
    expires_at        DATETIME(3)    NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_rt_hash (token_hash),
    KEY ix_rt_family (family_id, status),
    KEY ix_rt_session (session_id),
    KEY ix_rt_expiry (expires_at),
    CONSTRAINT fk_rt_session FOREIGN KEY (session_id) REFERENCES sessions (id),
    CONSTRAINT ck_rt_status CHECK (status IN ('current', 'rotated', 'revoked'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0110_seed_identity_permissions.sql

First statement: `INSERT INTO permissions (id, code, module, description, audience, is_sensitive, scopes) VALUES`

## 0111_seed_identity_roles.sql

First statement: `INSERT INTO roles (id, code, name, description, audience, is_system, status, created_at, updated_at, version) VALUES`

## 0112_seed_identity_role_permissions.sql

First statement: `INSERT INTO role_permissions (role_id, permission_id, scope)`

## 0113_audit_chain_head.sql
```sql
CREATE TABLE IF NOT EXISTS audit_chain_head (
    id        TINYINT UNSIGNED NOT NULL,
    last_seq  BIGINT UNSIGNED  NOT NULL,
    last_hash BINARY(32)       NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT ck_audit_head_single CHECK (id = 1)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0114_seed_approval_settings_permissions.sql

First statement: `INSERT INTO permissions (id, code, module, description, audience, is_sensitive, scopes) VALUES`

## 0115_encryption_key_checks.sql
```sql
CREATE TABLE encryption_key_checks (
    key_kind    VARCHAR(16)       CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    key_ver     SMALLINT UNSIGNED NOT NULL,
    check_value BINARY(32)        NOT NULL,
    created_at  DATETIME(3)       NOT NULL,
    PRIMARY KEY (key_kind, key_ver),
    CONSTRAINT ck_encryption_key_checks_kind CHECK (key_kind IN ('data', 'blind_index'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0300_number_sequences.sql
```sql
CREATE TABLE number_sequences (
    seq_type   VARCHAR(48)       NOT NULL,
    prefix     VARCHAR(16)       NOT NULL,
    pad_width  TINYINT UNSIGNED  NOT NULL,
    year_reset TINYINT(1)        NOT NULL,
    gapless    TINYINT(1)        NOT NULL,
    period     SMALLINT UNSIGNED NOT NULL DEFAULT 0,
    next_value BIGINT UNSIGNED   NOT NULL,
    updated_at DATETIME(3)       NOT NULL,
    PRIMARY KEY (seq_type),
    CONSTRAINT ck_number_sequences_pad CHECK (pad_width BETWEEN 1 AND 12),
    CONSTRAINT ck_number_sequences_next CHECK (next_value >= 1)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0301_seed_number_sequences.sql

First statement: `INSERT INTO number_sequences (seq_type, prefix, pad_width, year_reset, gapless, period, next_value, updated_at) VALUES`

## 0302_idempotency_owner_token.sql

First statement: `ALTER TABLE idempotency_keys`

## 0310_notification_provider.sql
```sql
CREATE TABLE notification_provider (
    id              BINARY(16)        NOT NULL,
    channel         VARCHAR(8)        NOT NULL,
    kind            VARCHAR(16)       NOT NULL,
    role            VARCHAR(8)        NOT NULL,
    name            VARCHAR(80)       NOT NULL,
    enabled         TINYINT(1)        NOT NULL DEFAULT 0,
    config_json     JSON              NOT NULL,
    credentials_enc VARBINARY(4096)   NULL,
    key_ver         SMALLINT UNSIGNED NOT NULL DEFAULT 0,
    created_at      DATETIME(3)       NOT NULL,
    updated_at      DATETIME(3)       NOT NULL,
    updated_by      BINARY(16)        NULL,
    version         INT UNSIGNED      NOT NULL DEFAULT 1,
    PRIMARY KEY (id),
    UNIQUE KEY uq_notifprov_channel_role (channel, role),
    CONSTRAINT ck_notifprov_channel CHECK (channel IN ('email', 'sms')),
    CONSTRAINT ck_notifprov_kind CHECK (kind IN ('smtp', 'ses', 'sendgrid', 'mailgun', 'sms_gateway')),
    CONSTRAINT ck_notifprov_role CHECK (role IN ('primary', 'fallback'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0311_notification_delivery.sql
```sql
CREATE TABLE notification_delivery (
    id                   BINARY(16)        NOT NULL,
    notification_id      BINARY(16)        NOT NULL,
    sent_notification_id BINARY(16)        NULL,
    attempt              SMALLINT UNSIGNED NOT NULL,
    channel              VARCHAR(8)        NOT NULL,
    provider_id          BINARY(16)        NOT NULL,
    provider_kind        VARCHAR(16)       NOT NULL,
    template_key         VARCHAR(64)       NOT NULL,
    purpose              VARCHAR(8)        NOT NULL DEFAULT 'event',
    result               VARCHAR(8)        NOT NULL,
    result_code          VARCHAR(32)       NOT NULL,
    recipient_bidx       BINARY(32)        NOT NULL,
    bidx_ver             SMALLINT UNSIGNED NOT NULL,
    created_at           DATETIME(3)       NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_notifdel_sent (sent_notification_id),
    UNIQUE KEY uq_notifdel_attempt (notification_id, attempt),
    KEY ix_notifdel_provider (provider_id, created_at),
    KEY ix_notifdel_created (created_at),
    CONSTRAINT ck_notifdel_result CHECK (result IN ('sent', 'failed', 'skipped')),
    CONSTRAINT ck_notifdel_purpose CHECK (purpose IN ('event', 'test'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0312_notification_template.sql
```sql
CREATE TABLE notification_template (
    id          BINARY(16)   NOT NULL,
    event_key   VARCHAR(64)  NOT NULL,
    channel     VARCHAR(8)   NOT NULL,
    version     INT UNSIGNED NOT NULL,
    status      VARCHAR(8)   NOT NULL DEFAULT 'draft',
    subject_tpl VARCHAR(255) NOT NULL,
    text_tpl    TEXT         NOT NULL,
    html_tpl    TEXT         NOT NULL,
    created_at  DATETIME(3)  NOT NULL,
    created_by  BINARY(16)   NULL,
    active_key  TINYINT GENERATED ALWAYS AS (CASE WHEN status = 'active' THEN 1 ELSE NULL END) STORED,
    PRIMARY KEY (id),
    UNIQUE KEY uq_notiftpl_version (event_key, channel, version),
    UNIQUE KEY uq_notiftpl_active (event_key, channel, active_key),
    CONSTRAINT ck_notiftpl_status CHECK (status IN ('draft', 'active', 'retired')),
    CONSTRAINT ck_notiftpl_channel CHECK (channel IN ('email', 'sms'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0320_approval_policies.sql
```sql
CREATE TABLE approval_policies (
    id               BINARY(16)   NOT NULL,
    document_type    VARCHAR(32)  NOT NULL,
    version          INT          NOT NULL,
    effective_from   DATETIME(3)  NOT NULL,
    expire_after_hrs INT          NOT NULL DEFAULT 0,
    created_by       BINARY(16)   NOT NULL,
    created_at       DATETIME(3)  NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_approval_policies_type_version (document_type, version),
    KEY ix_approval_policies_effective (document_type, effective_from),
    CONSTRAINT ck_approval_policies_version CHECK (version >= 1),
    CONSTRAINT ck_approval_policies_expiry CHECK (expire_after_hrs >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0321_approval_requests.sql
```sql
CREATE TABLE approval_requests (
    id                  BINARY(16)    NOT NULL,
    document_type       VARCHAR(32)   NOT NULL,
    document_id         BINARY(16)    NOT NULL,
    creator_id          BINARY(16)    NOT NULL,
    requester_id        BINARY(16)    NOT NULL,
    amount              DECIMAL(19,4) NOT NULL,
    discount_percent    DECIMAL(7,4)  NOT NULL,
    status              VARCHAR(16)   NOT NULL,
    policy_version      INT           NOT NULL,
    required_approvals  SMALLINT      NOT NULL,
    approvals_count     SMALLINT      NOT NULL DEFAULT 0,
    expires_at          DATETIME(3)   NULL,
    created_at          DATETIME(3)   NOT NULL,
    updated_at          DATETIME(3)   NOT NULL,
    version             INT           NOT NULL DEFAULT 1,
    open_key            TINYINT GENERATED ALWAYS AS (IF(status IN ('pending', 'approved'), 1, NULL)) STORED,
    PRIMARY KEY (id),
    UNIQUE KEY uq_approval_requests_open (document_type, document_id, open_key),
    KEY ix_approval_requests_status (status, created_at, id),
    KEY ix_approval_requests_expiry (status, expires_at),
    CONSTRAINT ck_approval_requests_status CHECK (status IN ('pending', 'approved', 'rejected', 'cancelled', 'expired')),
    CONSTRAINT ck_approval_requests_amount CHECK (amount >= 0),
    CONSTRAINT ck_approval_requests_discount CHECK (discount_percent BETWEEN 0 AND 100)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0322_approval_decisions.sql
```sql
CREATE TABLE approval_decisions (
    id          BINARY(16)  NOT NULL,
    request_id  BINARY(16)  NOT NULL,
    approver_id BINARY(16)  NOT NULL,
    decision_no SMALLINT    NOT NULL,
    decision    VARCHAR(16) NOT NULL,
    eligible_mask BIGINT UNSIGNED NOT NULL,
    reason_code VARCHAR(32) NOT NULL DEFAULT '',
    decided_at  DATETIME(3) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_approval_decisions_approver (request_id, approver_id),
    UNIQUE KEY uq_approval_decisions_no (request_id, decision_no),
    CONSTRAINT fk_approval_decisions_request FOREIGN KEY (request_id) REFERENCES approval_requests (id),
    CONSTRAINT ck_approval_decisions_no CHECK (decision_no >= 1),
    CONSTRAINT ck_approval_decisions_decision CHECK (decision IN ('approve', 'reject'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0323_approval_policy_rules.sql
```sql
CREATE TABLE approval_policy_rules (
    policy_id           BINARY(16)    NOT NULL,
    rule_no             SMALLINT      NOT NULL,
    dimension           VARCHAR(16)   NOT NULL,
    min_amount          DECIMAL(19,4) NOT NULL,
    required_approvals  SMALLINT      NOT NULL,
    approver_permission VARCHAR(96)   NOT NULL,
    PRIMARY KEY (policy_id, rule_no),
    CONSTRAINT fk_approval_rules_policy FOREIGN KEY (policy_id) REFERENCES approval_policies (id),
    CONSTRAINT ck_approval_rules_dimension CHECK (dimension IN ('value', 'discount')),
    CONSTRAINT ck_approval_rules_min CHECK (min_amount >= 0 AND (dimension <> 'discount' OR min_amount <= 100)),
    CONSTRAINT ck_approval_rules_required CHECK (required_approvals BETWEEN 1 AND 5)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0324_approval_request_requirements.sql
```sql
CREATE TABLE approval_request_requirements (
    request_id          BINARY(16)    NOT NULL,
    requirement_no      SMALLINT      NOT NULL,
    approver_permission VARCHAR(96)   NOT NULL,
    required_approvals  SMALLINT      NOT NULL,
    PRIMARY KEY (request_id, requirement_no),
    UNIQUE KEY uq_approval_requirements_permission (request_id, approver_permission),
    CONSTRAINT fk_approval_requirements_request FOREIGN KEY (request_id) REFERENCES approval_requests (id),
    CONSTRAINT ck_approval_requirements_no CHECK (requirement_no BETWEEN 1 AND 50),
    CONSTRAINT ck_approval_requirements_required CHECK (required_approvals BETWEEN 1 AND 5)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0325_approval_document_barred.sql
```sql
CREATE TABLE approval_document_barred (
    document_type VARCHAR(32) NOT NULL,
    document_id   BINARY(16)  NOT NULL,
    user_id       BINARY(16)  NOT NULL,
    PRIMARY KEY (document_type, document_id, user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0326_approval_document_locks.sql
```sql
CREATE TABLE approval_document_locks (
    document_type VARCHAR(32) NOT NULL,
    document_id   BINARY(16)  NOT NULL,
    PRIMARY KEY (document_type, document_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0330_retention_run.sql
```sql
CREATE TABLE retention_run (
    id            BINARY(16)   NOT NULL,
    policy        VARCHAR(64)  NOT NULL,
    slot          DATETIME(3)  NOT NULL,
    attempt       BIGINT UNSIGNED NOT NULL DEFAULT 1,
    data_class    VARCHAR(16)  NOT NULL,
    action        VARCHAR(16)  NOT NULL,
    dry_run       TINYINT(1)   NOT NULL DEFAULT 1,
    status        VARCHAR(16)  NOT NULL,
    skip_reason   VARCHAR(16)  NULL,
    started_at    DATETIME(3)  NULL,
    finished_at   DATETIME(3)  NULL,
    batches       BIGINT UNSIGNED NOT NULL DEFAULT 0,
    rows_found    BIGINT UNSIGNED NOT NULL DEFAULT 0,
    rows_affected BIGINT UNSIGNED NOT NULL DEFAULT 0,
    child_rows    BIGINT UNSIGNED NOT NULL DEFAULT 0,
    reported_rows BIGINT       NULL,
    error_count   BIGINT UNSIGNED NOT NULL DEFAULT 0,
    error_kind    VARCHAR(24)  NULL,
    cursor_id     BINARY(16)   NULL,
    resumed_from  BINARY(16)   NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_retention_run_slot (policy, slot, attempt),
    KEY ix_retention_run_status (policy, status, finished_at),
    KEY ix_retention_run_open (status, policy, slot, attempt),
    CONSTRAINT ck_retention_run_action CHECK (action IN ('anonymise', 'purge')),
    CONSTRAINT ck_retention_run_status CHECK (status IN ('queued', 'running', 'succeeded', 'partial', 'failed', 'aborted', 'skipped')),
    CONSTRAINT ck_retention_run_finished CHECK ((status IN ('queued', 'running')) = (finished_at IS NULL))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0340_files.sql
```sql
CREATE TABLE files (
    id                BINARY(16)        NOT NULL,
    purpose           VARCHAR(48)       NOT NULL,
    status            VARCHAR(16)       NOT NULL,
    uploader_id       BINARY(16)        NOT NULL,
    name_enc          VARBINARY(1100)   NULL,
    key_ver           SMALLINT UNSIGNED NOT NULL,
    content_type      VARCHAR(100)      NOT NULL,
    size_bytes        BIGINT UNSIGNED   NOT NULL,
    sha256            BINARY(32)        NULL,
    reject_reason     VARCHAR(24)       NULL,
    scan_attempts     INT UNSIGNED      NOT NULL DEFAULT 0,
    next_scan_at      DATETIME(3)       NULL,
    upload_expires_at DATETIME(3)       NOT NULL,
    uploaded_at       DATETIME(3)       NULL,
    released_at       DATETIME(3)       NULL,
    closed_at         DATETIME(3)       NULL,
    expires_at        DATETIME(3)       NULL,
    cleanup_due_at    DATETIME(3)       NULL,
    created_at        DATETIME(3)       NOT NULL,
    updated_at        DATETIME(3)       NOT NULL,
    PRIMARY KEY (id),
    KEY ix_files_scan (status, next_scan_at),
    KEY ix_files_upload (status, upload_expires_at),
    KEY ix_files_expiry (status, expires_at),
    KEY ix_files_cleanup (cleanup_due_at),
    CONSTRAINT ck_files_status CHECK (status IN ('pending', 'uploaded', 'clean', 'rejected', 'scan_failed', 'expired', 'deleted')),
    CONSTRAINT ck_files_size CHECK (size_bytes > 0),
    CONSTRAINT ck_files_reason CHECK ((status = 'rejected') = (reject_reason IS NOT NULL)),
    CONSTRAINT ck_files_released CHECK (status <> 'clean' OR released_at IS NOT NULL),
    CONSTRAINT ck_files_name CHECK ((status IN ('pending', 'uploaded', 'clean')) = (name_enc IS NOT NULL))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0400_customers.sql
```sql
CREATE TABLE customers (
    id                    BINARY(16)       NOT NULL,
    customer_no           VARCHAR(16)      NOT NULL,
    name                  VARCHAR(200)     NOT NULL,
    name_key              VARCHAR(200)     NOT NULL,
    previous_name         VARCHAR(200)     NULL,
    uen                   VARCHAR(32)      NULL,
    sap_company_id        VARCHAR(32)      NULL,
    account_owner_user_id BINARY(16)       NOT NULL,
    industry              VARCHAR(48)      NOT NULL,
    sub_industry          VARCHAR(48)      NULL,
    classification        VARCHAR(48)      NOT NULL,
    customer_group        VARCHAR(48)      NULL,
    payment_terms         VARCHAR(48)      NULL,
    status                VARCHAR(24)      NOT NULL,
    is_archived           TINYINT(1)       NOT NULL DEFAULT 0,
    archived_at           DATETIME(3)      NULL,
    website               VARCHAR(255)     NULL,
    postal_code           VARCHAR(10)      NOT NULL,
    country               CHAR(2)          NOT NULL DEFAULT 'SG',
    address_line1         VARCHAR(200)     NOT NULL,
    address_line2         VARCHAR(200)     NULL,
    unit_no               VARCHAR(32)      NULL,
    created_at            DATETIME(3)      NOT NULL,
    updated_at            DATETIME(3)      NOT NULL,
    created_by            BINARY(16)       NULL,
    version               INT              NOT NULL DEFAULT 1,
    PRIMARY KEY (id),
    UNIQUE KEY uq_customers_no (customer_no),
    UNIQUE KEY uq_customers_uen (uen),
    UNIQUE KEY uq_customers_sap (sap_company_id),
    KEY ix_customers_list (is_archived, status, name_key, id),
    KEY ix_customers_archived_name (is_archived, name_key, id),
    KEY ix_customers_created (is_archived, created_at, id),
    KEY ix_customers_owner (account_owner_user_id, name_key, id),
    KEY ix_customers_namekey (name_key, postal_code),
    CONSTRAINT ck_customers_status CHECK (status IN ('Active', 'Onboarding', 'Inactive', 'Suspended', 'Former Customer')),
    CONSTRAINT ck_customers_archived CHECK ((is_archived = 1 AND archived_at IS NOT NULL) OR (is_archived = 0 AND archived_at IS NULL)),
    CONSTRAINT ck_customers_name CHECK (CHAR_LENGTH(name) >= 1 AND CHAR_LENGTH(name_key) >= 1)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0401_customer_comms.sql
```sql
CREATE TABLE customer_comms (
    customer_id   BINARY(16)        NOT NULL,
    phone_enc     VARBINARY(512)    NULL,
    phone_bidx    BINARY(32)        NULL,
    email_enc     VARBINARY(512)    NULL,
    email_bidx    BINARY(32)        NULL,
    phone_masked  VARCHAR(32)       NULL,
    email_masked  VARCHAR(255)      NULL,
    key_ver       SMALLINT UNSIGNED NOT NULL,
    bidx_ver      SMALLINT UNSIGNED NOT NULL,
    updated_at    DATETIME(3)       NOT NULL,
    PRIMARY KEY (customer_id),
    KEY ix_cc_email (email_bidx, bidx_ver),
    KEY ix_cc_phone (phone_bidx, bidx_ver),
    CONSTRAINT fk_customer_comms_customer FOREIGN KEY (customer_id) REFERENCES customers (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0402_sites.sql
```sql
CREATE TABLE sites (
    id                     BINARY(16)   NOT NULL,
    site_no                VARCHAR(16)  NOT NULL,
    customer_id            BINARY(16)   NOT NULL,
    name                   VARCHAR(200) NOT NULL,
    name_key               VARCHAR(200) NOT NULL,
    status                 VARCHAR(24)  NOT NULL,
    site_type              VARCHAR(48)  NULL,
    industry               VARCHAR(48)  NULL,
    sub_industry           VARCHAR(48)  NULL,
    is_archived            TINYINT(1)   NOT NULL DEFAULT 0,
    archived_at            DATETIME(3)  NULL,
    postal_code            VARCHAR(10)  NOT NULL,
    country                CHAR(2)      NOT NULL DEFAULT 'SG',
    address_line1          VARCHAR(200) NOT NULL,
    address_line2          VARCHAR(200) NULL,
    unit_no                VARCHAR(32)  NULL,
    zone_override_name     VARCHAR(100) NULL,
    zone_override_reason   VARCHAR(200) NULL,
    service_owner_user_id  BINARY(16)   NULL,
    clearance_required     TINYINT(1)   NOT NULL DEFAULT 0,
    working_days           VARCHAR(200) NULL,
    working_hours          VARCHAR(200) NULL,
    ppe_required           TINYINT(1)   NOT NULL DEFAULT 0,
    created_at             DATETIME(3)  NOT NULL,
    updated_at             DATETIME(3)  NOT NULL,
    created_by             BINARY(16)   NULL,
    version                INT          NOT NULL DEFAULT 1,
    PRIMARY KEY (id),
    UNIQUE KEY uq_sites_no (site_no),
    KEY ix_sites_customer (customer_id, is_archived, name_key, id),
    KEY ix_sites_list (is_archived, status, name_key, id),
    KEY ix_sites_archived_name (is_archived, name_key, id),
    KEY ix_sites_postal (postal_code, id),
    KEY ix_sites_owner (service_owner_user_id, id),
    CONSTRAINT fk_sites_customer FOREIGN KEY (customer_id) REFERENCES customers (id),
    CONSTRAINT ck_sites_status CHECK (status IN ('Active', 'Temporarily Closed', 'Inactive', 'Decommissioned')),
    CONSTRAINT ck_sites_archived CHECK ((is_archived = 1 AND archived_at IS NOT NULL) OR (is_archived = 0 AND archived_at IS NULL)),
    CONSTRAINT ck_sites_zone CHECK ((zone_override_name IS NULL AND zone_override_reason IS NULL) OR (zone_override_name IS NOT NULL AND zone_override_reason IS NOT NULL))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0403_site_comms.sql
```sql
CREATE TABLE site_comms (
    site_id       BINARY(16)        NOT NULL,
    phone_enc     VARBINARY(512)    NULL,
    phone_bidx    BINARY(32)        NULL,
    mobile_enc    VARBINARY(512)    NULL,
    mobile_bidx   BINARY(32)        NULL,
    email_enc     VARBINARY(512)    NULL,
    email_bidx    BINARY(32)        NULL,
    phone_masked  VARCHAR(32)       NULL,
    mobile_masked VARCHAR(32)       NULL,
    email_masked  VARCHAR(255)      NULL,
    key_ver       SMALLINT UNSIGNED NOT NULL,
    bidx_ver      SMALLINT UNSIGNED NOT NULL,
    updated_at    DATETIME(3)       NOT NULL,
    PRIMARY KEY (site_id),
    KEY ix_sc_email (email_bidx, bidx_ver),
    KEY ix_sc_phone (phone_bidx, bidx_ver),
    KEY ix_sc_mobile (mobile_bidx, bidx_ver),
    CONSTRAINT fk_site_comms_site FOREIGN KEY (site_id) REFERENCES sites (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0404_site_notes.sql
```sql
CREATE TABLE site_notes (
    site_id      BINARY(16)        NOT NULL,
    access_enc   VARBINARY(4352)   NULL,
    delivery_enc VARBINARY(4352)   NULL,
    key_ver      SMALLINT UNSIGNED NOT NULL,
    updated_at   DATETIME(3)       NOT NULL,
    PRIMARY KEY (site_id),
    CONSTRAINT fk_site_notes_site FOREIGN KEY (site_id) REFERENCES sites (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0405_contacts.sql
```sql
CREATE TABLE contacts (
    id                BINARY(16)  NOT NULL,
    customer_id       BINARY(16)  NOT NULL,
    site_id           BINARY(16)  NULL,
    is_primary        TINYINT(1)  NOT NULL DEFAULT 0,
    is_main_pic       TINYINT(1)  NOT NULL DEFAULT 0,
    active            TINYINT(1)  NOT NULL DEFAULT 1,
    deactivated_at    DATETIME(3) NULL,
    anonymised_at     DATETIME(3) NULL,
    created_at        DATETIME(3) NOT NULL,
    updated_at        DATETIME(3) NOT NULL,
    created_by        BINARY(16)  NULL,
    version           INT         NOT NULL DEFAULT 1,
    primary_marker    BINARY(16)  GENERATED ALWAYS AS (IF(is_primary = 1 AND active = 1, customer_id, NULL)) STORED,
    main_pic_marker   BINARY(16)  GENERATED ALWAYS AS (IF(is_main_pic = 1 AND active = 1, site_id, NULL)) STORED,
    PRIMARY KEY (id),
    UNIQUE KEY uq_contacts_primary (primary_marker),
    UNIQUE KEY uq_contacts_main_pic (main_pic_marker),
    KEY ix_contacts_customer (customer_id, active, id),
    KEY ix_contacts_site (site_id, active, id),
    KEY ix_contacts_inactive (active, deactivated_at),
    CONSTRAINT fk_contacts_customer FOREIGN KEY (customer_id) REFERENCES customers (id),
    CONSTRAINT fk_contacts_site FOREIGN KEY (site_id) REFERENCES sites (id),
    CONSTRAINT ck_contacts_main_pic_site CHECK (is_main_pic = 0 OR site_id IS NOT NULL),
    CONSTRAINT ck_contacts_deactivated CHECK (active = 1 OR deactivated_at IS NOT NULL OR anonymised_at IS NOT NULL),
    CONSTRAINT ck_contacts_anonymised CHECK (anonymised_at IS NULL OR (active = 0 AND is_primary = 0 AND is_main_pic = 0))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0406_contact_roles.sql
```sql
CREATE TABLE contact_roles (
    contact_id BINARY(16) NOT NULL,
    role_code  VARCHAR(24) NOT NULL,
    PRIMARY KEY (contact_id, role_code),
    KEY ix_roles_code (role_code, contact_id),
    CONSTRAINT fk_contact_roles_contact FOREIGN KEY (contact_id) REFERENCES contacts (id),
    CONSTRAINT ck_contact_roles_code CHECK (role_code IN ('primary', 'billing', 'emergency', 'service', 'purchasing', 'main_pic', 'pic', 'site_representative'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0407_contact_pii.sql
```sql
CREATE TABLE contact_pii (
    contact_id        BINARY(16)        NOT NULL,
    salutation_enc    VARBINARY(512)    NULL,
    first_name_enc    VARBINARY(512)    NULL,
    last_name_enc     VARBINARY(512)    NULL,
    display_name_enc  VARBINARY(1024)   NULL,
    designation_enc   VARBINARY(512)    NULL,
    department_enc    VARBINARY(512)    NULL,
    email_enc         VARBINARY(512)    NULL,
    mobile_enc        VARBINARY(512)    NULL,
    office_phone_enc  VARBINARY(512)    NULL,
    email_bidx        BINARY(32)        NULL,
    mobile_bidx       BINARY(32)        NULL,
    office_bidx       BINARY(32)        NULL,
    email_masked      VARCHAR(255)      NULL,
    mobile_masked     VARCHAR(32)       NULL,
    office_masked     VARCHAR(32)       NULL,
    key_ver           SMALLINT UNSIGNED NOT NULL,
    bidx_ver          SMALLINT UNSIGNED NOT NULL,
    updated_at        DATETIME(3)       NOT NULL,
    PRIMARY KEY (contact_id),
    KEY ix_pii_email (email_bidx, bidx_ver),
    KEY ix_pii_mobile (mobile_bidx, bidx_ver),
    KEY ix_pii_office (office_bidx, bidx_ver),
    CONSTRAINT fk_contact_pii_contact FOREIGN KEY (contact_id) REFERENCES contacts (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0408_customer_imports.sql
```sql
CREATE TABLE customer_imports (
    id           BINARY(16)   NOT NULL,
    kind         VARCHAR(16)  NOT NULL,
    status       VARCHAR(16)  NOT NULL,
    file_sha256  BINARY(32)   NOT NULL,
    live_key     CHAR(64)     CHARACTER SET ascii COLLATE ascii_bin NULL,
    s3_key       VARCHAR(512) NULL,
    row_count    INT UNSIGNED NOT NULL DEFAULT 0,
    ok_count     INT UNSIGNED NOT NULL DEFAULT 0,
    error_count  INT UNSIGNED NOT NULL DEFAULT 0,
    attempts     TINYINT UNSIGNED NOT NULL DEFAULT 0,
    created_by   BINARY(16)   NOT NULL,
    created_at   DATETIME(3)  NOT NULL,
    updated_at   DATETIME(3)  NOT NULL,
    expires_at   DATETIME(3)  NOT NULL,
    committed_at DATETIME(3)  NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_imports_live (live_key),
    KEY ix_imports_expiry (status, expires_at),
    KEY ix_imports_created (created_at),
    CONSTRAINT ck_imports_kind CHECK (kind IN ('customers', 'sites', 'contacts')),
    CONSTRAINT ck_imports_status CHECK (status IN ('uploaded', 'dry_run_ok', 'dry_run_failed', 'committing', 'committed', 'commit_failed', 'expired', 'cancelled'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0409_customer_import_errors.sql
```sql
CREATE TABLE customer_import_errors (
    import_id   BINARY(16)   NOT NULL,
    row_no      INT UNSIGNED NOT NULL,
    column_name VARCHAR(48)  NOT NULL,
    code        VARCHAR(48)  NOT NULL,
    PRIMARY KEY (import_id, row_no, column_name),
    CONSTRAINT fk_import_errors_import FOREIGN KEY (import_id) REFERENCES customer_imports (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 0410_seed_customer_number_sequences.sql

First statement: `INSERT INTO number_sequences (seq_type, prefix, pad_width, year_reset, gapless, period, next_value, updated_at) VALUES`

## 0411_seed_customer_permissions.sql

First statement: `INSERT INTO permissions (id, code, module, description, audience, is_sensitive, scopes) VALUES`

## 0412_customer_exports.sql
```sql
CREATE TABLE customer_exports (
    id          BINARY(16)       NOT NULL,
    status      VARCHAR(16)      NOT NULL,
    filters     JSON             NOT NULL,
    s3_key      VARCHAR(255)     NULL,
    row_count   INT UNSIGNED     NOT NULL DEFAULT 0,
    attempts    TINYINT UNSIGNED NOT NULL DEFAULT 0,
    created_by  BINARY(16)       NOT NULL,
    created_at  DATETIME(3)      NOT NULL,
    updated_at  DATETIME(3)      NOT NULL,
    expires_at  DATETIME(3)      NULL,
    PRIMARY KEY (id),
    KEY ix_exports_status (status, updated_at),
    KEY ix_exports_created (created_at),
    CONSTRAINT ck_exports_status CHECK (status IN ('queued', 'running', 'ready', 'failed', 'expired'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```
