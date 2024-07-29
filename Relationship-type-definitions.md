# Backend

| Relationship Type | Description | Person -> Org | Person -> Person | Org -> Org | Org -> Person |
| --- | --- | --- | --- | --- | --- |
| Position | Current and previous paid, board, leadership or volunteer positions, i.e. John Smith works at Goldman Sachs, used to work at JP Morgan Chase, is on the board of University of Chicago.  | x | x | | |
| Education | Where they attended school. | x | | | |
| Membership | Belonging to a club or social organization, religious organization, not for board memberships, a company belonging to a trade organization but not on leadership board. | x | | x | |
| Family | Familial connections. | | x | | |
| Donation | Charitable or political funds given or received. | x | x | x | x |
| Transaction | Funds exchanged for services or products. | x | x | x | x |
| Lobbying | DEPRECATED |  |  |  |  |
| Social | Social connections. | | x | | |
| Professional | Professional connections. | | x | | |
| Ownership | When one entity owns or controls another entity. | x | | x | |
| Hierarchy | Showing relationships between corp and its subsidiaries and parent organizations. | | | x | |
| Generic | Endorsements, etc. | x | x | x | x |

# Frontend

| Section | Relationship Type |
| --- | --- |
| Leadership & Staff | Position |
| Business Positions | Position AND If the relationship entity category is Business, OR is_board is checked |
| Board Memberships | |
| Positions | Position |
| In the Office of | Position AND If the relationship entity category is Person |
| Government Positions | Position AND If the relationship entity category is GovernmentBody |
| Donors | Donation |
| Donations | Donation |
| Federal Election Campaign Contributions | Donation |
| Campaign Donors | Donation |
| Holdings | Ownership |
| Memberships | Membership, OR Position AND Will also use is_member checkbox |
| Family | Family |
| Services & Transactions | Transaction |
| Schools | Education |
| Social | Social |
| Miscellaneous Relationships | Generic |