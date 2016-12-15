#Resources
Planned endpoints.
* UC-001 Register
*   POST /users
* UC-002 Log in
* UC-003 Log out
* UC-004 Manage user details
*   PATCH /users
* UC-005 Add income
*   POST /incomes
* UC-006 Add expense
*   POST /expenses
* UC-007 Add income category
*   POST /incomes/category
* UC-008 Add expense category
*   POST /expenses/category
* UC-009 Manage incomes
*   PATCH /incomes/:id
* UC-010 Manage expenses
*   PATCH /expenses/:id
* UC-011 Manage income categories
*   PATCH /incomes/category/:id
* UC-012 Manage expense categories
*   PATCH /expenses/category/:id
* UC-013 View dashboard
*   GET /dashboard
* UC-014 View incomes for given month
*   GET /incomes?time
* UC-015 View expenses for given month
*   GET /expenses?time
* UC-016 View incomes for given year
*   GET /incomes?time
* UC-017 View expenses for given year
*   GET /expenses?time
* UC-018 View category expense
*   GET /expenses/category/:category
* UC-019 View category income
*   GET /incomes/category/:category
* UC-020 Create a group
*   POST /groups
* UC-021 Manage a group
*   PATCH /groups/:id
* UC-022 Add members to group
*   POST /groups/:id/users
* UC-023 Add income to group
*   POST /groups/:id/incomes
* UC-024 Add expense to group
*   POST /groups/:id/expenses
* UC-025 Manage incomes in group
*   PATCH /groups/income
* UC-026 Manage expenses in group
*   PATCH /groups/:id/expenses/:id
* UC-027 Add income category to group
*   POST /groups/:id/incomes/:id/category
* UC-028 Add expense category to group
*   POST /groups/:id/expenses/:id/category
* UC-029 Manage income categories in group
*   PATCH /groups/:id/incomes/:id/category
* UC-030 Manage expense categories
*   PATCH /groups/:id/expenses/:id/category/:id
* UC-031 View incomes for group for given month
*   GET /groups/:id/incomes?time=
* UC-034 View expenses for group for given month
*   GET /groups/:id/expenses?time=
* UC-035 View incomes for group for given year
*   GET /groups/:id/incomes?time=
* UC-036 View expenses for group for given year
*   GET /groups/:id/expenses?time=
* UC-037 Comment on an expense in group
*   POST /groups/:id/expenses/:id/comment
* UC-038 Comment on an income in group
*   POST /groups/:id/incomes/:id/comment
* UC-039 View group income
*   GET /groups/:id/incomes/:id
* UC-040 View group expense
*   GET /groups/:id/expenses/:id
