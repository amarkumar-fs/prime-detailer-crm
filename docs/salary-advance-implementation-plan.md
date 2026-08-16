# Salary Advance Feature Implementation Plan

## 1. Objective
Add a Salary Advance capability into the existing Salary and Payroll module so the system can:

- Record advances per staff member.
- Track recovered amount and remaining balance.
- Auto-deduct advance dues during payroll generation.
- Support partial recovery across payroll cycles.
- Show clear deduction and final salary in payroll records.
- Maintain full advance and recovery history for admin visibility.

This plan is aligned with the current architecture (payroll singleton JSON in AppJsonRow + frontend payroll store-driven calculations).

## 2. Existing Architecture (Current State)

### 2.1 Data Storage Model
- Payroll data is stored in singleton JSON collection payroll (entityId = default), not a dedicated SQL payroll table.
- Backend persistence is generic via collection APIs.

Key files:
- backend/src/constants/json-collections.ts
- backend/prisma/schema.prisma (model AppJsonRow)

### 2.2 Backend Access and Authorization
- Payroll read/write goes through generic collection controller/routes.
- Payroll access restricted by role checks (PAYROLL_ACCESS_ROLES).

Key files:
- backend/src/controllers/collection.controller.ts
- backend/src/routes/collection.routes.ts
- backend/src/lib/rbac.ts

### 2.3 Frontend Payroll Flow
- Payroll is loaded during bootstrap into Zustand store.
- Core payroll calculations and generation are in frontend store.
- Salary and Payroll UI is in one page with tabs (records + structures).

Key files:
- frontend/src/lib/bootstrap-app-data.ts
- frontend/src/store/payroll-store.ts
- frontend/src/app/(dashboard)/payroll/page.tsx
- frontend/src/types/index.ts

### 2.4 Seed Data
- Payroll singleton seed currently includes salary structures and payroll records only.

Key files:
- backend/prisma/build-seed-data.mjs
- backend/prisma/seed-data.json

## 3. Proposed Data Model Changes

### 3.1 Extend Payroll Singleton Payload
Current payload:
- salaryStructures
- payrollRecords

Proposed payload:
- salaryStructures
- payrollRecords
- salaryAdvances

### 3.2 New Types
Add to frontend/src/types/index.ts:

#### SalaryAdvance
Suggested fields:
- id: string
- employeeId: string
- employeeName: string
- branchId: string
- advanceAmount: number
- advanceDate: string (ISO)
- monthlyDeductionAmount?: number (optional fixed monthly recovery cap)
- status: OPEN | PARTIALLY_RECOVERED | CLOSED | CANCELLED
- notes?: string
- createdAt: string
- updatedAt: string
- closedAt?: string
- cancelledAt?: string
- cancelledReason?: string

Important modeling change:
- recoveredAmount and remainingAmount should be derived values (computed from linked recovery entries), not always treated as mutable source of truth.

#### SalaryAdvanceRecovery
Suggested fields:
- id: string
- advanceId: string
- payrollRecordId: string
- employeeId: string
- periodMonth: number
- periodYear: number
- recoveredAmount: number
- recoveredAt: string
- mode: AUTO_PAYROLL | MANUAL
- state: PLANNED | FINALIZED | REVERSED

Unique identity rule:
- one recovery row per advanceId + payrollRecordId (prevents duplicate recovery by the same payroll).

#### PayrollRecord (extend)
Add fields in frontend/src/types/index.ts:
- netSalaryBeforeAdvance: number
- advanceDeductionPlanned: number
- advanceDeductionFinalized: number
- advanceOutstandingBefore: number
- advanceOutstandingAfterPlanned: number
- advanceOutstandingAfterFinalized: number
- advanceRecoveryRefs: string[] (recovery ids linked to this payroll)

Keep existing fields (totalDeductions, netSalary, etc.) for backward compatibility.

## 4. Store and Business Logic Changes

Primary file:
- frontend/src/store/payroll-store.ts

### 4.1 State Additions
Add store state:
- salaryAdvances: SalaryAdvance[]
- salaryAdvanceRecoveries: SalaryAdvanceRecovery[]

### 4.2 New Store Actions
Add actions:
- addSalaryAdvance(input)
- updateSalaryAdvance(id, patch)
- deleteSalaryAdvance(id) (only when unrecovered and no linked recoveries)
- cancelSalaryAdvance(id, reason)
- closeSalaryAdvance(id, reason?)
- getOutstandingAdvanceByEmployee(employeeId)
- buildPayrollAdvancePlan(recordDraft, employeeId)
- finalizePayrollAdvanceRecovery(payrollRecordId)
- reversePayrollAdvanceRecovery(payrollRecordId, reason)

### 4.3 Persist Shape
Update persistPayroll(...) to write:
- salaryStructures
- payrollRecords
- salaryAdvances
- salaryAdvanceRecoveries

### 4.4 Payroll Generation Update (No Irreversible Side Effects)
Inside generatePayroll(...):

For each employee:
1. Compute current earnings/deductions exactly as today.
2. Compute netSalaryBeforeAdvance.
3. Build recovery plan from outstanding advances (FIFO by advanceDate).
4. Apply planned values to payroll record:
   - advanceDeductionPlanned
   - advanceOutstandingBefore
   - advanceOutstandingAfterPlanned
5. Create or upsert PLANNED recovery entries linked to payrollRecordId.

Critical rule:
- Do not finalize or permanently mutate advance balances during generation.

Idempotency guards:
- If payroll for employee-month already exists, do not create duplicate payroll.
- If regenerate/edit happens for same payrollRecordId, replace PLANNED entries for that payroll instead of adding duplicates.

### 4.5 Recalculation Behavior
Inside recalculateAll():
- Recompute salary components from structures.
- Rebuild PLANNED recovery for non-final payroll records only.
- Never duplicate recovery rows for same advanceId + payrollRecordId.
- Do not alter FINALIZED rows except through explicit reverse flow.

### 4.6 Payroll Status and Recovery Finalization Rules
Define lifecycle behavior clearly:

- Draft (or pre-save state):
  - no recovery rows, or only transient local plan.
- Generated (mapped to existing PENDING/PROCESSING):
  - recovery rows are PLANNED only.
  - not counted as recovered in final balances.
- Paid:
  - convert payroll-linked PLANNED rows to FINALIZED.
  - finalized values become part of recovered totals.
- Cancelled:
  - reverse finalized rows for that payroll to REVERSED.
  - if only planned, mark planned as REVERSED/removed.
- Deleted:
  - same net effect as cancel: no active finalized recovery should remain for deleted payroll.
- Regenerated:
  - regenerate PLANNED rows only; keep one active plan per advanceId + payrollRecordId.

Finalization point:
- Recovery is final only when payroll reaches PAID.

## 5. Payroll Deduction and Partial Recovery Rules

### 5.1 Deduction Rule
- Deduct advances from netSalaryBeforeAdvance.
- Never make final net salary negative.

Formula:
- maxRecoverableBySalary = max(0, netSalaryBeforeAdvance)
- monthlyCapForAdvance = monthlyDeductionAmount if configured, else full remaining
- advanceDeduction = min(outstandingAdvanceEligible, monthlyCap, maxRecoverableBySalary)
- finalNetSalary = netSalaryBeforeAdvance - advanceDeduction

### 5.2 Configurable Monthly Deduction Amount
Support both modes:

- Full recovery mode:
  - monthlyDeductionAmount is empty
  - attempt full outstanding recovery within net salary limit

- Fixed monthly recovery mode:
  - monthlyDeductionAmount is set
  - per-payroll recovery for that advance is capped at configured amount

Example:
- Advance: 20000
- Monthly deduction cap: 5000
- Payroll 1: 5000
- Payroll 2: 5000
- Payroll 3: 5000
- Payroll 4: 5000
- Remaining: 0

### 5.3 Partial Recovery
If outstanding > allowed deduction for that payroll:
- recover allowed amount only
- carry remainder forward
- keep status OPEN or PARTIALLY_RECOVERED

### 5.4 Multiple Advances
- Recover FIFO by advanceDate (oldest first).
- Same payroll cannot recover the same advance twice.

## 6. Advance Deletion and Cancellation Policy

### 6.1 Unused or Unrecovered Advance
- Can be deleted if no planned/finalized recovery rows exist.

### 6.2 Partially Recovered Advance
- Cannot be hard deleted.
- Allow Cancel or Close only.
- Cancellation keeps history and stops future recovery.

### 6.3 Fully Recovered Advance
- Keep as historical record.
- No delete.

### 6.4 Audit Requirements
- Cancellation and close actions must persist reason + timestamp.
- Recovery history must remain queryable for admin audit.

## 7. UI Changes

Primary file:
- frontend/src/app/(dashboard)/payroll/page.tsx

### 7.1 Add New Tab
Add third tab: Salary Advances.

### 7.2 Salary Advances UI
Include:
- Add Advance dialog/form:
  - employee
  - amount
  - date
  - monthly deduction amount (optional)
  - notes
- Advances list/table showing:
  - employee
  - advance amount
  - monthly cap
  - recovered
  - remaining
  - status
  - date
  - action controls (cancel/close/delete as permitted)
- Mobile card view matching existing mobile patterns.

### 7.3 Payroll Records UI Enhancements
In records table/cards show:
- Net Before Advance
- Advance Deduction (Planned/Final)
- Final Net Salary
- Recovery state indicator (planned vs finalized)

### 7.4 Admin Clarity
- Mark paid action should indicate that planned recovery will be finalized.
- Cancel/delete payroll should indicate recovery reversal behavior.
- Preserve existing filters/search and branch scope behavior.

## 8. API and Backend Changes

No new dedicated backend endpoint is required initially.

Reuse existing singleton flow:
- PUT /api/collections/payroll/default
- loaded via /api/bootstrap

Reason:
- Current payroll architecture is frontend store + singleton persistence.
- Keeps implementation aligned with existing patterns.

## 9. Bootstrap and Compatibility Handling

File:
- frontend/src/lib/bootstrap-app-data.ts

Update bootstrap parsing to safely support old payloads:
- If salaryAdvances missing -> default []
- If salaryAdvanceRecoveries missing -> default []
- If new payroll fields missing -> hydrate defaults

Add normalization in store/bootstrap path so legacy payloads do not break calculations.

## 10. Seed Data Changes

Update seed generators to include:
- salaryAdvances (open, partial, closed, cancelled examples)
- salaryAdvanceRecoveries (planned/finalized/reversed examples)

Files:
- backend/prisma/build-seed-data.mjs
- backend/prisma/seed-data.json

## 11. Edge Cases to Explicitly Handle

- Employee has no advance -> deduction = 0.
- Employee inactive with outstanding advance -> keep in advance ledger history.
- Payroll duplicate generation for same employee-month -> no duplicate recovery rows.
- Net salary before advance <= 0 -> no advance deduction.
- Very small rounding values -> enforce 2-decimal rounding.
- Multiple advances on same date -> deterministic order with createdAt/id tie-breaker.
- Legacy payload without new fields -> no crash, default values.
- Cancelled payroll with finalized recovery -> recovery is reversed exactly once.
- Deleted payroll with planned recovery -> planned rows are removed/reversed, not finalized.

## 12. Branch and Deletion Impact

Current branch deletion blockers count payroll records by branch.
Recommended extension:
- Also account for salary advances and recoveries linked to branch when presenting blockers.

Touchpoints:
- frontend/src/lib/branch-deletion.ts
- backend/src/services/branch-api.service.ts

## 13. Migration and Backward Compatibility

- No Prisma schema migration required (still JSON payload).
- Runtime backward compatibility via hydration defaults.
- Existing payroll records remain valid.
- Existing records can be auto-enriched with zero values for new fields.

## 14. Validation and Test Plan

### 14.1 Unit Logic Tests
Add tests for:
- advance deduction computation
- monthly cap handling
- partial recovery carry-forward
- FIFO recovery ordering
- no duplicate recovery for same advance + payroll record
- finalize on paid and reverse on cancelled/deleted

### 14.2 UI Tests
Add coverage for:
- Salary Advances tab rendering
- monthly deduction input behavior
- deletion/cancel action guards
- deduction columns in payroll table/cards
- final net salary and recovery state display

### 14.3 Regression Checks
- Existing payroll generation (without advances) remains unchanged.
- Existing salary structure operations continue working.
- Branch scope filters still apply.

## 15. Proposed Execution Sequence

1. Types update (SalaryAdvance, SalaryAdvanceRecovery, extended PayrollRecord).
2. Store state/actions and recovery lifecycle engine in payroll-store.
3. Bootstrap normalization updates.
4. Payroll page UI (new tab + deduction/lifecycle indicators).
5. Seed payload enhancement.
6. Tests (logic + UI) and regression run.

## 16. Out of Scope (Phase 1)

- Separate SQL tables for payroll/advance.
- New dedicated backend payroll domain endpoints.
- Workflow approvals for advance requests.
- Interest/penalty calculations.

These can be Phase 2 if required.
