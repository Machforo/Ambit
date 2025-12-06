# Comprehensive Testing Guide: Duplicate Leads Prevention

## Overview
This document outlines all test cases to ensure the duplicate lead_id issue is completely resolved.

## Critical Fixes Applied

### 1. Phone Number Normalization Consistency
- **Issue**: Phone numbers were checked in raw format but normalized for lead_id mapping
- **Fix**: Normalize phone numbers consistently before all database operations
- **Location**: `addLoanApplication.js` - now normalizes phone before checking existing applications

### 2. Race Condition Protection
- **Status**: MongoDB unique indexes on `phone_lead_mapping` collection prevent race conditions
- **Protection**: Database-level uniqueness constraints

## Test Cases

### Test Case 1: New Phone Number - First Submission
**Scenario**: User submits form with a phone number that has never been used before

**Steps**:
1. Submit form with phone: `9876543210`
2. Check backend response for `lead_id`
3. Verify Marketing Cloud receives the same `lead_id`

**Expected Result**:
- ✅ New `lead_id` is generated (6-digit number)
- ✅ Phone number is normalized to `9876543210` (no +91, no spaces)
- ✅ Mapping is created in `phone_lead_mapping` collection
- ✅ Loan application is saved with normalized phone and `lead_id`
- ✅ Marketing Cloud receives the `lead_id`

**Validation Queries**:
```javascript
// Check mapping
db.phone_lead_mapping.findOne({ mobile_number: "9876543210" })

// Check loan application
db.loan_applications.findOne({ mobile_number: "9876543210" })
```

---

### Test Case 2: Existing Phone Number - Re-submission
**Scenario**: Same phone number is used again (should reuse existing lead_id)

**Steps**:
1. Submit form with phone: `9876543210` (same as Test Case 1)
2. Check if same `lead_id` is returned
3. Verify Marketing Cloud receives the same `lead_id`

**Expected Result**:
- ✅ Same `lead_id` is retrieved from mapping
- ✅ No new mapping is created
- ✅ Marketing Cloud receives the same `lead_id` (no duplicate)

**Validation**:
- Check that only ONE entry exists in Marketing Cloud with this `lead_id`
- Verify mapping collection has only ONE entry for this phone

---

### Test Case 3: Phone Number with +91 Prefix
**Scenario**: Phone number submitted with +91 prefix

**Steps**:
1. Submit form with phone: `+919876543210`
2. Verify normalization works correctly

**Expected Result**:
- ✅ Phone is normalized to `9876543210`
- ✅ Same `lead_id` as Test Case 1 & 2 (if same number)
- ✅ Database stores normalized phone: `9876543210`

---

### Test Case 4: Phone Number with Spaces
**Scenario**: Phone number submitted with spaces

**Steps**:
1. Submit form with phone: `+91 98765 43210` or `987 654 3210`
2. Verify normalization removes spaces

**Expected Result**:
- ✅ Phone is normalized to `9876543210`
- ✅ Same `lead_id` as previous tests (if same number)
- ✅ Spaces are removed during normalization

---

### Test Case 5: Phone Number Format Variations
**Scenario**: Same phone number submitted in different formats

**Test Variations**:
- `9876543210` (plain)
- `+919876543210` (with +91)
- `+91 9876543210` (with space)
- `987 654 3210` (with spaces)
- `+91-9876543210` (with dash - if applicable)

**Expected Result**:
- ✅ All variations normalize to `9876543210`
- ✅ All use the SAME `lead_id`
- ✅ Only ONE entry in Marketing Cloud

---

### Test Case 6: Missing lead_id in Frontend Response
**Scenario**: Backend response doesn't include lead_id (edge case)

**Steps**:
1. Simulate backend response without `lead_id`
2. Marketing Cloud API should fetch from backend

**Expected Result**:
- ✅ Marketing Cloud API calls `getLeadIdByPhone` endpoint
- ✅ Backend returns existing `lead_id` or creates new one
- ✅ Marketing Cloud receives valid `lead_id`

**Code Path**: `marketing-cloud/route.js` → `getLeadIdFromBackend()`

---

### Test Case 7: Backend API Failure (Fallback)
**Scenario**: Backend API is down or unreachable

**Steps**:
1. Disable backend API temporarily
2. Submit form without `lead_id`
3. Marketing Cloud API tries to fetch from backend

**Expected Result**:
- ✅ Marketing Cloud API logs error
- ✅ Falls back to generating temporary `lead_id`
- ✅ Warning is logged (shouldn't happen in normal flow)
- ⚠️ This is a fallback - should be investigated if it occurs

---

### Test Case 8: Document Upload Flow
**Scenario**: User uploads documents after form submission

**Steps**:
1. Complete form submission (Test Case 1)
2. Upload documents
3. Check Marketing Cloud API call from document upload

**Expected Result**:
- ✅ Document upload uses same `lead_id` from userData
- ✅ Marketing Cloud receives same `lead_id`
- ✅ No duplicate created in Marketing Cloud

**Code Path**: `document-upload/page.js` → `sendToMarketingCloudForDocs()`

---

### Test Case 9: Allowed Multiple Numbers
**Scenario**: Phone number in allowedMultipleNumbers list

**Test Phone**: `8169566724` (from allowed list)

**Expected Result**:
- ✅ Multiple loan applications allowed for this number
- ✅ BUT same `lead_id` should be used for all
- ✅ Only ONE entry in Marketing Cloud per phone number

**Note**: This ensures even test numbers follow the one-phone-one-lead rule

---

### Test Case 10: Concurrent Requests (Race Condition)
**Scenario**: Two simultaneous form submissions with same phone number

**Steps**:
1. Submit two forms simultaneously with same phone
2. Check if both get same `lead_id`

**Expected Result**:
- ✅ MongoDB unique index prevents duplicate mappings
- ✅ Both requests get same `lead_id`
- ✅ One mapping is created, other reuses it
- ✅ No duplicate `lead_id` generated

**Protection**: Database unique index on `phone_lead_mapping.mobile_number`

---

### Test Case 11: Existing Loan Application Without Mapping
**Scenario**: Old loan application exists with `lead_id` but no mapping

**Steps**:
1. Create loan application manually with `lead_id` but no mapping
2. Submit new form with same phone number

**Expected Result**:
- ✅ System finds existing loan application
- ✅ Uses existing `lead_id`
- ✅ Creates mapping for future use
- ✅ No duplicate `lead_id` created

**Code Path**: `leadIdManager.js` → checks `LoanApplications` before creating new mapping

---

### Test Case 12: Phone Number Edge Cases
**Scenario**: Various edge cases for phone numbers

**Test Cases**:
- Empty string (should fail validation)
- Null/undefined (should fail validation)
- Invalid format (should fail validation)
- Very long string (should fail validation)
- Special characters (should fail validation)

**Expected Result**:
- ✅ Validation catches invalid phone numbers
- ✅ No `lead_id` is generated for invalid phones
- ✅ Error is returned to user

---

### Test Case 13: Marketing Cloud API Direct Call
**Scenario**: Marketing Cloud API is called directly (not from form submission)

**Steps**:
1. Call Marketing Cloud API directly with phone number
2. No `lead_id` provided

**Expected Result**:
- ✅ API calls backend `getLeadIdByPhone`
- ✅ Backend returns or creates `lead_id`
- ✅ Marketing Cloud receives valid `lead_id`

---

### Test Case 14: Database Consistency Check
**Scenario**: Verify database consistency after multiple operations

**Validation Queries**:
```javascript
// Check for duplicate lead_ids
db.phone_lead_mapping.aggregate([
  { $group: { _id: "$lead_id", count: { $sum: 1 } } },
  { $match: { count: { $gt: 1 } } }
])

// Check for duplicate phone numbers in mapping
db.phone_lead_mapping.aggregate([
  { $group: { _id: "$mobile_number", count: { $sum: 1 } } },
  { $match: { count: { $gt: 1 } } }
])

// Check phone numbers with multiple lead_ids
db.phone_lead_mapping.aggregate([
  { $group: { _id: "$mobile_number", lead_ids: { $addToSet: "$lead_id" } } },
  { $match: { "lead_ids.1": { $exists: true } } }
])
```

**Expected Result**:
- ✅ No duplicate `lead_id` values
- ✅ No duplicate phone numbers in mapping
- ✅ Each phone number has exactly one `lead_id`

---

## Integration Test Flow

### Complete User Journey Test

1. **Initial Form Submission**
   - Phone: `9876543210`
   - Expected: New `lead_id` created (e.g., `123456`)

2. **Marketing Cloud First Call**
   - Should receive `lead_id: 123456`
   - Verify in Marketing Cloud dashboard

3. **Document Upload**
   - Same phone number
   - Should use `lead_id: 123456`
   - Marketing Cloud should update existing record (not create duplicate)

4. **Second Form Submission (Same Phone)**
   - Phone: `+919876543210` (different format)
   - Should get `lead_id: 123456` (same as before)
   - Marketing Cloud should update existing record

5. **Third Form Submission (Different Format)**
   - Phone: `987 654 3210` (with spaces)
   - Should get `lead_id: 123456` (same as before)
   - Marketing Cloud should update existing record

**Final Verification**:
- ✅ Only ONE record in Marketing Cloud with `lead_id: 123456`
- ✅ Only ONE mapping in `phone_lead_mapping` for `9876543210`
- ✅ All three loan applications have `lead_id: 123456`

---

## Monitoring & Logging

### Key Logs to Monitor

1. **Backend Logs**:
   - `getOrCreateLeadIdForPhone` - shows if mapping found or created
   - `addLoanApplication` - shows `lead_id` assigned

2. **Frontend Logs**:
   - `Lead ID not received from backend` - should not appear in normal flow
   - Marketing Cloud API calls

3. **Marketing Cloud API Logs**:
   - `Lead_ID being used` - shows which `lead_id` is used
   - `Lead_ID source` - shows where it came from

### Error Scenarios to Watch

1. **Warning: Could not get lead_id from backend**
   - Should not happen in normal flow
   - Indicates backend connectivity issue

2. **Lead ID not received from backend**
   - Should not happen if backend is working correctly
   - Indicates response structure issue

3. **Unable to generate unique lead ID after maximum attempts**
   - Extremely rare (1 in 900,000^100 chance)
   - Indicates database issue

---

## Performance Considerations

### Database Indexes Required

```javascript
// Ensure these indexes exist
db.phone_lead_mapping.createIndex({ mobile_number: 1 }, { unique: true })
db.phone_lead_mapping.createIndex({ lead_id: 1 }, { unique: true })
db.loan_applications.createIndex({ mobile_number: 1 })
db.loan_applications.createIndex({ lead_id: 1 })
```

### Query Performance

- `getOrCreateLeadIdForPhone` performs 2-3 database queries
- With proper indexes, each query is O(log n)
- Total time: < 50ms per request

---

## Rollback Plan

If issues are found:

1. **Disable lead_id mapping temporarily**:
   - Comment out `getOrCreateLeadIdForPhone` call
   - Revert to random generation (temporary)

2. **Fix mapping issues**:
   - Run cleanup script to merge duplicate mappings
   - Update existing records

3. **Re-enable with fixes**:
   - Apply fixes
   - Re-enable mapping

---

## Success Criteria

✅ **All test cases pass**
✅ **No duplicate lead_ids in Marketing Cloud**
✅ **One phone number = One lead_id (always)**
✅ **Backward compatible with existing data**
✅ **Performance acceptable (< 100ms overhead)**
✅ **Error handling robust**

---

## Next Steps After Testing

1. Monitor production logs for first 24 hours
2. Check Marketing Cloud for any duplicates
3. Verify database consistency
4. Document any edge cases found
5. Update this guide with any new test cases

