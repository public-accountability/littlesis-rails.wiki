| Relationship Type | Description | Front end entities | Person -> Org | Person -> Person | Org -> Org | Org -> Person |
| --- | --- | --- | --- | --- | --- | --- |
| Position | Current and previous paid, board, leadership or volunteer positions, i.e. John Smith works at Goldman Sachs, used to work at JP Morgan Chase, is on the board of University of Chicago. | board_members, board_memberships, staff, offices, governments, businesses, positions | x | x | | |
| Education | Where they attended school. | students, schools | x | | | |
| Membership | Belonging to a club or social organization, religious organization, not for board memberships, a company belonging to a trade organization but not on leadership board. | members, memberships | x | | x | |
| Family | Familial connections. | family | | x | | |
| Donation | Charitable or political funds given or received. | campaign_contributions, campaign_contributors, donors, donations | x | x | x | x |
| Transaction | Funds exchanged for services or products. | transactions | x | x | x | x |
| Lobbying | DEPRECATED | lobbyied_by, lobbies |  |  |  |  |
| Social | Social connections. | social | | x | | |
| Professional | Professional connections. | social | | x | | |
| Ownership | When one entity owns or controls another entity. | owners, holdings | x | | x | |
| Hierarchy | Showing relationships between corp and its subsidiaries and parent organizations. | parents, children | | | x | |
| Generic | Endorsements, etc. | generic | x | x | x | x |