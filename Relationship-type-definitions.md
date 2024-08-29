# Adding Relationships 

| Relationship Type | Description | Person -> Org | Person -> Person | Org -> Org | Org -> Person |
| --- | --- | --- | --- | --- | --- |
| Position | When a person has a place in an organizational hierarchy, usually carrying a title. Positions can be paid or unpaid. Examples - CEO, Director, Trustee, Chief Counsel, Professor, etc.  | x | x | | |
| Education | When a person attends a school or educational program as a student. | x | | | |
| Membership | When a person is a member of a membership organization, but doesn’t hold a position, or when an organization is a member of a larger coalition or association. Examples - AFL-CIO, NRA, National Association of Manufacturers, etc. | x | | x | |
| Family | When two people are part of the same family. Examples - children, spouses, cousins, siblings, etc | | x | | |
| Donation | A gift transfer of money, goods, or services with nothing due in return. Examples - political funding, contributions to charities, government grants, prizes. | x | x | x | x |
| Transaction | An exchange of money, goods, or services of about equal value. Examples - purchases, consulting, contract work, accounting, trades, etc. | x | x | x | x |
| Lobbying | DEPRECATED. When an organization directly lobbies a government agency or official. Examples - organization that employs lobbyists in-house, lobbying firm hired by an organization. |  |  |  |  |
| Social | When two people are socially acquainted. Examples - friends, rivals, lovers, tennis partners, etc. | | x | | |
| Professional | When two people have a direct working or business relationship. Examples - co-writers, business partners, mentors, etc.  | | x | | |
| Ownership | When a person or organization has full or partial ownership of an organization. Examples - sole proprietor, limited partners, shareholders, etc. | x | | x | |
| Hierarchy | When an organization is the parent or child of another organization. Examples - foundation, lobbying arm, political arm, etc. | | | x | |
| Generic | A generic type for affiliations that do not fit into any of the regular types of relationships, e.g. endorsements. | x | x | x | x |

# Profile Page

| Section | Appears on | Shows |
| --- | --- | --- |
| Board Members | Organization | Persons with a Position relationship with an Organization and Is board? is checked | 
| Board Memberships | Person | Organizations with a Position relationship with an Person and Is board? is checked |
| Leadership & Staff | Organizations | Persons with with a Position relationship with an Organization.  If Is board? is checked and the Position relationship is between two Persons, they will appear this section. |
| Business Positions | Persons | Organizations that have a subtype of Business with a Position relationship with an Organization. |
| Government Positions | Persons | Organizations that have a subtype of Government Body with a Position relationship with an Organization. |
| In the Office of | Persons | Persons with a Position relationship with another Person. |
| Positions | Organizations or Persons | Organizations or Person with a Position relationship with an Organization or Person that doesn't meet any of the above criteria. |
| Schools | Persons | Organization with an Education relationship to an Organization.  |
| Students | Organizations | Persons with an Education relationship to an Organization. |
| Members | Organizations | Persons with a Membership relationship to an Organization. |
| Memberships | Persons | Organizations with a Membership relationship to an Organization. |
| Family | Persons | Persons with a Family relationship to a Person. |
| Donors | Organizations or Persons | Organizations or Persons with a Donation relationship that is giving. |
| Donations | Organizations or Persons | Organizations or Persons with a Donation relationship that is receiving. |
| Federal Election Campaign Contributions | Organizations or Persons | Organizations or Persons with a Donation that has an associated FEC filing and is receiving. |
| Campaign Donors | Organizations or Persons | Organizations or Persons with a Donation that has an associated FEC filing and is giving.  |
| Services & Transactions | Organizations or Persons | Organizations or Person with a Transaction relationship. |
| Lobbied By | | |
| Lobbies | | |
| Social | Persons | Persons with a Social relationship with another Person. |
| Owners | Organizations | Organizations or Persons with an Ownership relationship of an Organization. |
| Holdings | Organizations or Persons | Organizations with an Ownership relationship by a Person or an Organization. |
| Child Organizations | Organizations | Organizations with a Hierarchy relationship with an Organization. |
| Parent Organizations | Orgaizations | Organizations with a Hierarchy relationship with an Organization. |
| Miscellaneous Relationships | Organizations or Persons | Organizations or Persons with a Generic relationship with an Organization or Person. |