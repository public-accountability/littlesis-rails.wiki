# Adding Relationships 

| Relationship Type | Description | Person -> Org | Person -> Person | Org -> Org | Org -> Person |
| --- | --- | --- | --- | --- | --- |
| Position | When a person has a place in an organizational hierarchy, usually carrying a title. Positions can be paid or unpaid. Examples - CEO, Director, Trustee, Chief Counsel, Professor, etc.  | x | x | | |
| Education | When a person attends a school or educational program as a student. | x | | | |
| Membership | When a person is a member of a membership organization, but doesn’t hold a position, or when an organization is a member of a larger coalition or association. Examples - AFL-CIO, NRA, National Association of Manufacturers, etc. | x | | x | |
| Family | When two people are part of the same family. Examples - children, spouses, cousins, siblings, etc | | x | | |
| Donation | A gift transfer of money, goods, or services with nothing due in return. Examples - political funding, contributions to charities, government grants, prizes. | x | x | x | x |
| Transaction | An exchange of money, goods, or services of about equal value. Examples - purchases, consulting, contract work, accounting, trades, etc. | x | x | x | x |
| Lobbying | DEPRECATED? When an organization directly lobbies a government agency or official. Examples - organization that employs lobbyists in-house, lobbying firm hired by an organization. |  |  |  |  |
| Social | When two people are socially acquainted. Examples - friends, rivals, lovers, tennis partners, etc. | | x | | |
| Professional | When two people have a direct working or business relationship. Examples - co-writers, business partners, mentors, etc.  | | x | | |
| Ownership | When a person or organization has full or partial ownership of an organization. Examples - sole proprietor, limited partners, shareholders, etc. | x | | x | |
| Hierarchy | When an organization is the parent or child of another organization. Examples - foundation, lobbying arm, political arm, etc. | | | x | |
| Generic | A generic type for affiliations that do not fit into any of the regular types of relationships, e.g. endorsements. | x | x | x | x |

# Profile Page

| Section | Relationship Type |
| --- | --- |
| Leadership & Staff | Position |
| Business Positions | Position AND If the relationship entity category is Business, OR is_board is checked |
| Board Memberships | |
| Positions | Position |
| In the Office of | Position AND If the relationship entity category is Person |
| Government Positions | Position AND If the relationship entity category is GovernmentBody |
| Donors | Donation AND if the relationship entity category is Person? Or does it depend on the direction of the relationship? |
| Donations | Donation AND if the relationship entity category is Organization? Or does it depend on the direction of the relationship? |
| Federal Election Campaign Contributions | Donation AND ... |
| Campaign Donors | Donation AND ... |
| Holdings | Ownership |
| Memberships | Membership, OR Position AND Will also use is_member checkbox |
| Family | Family |
| Services & Transactions | Transaction |
| Schools | Education |
| Social | Social |
| Miscellaneous Relationships | Generic |

Where do Professional and Heirarchy relationships end up on the profile page?