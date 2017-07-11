The way `Rights` are structures is as follows, and supports wildcards in all parameters except `username`:
 * `username` (string)
 * `organization` (string, or wildcard: "*")
 * `budget` (string, or wildcard "*")
 * `year` (int, or wildcard: 0)
 * `amount` (int: read-write: >0, or read-only: 0, or wildcard: -1)

The field `amount` uses the term `read-only` to describe a right that does not allow a user to claim reimbursements, but only to report incomes and view existing entries in certain contexts. Likewise, the `read-write` term implies the ability to report reimbursements up to that integer monetary amount. The concept of a "root privilege" exists in the `Rights` system as an entry with the format `Right(<username>, "*", "*", 0, -1)`.