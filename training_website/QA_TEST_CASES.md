# Test Case Document
### Playwright QA Automation Practice Site

---

## Overview

A single-page HTML/JS application at `public/index.html` with 5 sections reachable via the top navigation bar:
**Home → Form Page → Table Page → Playground → Test Challenges**

Every element has a `data-testid` attribute — use `page.getByTestId('...')` as your primary Playwright locator.

**Base URL:** `http://localhost:PORT/index.html`

---

## Features Covered

- Navigation (5 nav buttons)
- Toast notifications (success / info / error)
- Modal dialog (open / cancel / confirm)
- Form inputs (text, email, password, number, textarea, date, file)
- Selection inputs (dropdown, multi-select, radio, checkbox, toggle switch)
- Form validation (inline error messages)
- Conditional enable/disable (Submit button gated by Terms checkbox)
- Data table (filter, sort, edit, delete with modal confirmation)
- Dynamic/live content (text mirror, character count, conditional panels)
- Async simulation (loading state → success / error)
- Counter (increment, decrement, reset)
- Structured challenges (5 self-grading scenarios)

---

## Test Cases

---

### [TC-01] Home Page — Full Interaction Flow
- **Level:** Basic → Intermediate
- **Objective:** Exercise every interactive element on the Home page in one E2E flow.
- **Preconditions:** App is open. Home page is active (default).
- **Buttons / fields covered:**
  `home-show-toast`, `home-open-modal` + `modal-cancel`, `home-open-modal` + `modal-confirm`, `increment-btn` (×3), `toggle-visibility-btn` (×2), `toggle-status-btn` (×2), `change-attribute-btn` (×2), `home-go-to-form`

**Steps:**

1. Verify `data-testid="home-title"` is visible and contains `"Playwright Demo"`.
2. Click **"Show Toast"** (`data-testid="home-show-toast"`).
   - Assert `data-testid="toast-success"` is visible and contains `"Welcome! Toast notification working."`.
3. Click **"Open Modal"** (`data-testid="home-open-modal"`).
   - Assert `data-testid="modal-overlay"` is visible.
   - Assert `data-testid="modal-title"` text = `"Welcome Modal"`.
   - Click **Cancel** (`data-testid="modal-cancel"`).
   - Assert `data-testid="modal-overlay"` is **not** visible.
4. Click **"Open Modal"** again.
   - Click **Confirm** (`data-testid="modal-confirm"`).
   - Assert the modal closes.
5. Read `data-testid="dynamic-text"` — assert it reads `"Click counter: 0"`.
6. Click **"Increment"** (`data-testid="increment-btn"`) 3 times.
   - Assert `data-testid="dynamic-text"` reads `"Click counter: 3"`.
7. Assert `data-testid="hidden-text"` is **not** visible.
8. Click **"Toggle Hidden Element"** (`data-testid="toggle-visibility-btn"`).
   - Assert `data-testid="hidden-text"` is visible and contains `"This element was hidden but is now visible!"`.
9. Click **"Toggle Hidden Element"** again.
   - Assert `data-testid="hidden-text"` is **not** visible.
10. Assert `data-testid="status-text"` reads `"Status: Enabled"`.
11. Click **"Toggle Status"** (`data-testid="toggle-status-btn"`).
    - Assert `data-testid="status-text"` reads `"Status: Disabled"`.
12. Click **"Toggle Status"** again.
    - Assert `data-testid="status-text"` reads `"Status: Enabled"`.
13. Assert `data-testid="attribute-element"` has attribute `data-state="inactive"` and `data-count="0"`.
14. Click **"Change Attributes"** (`data-testid="change-attribute-btn"`).
    - Assert `data-state="active"` and `data-count="1"`.
    - Assert `data-testid="attribute-display"` reads `"data-state: active, data-count: 1"`.
15. Click **"Change Attributes"** again.
    - Assert `data-state="inactive"` and `data-count="2"`.
16. Click **"Go to Form Page"** (`data-testid="home-go-to-form"`).
    - Assert `data-testid="page-form"` is visible.
    - Assert `data-testid="nav-form"` has the `active` CSS class.

**Expected Result:** All assertions pass. The final state lands on Form Page.

---

### [TC-02] Form Page — Inline Validation Flow
- **Level:** Intermediate
- **Objective:** Trigger validation errors on all three required text fields, then fix each one.
- **Preconditions:** Navigate to Form Page via nav bar (`data-testid="nav-form"`).
- **Buttons / fields covered:**
  `input-name`, `error-name`, `input-email`, `error-email`, `input-password`, `error-password`

**Steps:**

1. Click `data-testid="input-name"`, type `"a"`, then clear the field (select-all + delete).
   - Assert `data-testid="error-name"` is visible and reads `"Name is required"`.
   - Assert `input-name` has CSS class `error` (red border).
2. Type `"Jane Doe"` into `data-testid="input-name"`.
   - Assert `data-testid="error-name"` is **not** visible.
   - Assert `input-name` does **not** have class `error`.
3. Click `data-testid="input-email"` and type `"notvalid"`.
   - Assert `data-testid="error-email"` is visible and reads `"Please enter a valid email"`.
4. Clear the email field, type `"jane@test.com"`.
   - Assert `data-testid="error-email"` is **not** visible.
5. Click `data-testid="input-password"` and type `"abc"` (3 chars).
   - Assert `data-testid="error-password"` is visible and reads `"Password must be at least 6 characters"`.
6. Continue typing `"def"` to make it `"abcdef"` (6 chars).
   - Assert `data-testid="error-password"` is **not** visible.

**Expected Result:** All three fields show and then clear their errors correctly.

---

### [TC-03] Form Page — Fill All Fields and Submit
- **Level:** Intermediate
- **Objective:** Fill every input and selection element, then successfully submit the form.
- **Preconditions:** Navigate to Form Page. Fields are empty.
- **Buttons / fields covered:**
  `input-name`, `input-email`, `input-password`, `input-number`, `input-textarea`, `select-country`, `select-multi`, `radio-female`, `checkbox-sports`, `checkbox-reading`, `toggle-input`, `input-date`, `checkbox-terms`, `btn-submit-form`, `form-success`

**Steps:**

1. Fill `data-testid="input-name"` with `"Alice Tester"`.
2. Fill `data-testid="input-email"` with `"alice@qa.com"`.
3. Fill `data-testid="input-password"` with `"secret99"`.
4. Fill `data-testid="input-number"` with `"28"`.
5. Fill `data-testid="input-textarea"` with `"Automation is fun"`.
6. Select `"Australia"` from `data-testid="select-country"`.
   - Assert the dropdown shows `"Australia"`.
7. In `data-testid="select-multi"`, select `"JavaScript"` (click the option).
8. Click `data-testid="radio-female"`.
   - Assert `radio-female` is checked. Assert `radio-male` is **not** checked.
9. Check `data-testid="checkbox-sports"`. Check `data-testid="checkbox-reading"`.
   - Assert both are checked.
10. Click the toggle (`data-testid="toggle-notifications"`).
    - Assert `data-testid="toggle-status"` reads `"On"`.
11. Fill `data-testid="input-date"` with a date (e.g., `"2026-01-15"`).
12. Assert `data-testid="btn-submit-form"` is **disabled**.
13. Check `data-testid="checkbox-terms"`.
    - Assert `data-testid="btn-submit-form"` is now **enabled**.
    - Assert `data-testid="submit-hint"` is **not** visible.
14. Click **"Submit Form"** (`data-testid="btn-submit-form"`).
    - Assert `data-testid="form-success"` is visible and reads `"Form submitted successfully!"`.
    - Assert `data-testid="form-error"` is **not** visible.
    - Assert a success toast appears.

**Expected Result:** Every field accepts input. Submit button activates only after accepting terms. Success message appears on submit.

---

### [TC-04] Form Page — Buttons (Normal, Disabled, Loading)
- **Level:** Basic → Intermediate
- **Objective:** Verify the three standalone button behaviors on the Form Page.
- **Preconditions:** Navigate to Form Page.
- **Buttons covered:** `btn-normal`, `btn-disabled`, `btn-loading`

**Steps:**

1. Click **"Normal Button"** (`data-testid="btn-normal"`).
   - Assert `data-testid="toast-info"` is visible and reads `"Normal button clicked!"`.
2. Assert `data-testid="btn-disabled"` has the `disabled` attribute (cannot be clicked).
3. Click **"Loading Button"** (`data-testid="btn-loading"`).
   - Assert the button becomes disabled immediately.
   - Assert the button has class `btn-loading`.
   - Wait up to 3 seconds for the loading to complete.
   - Assert the button is **no longer** disabled.
   - Assert the button **no longer** has class `btn-loading`.
   - Assert `data-testid="toast-success"` appears with text `"Loading complete!"`.

**Expected Result:** Normal button fires a toast. Disabled button is inert. Loading button enters and exits its loading state.

---

### [TC-05] Table Page — Filter, Sort, Edit, and Delete
- **Level:** Intermediate
- **Objective:** Exercise every interactive element on the Table Page in one E2E flow.
- **Preconditions:** Navigate to Table Page via `data-testid="nav-table"`. All 5 rows are visible.
- **Buttons / fields covered:**
  `table-filter`, `th-name` (sort), `th-id` (sort), `edit-2` (toast), `delete-3` + `modal-cancel` (no-op), `delete-3` + `modal-confirm` (row removed), `table-count`

**Steps:**

1. Assert `data-testid="table-count"` reads `"Showing 5 rows"`.
2. Type `"alice"` into `data-testid="table-filter"`.
   - Assert only the row for "Alice Brown" (`data-testid="row-4"`) is visible.
   - Assert `table-count` reads `"Showing 1 rows"`.
3. Clear the filter field completely.
   - Assert all 5 rows are visible again. Assert `table-count` reads `"Showing 5 rows"`.
4. Click the **Name** column header (`data-testid="th-name"`).
   - Assert the sort icon (`data-testid="sort-name"`) is active and shows `"▲"`.
   - Assert the first row's name cell contains `"Alice Brown"`.
5. Click **Name** again.
   - Assert the sort icon shows `"▼"`.
   - Assert the first row's name cell now contains `"John Doe"`.
6. Click the **ID** column header (`data-testid="th-id"`).
   - Assert rows return to ID-based order (first row ID = `"1"`).
7. Click **Edit** on row 2 (`data-testid="edit-2"`).
   - Assert `data-testid="toast-info"` is visible and contains `"Edit clicked for row 2"`.
8. Click **Delete** on row 3 (`data-testid="delete-3"`).
   - Assert `data-testid="modal-overlay"` is visible.
   - Assert `data-testid="modal-title"` reads `"Confirm Delete"`.
   - Click **Cancel** (`data-testid="modal-cancel"`).
   - Assert the modal closes. Assert row 3 still exists.
9. Click **Delete** on row 3 (`data-testid="delete-3"`) again.
   - Click **Confirm** (`data-testid="modal-confirm"`).
   - Assert the modal closes.
   - Assert `data-testid="row-3"` no longer exists in the DOM.
   - Assert `table-count` reads `"Showing 4 rows"`.
   - Assert a success toast appears: `"Row deleted successfully"`.

**Expected Result:** Filter reduces rows and updates count. Sort re-orders rows. Edit fires a toast. Cancel keeps the row; Confirm removes it and updates the count.

---

### [TC-06] Playground — Dynamic Content, Conditional Display, Async, Counter
- **Level:** Intermediate
- **Objective:** Exercise every interactive element on the Playground page.
- **Preconditions:** Navigate to Playground via `data-testid="nav-playground"`.
- **Buttons / fields covered:**
  `input-dynamic`, `dynamic-value`, `char-count`, `select-show`, `conditional-content-1/2/3`, `btn-async-success`, `btn-async-error`, `async-loading`, `async-result`, `btn-increment`, `btn-decrement`, `btn-reset-counter`, `playground-counter`

**Steps:**

1. Click `data-testid="input-dynamic"` and type `"Hello"`.
   - Assert `data-testid="dynamic-value"` reads `"Hello"`.
   - Assert `data-testid="char-count"` reads `"5"`.
2. Add `" World"` to the input (total: `"Hello World"`).
   - Assert `char-count` reads `"11"`.
3. Assert all three conditional panels (`conditional-content-1`, `2`, `3`) are **not** visible.
4. Select `"Show Option 1"` from `data-testid="select-show"`.
   - Assert `conditional-content-1` is visible and contains `"Content for Option 1"`.
   - Assert `conditional-content-2` and `3` are **not** visible.
5. Select `"Show Option 2"`.
   - Assert `conditional-content-2` is visible.
   - Assert `conditional-content-1` and `3` are **not** visible.
6. Select `"None"`.
   - Assert all three panels are **not** visible.
7. Click **"Simulate Success (2s)"** (`data-testid="btn-async-success"`).
   - Assert `data-testid="async-loading"` is visible immediately (shows `"Loading..."`).
   - Wait for `async-loading` to disappear (up to 4s).
   - Assert `data-testid="async-result"` reads `"Success! Data loaded successfully."`.
8. Click **"Simulate Error (2s)"** (`data-testid="btn-async-error"`).
   - Assert `async-loading` appears again.
   - Wait for it to disappear.
   - Assert `async-result` reads `"Error! Something went wrong."`.
9. Assert `data-testid="playground-counter"` reads `"0"`.
10. Click **"+"** (`data-testid="btn-increment"`) 5 times.
    - Assert counter reads `"5"`.
11. Click **"-"** (`data-testid="btn-decrement"`) 2 times.
    - Assert counter reads `"3"`.
12. Click **"Reset"** (`data-testid="btn-reset-counter"`).
    - Assert counter reads `"0"`.

**Expected Result:** Typed text mirrors in real time with correct character count. Dropdown shows/hides the right panel exclusively. Async buttons show loading then the correct result. Counter increments, decrements, and resets accurately.

---

### [TC-07] Challenges Page — Pass All 5 Challenges
- **Level:** Intermediate
- **Objective:** Complete every challenge on the Challenges page and verify each one passes.
- **Preconditions:** Navigate to Challenges page via `data-testid="nav-challenges"`. All status badges read `"Pending"`.
- **Buttons / fields covered:**
  `challenge-username`, `challenge-password`, `challenge-1-submit`, `challenge-2-name`, `challenge-2-email`, `challenge-2-country`, `challenge-2-submit`, `c3-red`, `c3-green`, `c3-blue`, `c3-yellow`, `challenge-3-submit`, `c4-delete-2` + `modal-confirm`, `challenge-5-reveal`

**Steps:**

**Challenge 1 – Login Simulation**
1. Assert `data-testid="challenge-1-status"` reads `"Pending"`.
2. Fill `data-testid="challenge-username"` with `"admin"`.
3. Fill `data-testid="challenge-password"` with `"password123"`.
4. Click **"Login"** (`data-testid="challenge-1-submit"`).
   - Assert `data-testid="challenge-1-success"` is visible: `"Login successful! Challenge passed!"`.
   - Assert `data-testid="challenge-1-status"` reads `"Passed"` with class `passed`.

**Challenge 2 – Form Completion**
5. Assert `data-testid="challenge-2-status"` reads `"Pending"`.
6. Fill `data-testid="challenge-2-name"` with `"Test User"`.
7. Fill `data-testid="challenge-2-email"` with `"test@example.com"`.
8. Select `"Canada"` from `data-testid="challenge-2-country"`.
9. Click **"Submit"** (`data-testid="challenge-2-submit"`).
   - Assert `data-testid="challenge-2-success"` is visible: `"Form submitted successfully! Challenge passed!"`.
   - Assert `data-testid="challenge-2-status"` reads `"Passed"`.

**Challenge 3 – Checkbox Selection**
10. Assert `data-testid="challenge-3-status"` reads `"Pending"`.
11. Check `data-testid="c3-red"`.
12. Check `data-testid="c3-green"`.
13. Check `data-testid="c3-blue"`.
14. Ensure `data-testid="c3-yellow"` is **not** checked.
15. Click **"Verify Selection"** (`data-testid="challenge-3-submit"`).
    - Assert `data-testid="challenge-3-success"` is visible: `"Correct selection! Challenge passed!"`.
    - Assert `data-testid="challenge-3-status"` reads `"Passed"`.

**Challenge 4 – Table Action**
16. Assert `data-testid="challenge-4-status"` reads `"Pending"`.
17. Locate the row where the item cell reads `"Delete Me"` — this is row 2 (`data-testid="c4-cell-2-item"`).
18. Click **Delete** for that row (`data-testid="c4-delete-2"`).
    - Assert `data-testid="modal-overlay"` is visible.
19. Click **Confirm** (`data-testid="modal-confirm"`).
    - Assert `data-testid="c4-row-2"` no longer exists.
    - Assert `data-testid="challenge-4-success"` is visible: `"Row deleted! Challenge passed!"`.
    - Assert `data-testid="challenge-4-status"` reads `"Passed"`.

**Challenge 5 – Hidden Element**
20. Assert `data-testid="challenge-5-status"` reads `"Pending"`.
21. Assert `data-testid="challenge-5-secret"` is **not** visible.
22. Click **"Reveal Secret"** (`data-testid="challenge-5-reveal"`).
    - Assert `data-testid="challenge-5-secret"` is visible and reads `"The secret code is: PLAYWRIGHT2024"`.
    - Assert `data-testid="challenge-5-success"` is visible: `"Secret revealed! Challenge passed!"`.
    - Assert `data-testid="challenge-5-status"` reads `"Passed"`.

**Expected Result:** All 5 challenges have status badge `"Passed"` with green styling at the end of the test.

---

### [TC-08] Challenges Page — Failure Scenarios
- **Level:** Intermediate
- **Objective:** Verify challenges correctly detect wrong inputs and show failure states.
- **Preconditions:** Navigate to Challenges page. Fresh page load (all badges at "Pending").
- **Buttons / fields covered:** `challenge-1-submit`, `challenge-3-submit`, `c4-delete-1` + `modal-confirm`

**Steps:**

**Challenge 1 – Wrong Password**
1. Fill `data-testid="challenge-username"` with `"admin"`.
2. Fill `data-testid="challenge-password"` with `"wrongpassword"`.
3. Click **"Login"** (`data-testid="challenge-1-submit"`).
   - Assert `data-testid="challenge-1-error"` is visible: `"Invalid credentials. Try again."`.
   - Assert `data-testid="challenge-1-status"` reads `"Failed"` with class `failed`.
   - Assert `data-testid="challenge-1-success"` is **not** visible.

**Challenge 3 – Including Yellow**
4. Check `c3-red`, `c3-green`, `c3-blue`, AND `c3-yellow` (all four).
5. Click **"Verify Selection"** (`data-testid="challenge-3-submit"`).
   - Assert `data-testid="challenge-3-error"` is visible: `"Wrong selection. Select exactly Red, Green, and Blue."`.
   - Assert `data-testid="challenge-3-status"` reads `"Failed"`.

**Challenge 4 – Wrong Row Deleted**
6. Click **Delete** on row 1 (`data-testid="c4-delete-1"`) — this is "Keep This".
7. Click **Confirm** in the modal.
   - Assert `data-testid="challenge-4-error"` is visible: `"Wrong row deleted. Refresh and try again."`.
   - Assert `data-testid="challenge-4-status"` reads `"Failed"`.

**Expected Result:** Each wrong action shows an error message and marks the challenge as `"Failed"`.

---

## Notes for Trainees

### Locator Strategy — Use `data-testid`

```js
// Primary — preferred
page.getByTestId('input-name')
page.getByTestId('btn-submit-form')

// Alternative for visible labels
page.getByLabel('Name')
page.getByRole('button', { name: 'Submit Form' })
```

Never use CSS classes like `.btn-primary` or `.visible` as locators — they are styling attributes that change.

---

### Key Assertions Quick Reference

| What to check | Playwright assertion |
|---|---|
| Element is visible | `await expect(locator).toBeVisible()` |
| Element is hidden | `await expect(locator).toBeHidden()` |
| Exact text | `await expect(locator).toHaveText('text')` |
| Contains text | `await expect(locator).toContainText('partial')` |
| Input value | `await expect(locator).toHaveValue('value')` |
| Button disabled | `await expect(locator).toBeDisabled()` |
| Button enabled | `await expect(locator).toBeEnabled()` |
| Checkbox checked | `await expect(locator).toBeChecked()` |
| Has CSS class | `await expect(locator).toHaveClass(/passed/)` |
| Has attribute | `await expect(locator).toHaveAttribute('data-state', 'active')` |

---

### Handling Dynamic Elements

**Toasts** auto-dismiss after 3 seconds — assert them immediately after the triggering click:
```js
await page.getByTestId('btn-normal').click();
await expect(page.getByTestId('toast-info')).toBeVisible();
```

**Async buttons (2s delay)** — let Playwright's auto-wait handle it. Set a generous timeout:
```js
await page.getByTestId('btn-async-success').click();
await expect(page.getByTestId('async-loading')).toBeVisible();
await expect(page.getByTestId('async-result')).toHaveText('Success! Data loaded successfully.', { timeout: 5000 });
```

**Modals** — always assert the overlay is visible before clicking inside it:
```js
await expect(page.getByTestId('modal-overlay')).toBeVisible();
await page.getByTestId('modal-confirm').click();
await expect(page.getByTestId('modal-overlay')).toBeHidden();
```

---

### Common Mistakes to Avoid

1. **Skipping `await`** — every Playwright action and assertion is async. Missing `await` causes silent failures.
2. **Asserting toast text too slowly** — toasts disappear after 3 s. Assert before any slow step.
3. **Not resetting state between tests** — this app is stateful (counters, deleted rows persist). Call `page.reload()` at the start of each test.
4. **Clicking a disabled button** — Playwright throws if you click a disabled element. Assert it's disabled first, then test the enabling condition.
5. **Sorting and then assuming row IDs** — after sort, `row-1` is no longer the first visible row. Use cell text to locate rows instead.
