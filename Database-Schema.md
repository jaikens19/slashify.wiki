[Database Schema](https://drawsql.app/n-a-41/diagrams/slashify#)

## `Users`
| column name | data type | details |
| :- | :- | :- |
| `id` | integer | not null, primary key |
| `username` | varchar | not null |
| `email` | varchar | not null, unique |
| `password` | varchar | not null |
| `createdAt` | date | not null |
| `updatedAt` | date | not null |

#### Relationships
- User hasMany Playlists associations
- User hasMany Likes associations
- User hasMany Uploads associations

## `Playlists`
| column name | data type | details |
| :- | :- | :- |
| `id` | integer | not null, primary key |
| `name` | varchar(25) | not null |
| `songs` | varchar | 
| `userId` | integer | not null, foreign key references `Users` (many-to-one relationship) |
| `createdAt` | date | not null |
| `updatedAt` | date | not null |

#### Relationships
- Playlists belongsTo Users associations


## `Likes`
| column name | data type | details |
| :- | :- | :- |
| `id` | integer | not null, primary key |
| `songsUrl` | varchar |
| `userId` | integer | not null, foreign key references `Users` (one-to-many relationship) |
| `createdAt` | date | not null |
| `updatedAt` | date | not null |

#### Relationships
- Likes belongsTo Users associations

## `Follows`
| column name | data type | details |
| :- | :- | :- |
| `id` | integer | not null, primary key |
| `name` | varchar(25) | not null |
| `userId` | integer | not null, foreign key references `Users` (many-to-one relationship) |
| `createdAt` | date | not null |
| `updatedAt` | date | not null |

#### Relationships
- Follows belongsTo Users associations