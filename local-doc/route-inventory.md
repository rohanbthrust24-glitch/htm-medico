# Route inventory (generated 28/12/2026 from the Go sources on main = integration 03b106d)

Private note, git-ignored. Regenerate rather than edit. In identity, `pub` = httpx.Public and `au` = authn.Authenticated (local aliases).

## Registered routes (pattern, permission)
```
"GET /health/live"  httpx.Public
"GET /health/ready"  httpx.Public
"POST /v1/roles"  "role.manage"
"PATCH /v1/roles/{id}"  "role.manage"
"PUT /v1/roles/{id}/permissions"  "role.manage"
"POST /v1/roles/{id}/retire"  "role.manage"
"POST /v1/sessions/revoke-all"  "session.kill_all"
"POST /v1/users/{id}/anonymise"  "user.anonymise"
"POST /v1/auth/mfa/enrol/start"  pub
"POST /v1/auth/mfa/enrol/confirm"  pub
"POST /v1/auth/password/change-required"  pub
"POST /v1/auth/password/forgot"  pub
"POST /v1/auth/password/reset"  pub
"POST /v1/auth/email-change/confirm"  pub
"POST /v1/auth/invite/accept"  pub
"POST /v1/auth/token/refresh"  pub
"POST /v1/auth/token/revoke"  pub
"PATCH /v1/me"  au
"POST /v1/me/password"  au
"GET /v1/me/sessions"  au
"DELETE /v1/me/sessions/{id}"  au
"POST /v1/me/sessions/revoke-others"  au
"POST /v1/me/mfa/recovery-codes"  au
"POST /v1/me/mfa/rotate/start"  au
"POST /v1/me/mfa/rotate/confirm"  au
"GET /v1/users"  "user.read"
"POST /v1/users"  "user.create"
"POST /v1/users/lookup"  "user.read"
"GET /v1/users/{id}"  "user.read"
"PATCH /v1/users/{id}"  "user.update"
"PUT /v1/users/{id}/role"  "user_role.assign"
"POST /v1/users/{id}/deactivate"  "user.deactivate"
"POST /v1/users/{id}/reactivate"  "user.deactivate"
"POST /v1/users/{id}/unlock"  "user.unlock"
"POST /v1/users/{id}/invite/resend"  "user.create"
"POST /v1/users/{id}/mfa/reset"  "user.mfa_reset"
"GET /v1/users/{id}/sessions"  "user.session_revoke"
"DELETE /v1/users/{id}/sessions/{sessionId}"  "user.session_revoke"
"POST /v1/users/{id}/sessions/revoke"  "user.session_revoke"
"GET /v1/roles"  "role.read"
"GET /v1/roles/{id}"  "role.read"
"GET /v1/permissions"  "role.read"
"GET /v1/audit-events"  service.PermAuditRead
"POST /v1/auth/login"  httpx.Public
"POST /v1/auth/mfa/verify"  httpx.Public
"POST /v1/auth/mfa/recovery"  httpx.Public
"POST /v1/auth/logout"  authn.Authenticated
"GET /v1/me"  authn.Authenticated
"POST /v1/auth/step-up"  authn.Authenticated
"GET /v1/customers"  domain.PermCustomerRead
"GET /v1/customers/owner-orphans"  domain.PermCustomerRead
"GET /v1/customers/{id}"  domain.PermCustomerRead
"PATCH /v1/customers/{id}"  domain.PermCustomerUpdate
"POST /v1/customers/{id}/status"  domain.PermCustomerStatusChange
"POST /v1/customers/{id}/archive"  domain.PermCustomerArchive
"POST /v1/customers/{id}/reactivate"  domain.PermCustomerArchive
"POST /v1/customers/{id}/reveal"  domain.PermContactReveal
"GET /v1/customers/{id}/sites"  domain.PermSiteRead
"GET /v1/customers/{id}/contacts"  domain.PermContactRead
"GET /v1/sites"  domain.PermSiteRead
"GET /v1/sites/{id}"  domain.PermSiteRead
"PATCH /v1/sites/{id}"  domain.PermSiteUpdate
"POST /v1/sites/{id}/status"  domain.PermSiteStatusChange
"POST /v1/sites/{id}/archive"  domain.PermSiteArchive
"POST /v1/sites/{id}/reactivate"  domain.PermSiteArchive
"GET /v1/sites/{id}/notes"  domain.PermSiteReadNotes
"POST /v1/sites/{id}/reveal"  domain.PermContactReveal
"GET /v1/sites/{id}/contacts"  domain.PermContactRead
"POST /v1/contacts/lookup"  domain.PermContactLookup
"GET /v1/contacts/{id}"  domain.PermContactRead
"PATCH /v1/contacts/{id}"  domain.PermContactUpdate
"POST /v1/contacts/{id}/deactivate"  domain.PermContactUpdate
"POST /v1/contacts/{id}/reactivate"  domain.PermContactUpdate
"POST /v1/contacts/{id}/reveal"  domain.PermContactReveal
"POST /v1/contacts/{id}/anonymise"  domain.PermContactAnonymise
"GET /v1/customer-import-templates/{kind}"  domain.PermCustomerImport
"GET /v1/customer-imports/{id}"  domain.PermCustomerImport
"GET /v1/customer-imports/{id}/errors"  domain.PermCustomerImport
"POST /v1/customer-imports/{id}/commit"  domain.PermCustomerImport
"GET /v1/customer-exports/{id}"  domain.PermCustomerExport
"GET /v1/customer-exports/{id}/file"  domain.PermCustomerExport
"POST /v1/files"  h.start
"GET /v1/files/{id}"  h.get
"POST /v1/files/{id}/complete"  h.complete
"POST /v1/files/{id}/download-link"  h.downloadLink
service.RouteCreateCustomer, domain.PermCustomerCreate
service.RouteDeactivateUsers, domain.PermCustomerDeactivateUsers
service.RouteCreateSite, domain.PermSiteCreate
service.RouteCreateContact, domain.PermContactCreate
service.RouteCreateImport, domain.PermCustomerImport
service.RouteCreateExport, domain.PermCustomerExport
```

Customers route constants:
```
RouteCreateCustomer  = "POST /v1/customers"
RouteDeactivateUsers = "POST /v1/customers/{id}/deactivate-users"
RouteCreateSite      = "POST /v1/customers/{id}/sites"
RouteCreateContact   = "POST /v1/customers/{id}/contacts"
RouteCreateImport    = "POST /v1/customer-imports"
RouteCreateExport    = "POST /v1/customers/exports"
```

## Pending operations by first path segment (internal/contracttest/pending_operations.txt)
```
     29 aeds
      4 approval-policies
      5 approval-requests
      2 asset-exports
      4 asset-imports
      1 asset-import-templates
      2 asset-lookups
     20 cabinets
      4 checklist-templates
      2 helpdesk-teams
      3 inbox
      5 intake-messages
      8 inventory-imports
      2 inventory-import-templates
      7 mailboxes
      1 notification-deliveries
      6 notification-providers
      4 notification-templates
      8 qr-codes
      1 service-incomplete-reasons
      2 service-retention-settings
     27 service-visits
     10 sim-cards
      4 sla-calendars
      3 sla-hold-reasons
      2 sla-night-cover
      4 sla-rules
      6 stock-adjustments
      3 stock-balances
      2 stock-exports
      1 stock-issues
      9 stock-items
      1 stock-levels
      1 stock-lots
      1 stock-quarantine-releases
      1 stock-receipts
      3 stock-reservations
      4 stock-transactions
      1 stock-transfers
      6 technicians
     23 tickets
      6 trackers
      6 warehouses
```
Total pending: 244 of 335 contract operations.
