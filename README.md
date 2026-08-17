# ✅ Complete Beginner-Friendly Guide: Dynamic Multi-Level Approval Flow in Power Automate (with SharePoint)

---

## 📝 1. SharePoint List Setup

### 🔹 A. Approvers List

Stores department-wise approvers for multi-level approval.

#### 📋 Purpose:

This list allows the Power Automate flow to dynamically assign different approvers based on the department specified in the request.
Each department can have up to five approval levels, and you can leave some approvers blank if not needed. The flow will safely ignore blank approvers using a filtered array.

This eliminates the need to hard-code email addresses or approvers into your flow, making it reusable, flexible, and easy to maintain.

#### 🛠️ How to Create:

1. Go to your SharePoint site.
2. Click **New List** > **Blank List**, name it `Approvers`.
3. Add the following columns:

| Column Name | Type                | Required | Description                          |
| ----------- | ------------------- | -------- | ------------------------------------ |
| Title       | Single line of text | Yes      | Department name (e.g., IT, HR)       |
| Approver1   | Person/Group        | No       | First-level approver (e.g., Manager) |
| Approver2   | Person/Group        | No       | Second-level approver                |
| Approver3   | Person/Group        | No       | Third-level approver                 |
| Approver4   | Person/Group        | No       | Fourth-level approver                |
| Approver5   | Person/Group        | No       | Fifth-level approver                 |

> 💡 The "Person or Group" column type allows you to select people from your Microsoft 365 directory. You can also enable multiple selections, but for this flow, keep it single-person per level.

#### 🔍 Example Row:

| Title | Approver1      | Approver2    | Approver3 | Approver4 | Approver5 |
| ----- | -------------- | ------------ | --------- | --------- | --------- |
| IT    | Alice Johnson  | Bob Smith    |           |           |           |
| HR    | Clara Thompson | Daniel Lopez | Emma Wong |           |           |

> ⚠️ You can leave any `Approver` fields blank if that department only has 1-2 approval levels. The flow will automatically skip them.

#### 📦 Where It Fits in the Flow:

* This list is queried using the **Get Items** action.
* A matching row is fetched using the request's department.
* The approver fields are then dynamically inserted into an array.
* The array is looped through for approvals in order.

---

### 🔹 B. Request List (e.g., Laptop Request)

Triggers the approval flow.

#### 📋 Purpose:

This list is used by employees to submit a new request (e.g., laptop purchase), and the submitted data triggers the approval flow.

#### 🛠️ How to Create:

1. Go to your SharePoint site.
2. Click **New List** > **Blank List**, name it something like `LaptopRequests`.
3. Add the following columns:

| Column Name     | Type            | Description                     |
| --------------- | --------------- | ------------------------------- |
| Title           | Text            | Request title                   |
| Department      | Choice/Text     | Department name                 |
| WorkstationType | Choice          | Standard / Performance / 2-in-1 |
| ApprovalStatus  | Text            | Status of approval              |
| Comments        | Multi-line Text | Approval comments               |
| Approver        | Text            | Final approver name             |

#### 🔍 Example Row:

| Title          | Department | WorkstationType | ApprovalStatus | Comments | Approver  |
| -------------- | ---------- | --------------- | -------------- | -------- | --------- |
| Laptop for Raj | IT         | Performance     | Approved       | ...      | Bob Smith |

> 💡 Add default values and formatting if needed. Optionally enable versioning or alerting on item creation.

---

## ⚙️ 2. Build the Power Automate Flow

### 🔸 Trigger

* **Trigger**: "When an item is created" from Request list

### 🔸 Get Request Item

* **Action**: `Get item`
* **Purpose**: Retrieve newly created request item

### 🔸 Initialize Variables

* `ApprovalStatus` (String) – default empty
* `Comments` (String) – default empty
* `LastApprover` (String) – default empty

### 🔸 Get Approvers

* **Action**: `Get items` from **Approvers list**
* **Filter Query**: `Title eq '[Department]'` (use dynamic value from request item)

---

## 🧱 3. Create Safe Approver Array

### 🔸 Compose Action – Build Dynamic Approver Array

**Expression**:

```json
union(
  if(empty(first(body('Get_Items')?['value'])?['Approver1']), [], [first(body('Get_Items')?['value'])?['Approver1']]),
  if(empty(first(body('Get_Items')?['value'])?['Approver2']), [], [first(body('Get_Items')?['value'])?['Approver2']]),
  if(empty(first(body('Get_Items')?['value'])?['Approver3']), [], [first(body('Get_Items')?['value'])?['Approver3']]),
  if(empty(first(body('Get_Items')?['value'])?['Approver4']), [], [first(body('Get_Items')?['value'])?['Approver4']]),
  if(empty(first(body('Get_Items')?['value'])?['Approver5']), [], [first(body('Get_Items')?['value'])?['Approver5']])
)
```

* This skips null/blank approvers.

---

## 🔁 4. Loop Through Approvers

### 🔸 Apply to Each (from Compose Output)

* **Input**: `outputs('Compose')`

#### Inside the loop:

1. **Start and Wait for Approval**

   * Approval type: Approve/Reject – First to respond
   * Assigned to: `item()` (current approver)
   * Title: `Laptop request for @{triggerOutputs()?['body/Author/DisplayName']}`
   * Details: `Requested on @{triggerOutputs()?['body/Created']}`

2. **Append Comments**

   * Action: Append to string variable `Comments`
   * Value: `@{item()} approved/rejected on <current date>` (use dynamic expressions)

3. **Check Outcome**

   * Condition: `outcome` of approval == `Approve`

     * Yes: continue
     * No:

       * Set `ApprovalStatus` = `Rejected`
       * Terminate flow (Status: Cancelled)

4. **Set LastApprover**

   * Set variable `LastApprover` = `item()`

---

## ✅ 5. After Loop – Update Request Item

* **Action**: `Update item`
* **Set Fields**:

  * `ApprovalStatus`: Approved or Rejected (based on flow logic)
  * `Comments`: value of variable `Comments`
  * `Approver`: value of `LastApprover`

---

## 🧪 6. Test Your Flow

* Add a test item to the Request list
* Verify:

  * Flow is triggered
  * Approvers are pulled dynamically
  * Emails sent in order
  * Comments and status updated properly

---

> **Throttling/Pagination note:** The **Get Items** action in SharePoint retrieves up to 100 items by default. If your Approvers list or Request list exceeds 100 rows, set the **Top Count** in the Get Items action or enable pagination in the action settings (Settings → Pagination → Threshold) to retrieve all rows. For large lists, also consider OData `$filter` queries to limit results. See [Work with large lists in Power Automate](https://learn.microsoft.com/en-us/power-automate/sharepoint-overview).

> **Supported Cloud:** Commercial (GCC environments — verify SharePoint and Approvals connector availability at [Power Platform for US Government](https://learn.microsoft.com/en-us/power-platform/admin/powerapps-us-government)).  
> **Last validated:** 2026-08-17. Confirm current Power Automate action behavior in [Microsoft documentation](https://learn.microsoft.com/en-us/power-automate/).
