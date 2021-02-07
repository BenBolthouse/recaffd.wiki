### Users
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
|        | username            | varchar(50) unique                       |
|        | emailAddress        | varchar(100) unique                      |
|        | firstName           | varchar(50) NULL                         |
|        | lastName            | varchar(50) NULL                         |

### Businesses
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
| **FK** | **userId**          | **integer**                              |
| **FK** | **categoryId**      | **integer**                              |
|        | name                | varchar(50)                              |
|        | description         | text                                     |
|        | latitude            | double precision                         |
|        | longitude           | double precision                         |
|        | address             | varchar(255)                             |
|        | city                | varchar(50)                              |
|        | state               | varchar(2)                               |
|        | zip                 | varchar(5)                               |
|        | rating              | double precision                         |
|        | ratingCeiling       | double precision                         |
|        | establishedAt       | timestampz now()                         |
|        | closedAt            | timestampz NULL                          |

### BusinessCategories
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
|        | name                | varchar(20)                              |

### Products
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
| **FK** | **businessId**      | **integer**                              |
| **FK** | **categoryId**      | **integer**                              |
|        | name                | varchar(50)                              |
|        | description         | text                                     |
|        | rating              | double precision                         |
|        | ratingCeiling       | double precision                         |

### Reviews
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
| **FK** | **userId**          | **integer**                              |
|        | rating              | integer                                  |
|        | title               | varchar(100)                             |
|        | body                | text                                     |

### BusinessReviews
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **businessId**      | **integer**                              |
| **FK** | **reviewId**        | **integer**                              |

### ProductReviews
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **productId**       | **integer**                              |
| **FK** | **reviewId**        | **integer**                              |

### Tags
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
|        | name                | varchar(20)                              |

### BusinessTags
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **businessId**      | **integer**                              |
| **FK** | **tagId**           | **integer**                              |

### ProductTags
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **productId**       | **integer**                              |
| **FK** | **tagId**           | **integer**                              |

### Collections
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
| **FK** | **userId**          | **integer**                              |
|        | name                | varchar(50)                              |

### BusinessCollections
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **businessId**      | **integer**                              |
| **FK** | **collectionId**    | **integer**                              |

### ProductCollections
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **productId**       | **integer**                              |
| **FK** | **collectionId**    | **integer**                              |

### Roles
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
|        | name                | varchar(20) unique                       |
|        | description         | varchar(255)                             |

### UserRoles
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **userId**          | **integer**                              |
| **FK** | **roleId**          | **integer**                              |

### Hashes
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **PK** | **id**              | **integer auto increment**               |
|        | hash                | varchar(60)                              |
|        | type                | varchar(20) NULL                         |
|        | expiresAt           | timestampz (15 minute interval from now) |

### UserHashes
|        | Name                | Type/Constraints                         |
|--------|---------------------|------------------------------------------|
| **FK** | **userId**          | **integer**                              |
| **FK** | **hashId**          | **integer**                              |
